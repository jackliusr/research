# CQRS and Event Sourcing: Two Decisions, Two Bills, and the Case Against Selling Them Together

> **By:** Jack Liu Shurui, Solution Architect
> **Context:** Technology / Architecture — CQRS (Command Query Responsibility Segregation) and Event Sourcing as separate decisions about models and about truth
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Last Updated:** January 2027
> **Sources read at source on:** 1 January 2027 (all dates below are the dates the page carries, unless marked "read")

## Table of Contents

1. [Overview: The Gap, the Boundary and the Thesis](#1-overview-the-gap-the-boundary-and-the-thesis)
2. [Three Ideas, Three Decisions](#2-three-ideas-three-decisions)
3. [The Aggregate as the Transaction Boundary](#3-the-aggregate-as-the-transaction-boundary)
4. [The Event Store: Contract and Minimum Schema](#4-the-event-store-contract-and-minimum-schema)
5. [The Write Side: Command Handling End to End](#5-the-write-side-command-handling-end-to-end)
6. [The Read Side: Projections, Checkpoints, Disposability](#6-the-read-side-projections-checkpoints-disposability)
7. [Consistency, in Product Terms](#7-consistency-in-product-terms)
8. [Schemas Are Forever](#8-schemas-are-forever)
9. [Snapshots, Replay and Time](#9-snapshots-replay-and-time)
10. [Process Managers and Sagas](#10-process-managers-and-sagas)
11. [Event Sourcing in a Bank: Where It Is Intrinsic, and Where It Is Not](#11-event-sourcing-in-a-bank-where-it-is-intrinsic-and-where-it-is-not)
12. [CQRS Without Event Sourcing](#12-cqrs-without-event-sourcing)
13. [Testing and Operations](#13-testing-and-operations)
14. [When Not To: The Anti-Patterns and the Honest Alternative](#14-when-not-to-the-anti-patterns-and-the-honest-alternative)
15. [The Case Against, and the Case For It](#15-the-case-against-and-the-case-for-it)
16. [A Cymbal Bank Worked Example](#16-a-cymbal-bank-worked-example)
17. [The Claims Audit, What Could Not Be Verified, the Glossary, the Cross-References and the Close](#17-the-claims-audit-what-could-not-be-verified-the-glossary-the-cross-references-and-the-close)

## 1. Overview: The Gap, the Boundary and the Thesis

### 1.1 The gap, measured

On 1 January 2027 this repository held **743 markdown files**. CQRS is *named* in 23 of them; "event sourcing" (with a space or a hyphen, either case) is named in 26. Counted per file, the concentration is in the integration, event-driven and NoSQL guides — and in every one of those places it is a *paragraph*, not a subject. My counts, by number of matching **lines** in the file (so that they are comparable to the dispatcher's brief, which reported line counts):

| File | Lines mentioning "CQRS" | Lines mentioning "event sourcing" |
|---|---|---|
| [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) | 20 | — |
| [event_driven_architecture_guide.md](event_driven_architecture_guide.md) | 15 | 18 |
| [nosql_data_modelling_guide.md](nosql_data_modelling_guide.md) | 14 | 3 |
| personal/jack_liu_profile.md | 7 | 2 |
| [event_stream_processing_guide.md](event_stream_processing_guide.md) | 5 | 5 |
| [ddia_study_companion_guide.md](ddia_study_companion_guide.md) | 5 | 8 |
| banking/oracle_flexcube_data_model_guide.md | 5 | 2 |
| [monolith_to_microservices_guide.md](monolith_to_microservices_guide.md) | 4 | — |
| [domain_driven_design_guide.md](domain_driven_design_guide.md) | 3 | 3 |
| apache_seata_guide.md | 3 | — |
| banking/kafka_guide.md | 3 | — |
| [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) | — | 9 |
| kafka_alternatives_guide.md | — | 5 |
| trading_system_software_architecture_guide.md | — | 3 |
| product_thinking_guide.md | — | 3 |
| durable_ai_agent_workflows_guide.md | — | 4 |
| banking/capital_markets_architecture_guide.md | — | 3 |

**Where my numbers differ from the brief, and why.** The CQRS column matches the dispatcher's figures exactly (20, 15, 14, 7, 5, 5, 5, 4, 3, 3, 3). The "event sourcing" numbers do not all match, and the difference is a definition, not a dispute: the brief's figures are consistent with *occurrences of the exact space-separated phrase* in most files, whereas I counted every form on the line, including hyphenated and capitalised. Counting every occurrence of `event[ -]sourcing` (case-insensitive) I get: event_driven 21, message_queue 13, ddia 8, kafka_alternatives 6, domain_driven 6, event_stream_processing 5, oracle_flexcube 5, durable_ai 4, trading 3, product_thinking 3, nosql 3, capital_markets 3. The largest gaps are in three files the brief under-reported: [event_driven_architecture_guide.md](event_driven_architecture_guide.md) (17 claimed, 18 lines, 21 occurrences), [domain_driven_design_guide.md](domain_driven_design_guide.md) (2 claimed, 3 lines, 6 occurrences) and durable_ai_agent_workflows_guide.md (3 claimed, 4 lines). The brief's description of the DDD guide — that it mentions event sourcing "twice in one paragraph only" — is also slightly off: the phrase occurs **four times in the section 1 boundary paragraph alone** (two as "event sourcing", one as "Event Sourcing", one as "event-sourcing") and twice more in section 2.4. Nothing about the conclusion changes; the counts are printed so that anyone re-running the grep can see what was counted.

The tooling vocabulary is the real finding, and here I reproduce the brief exactly: `event store` appears in **12** files, `EventStoreDB` in **1**, `Marten` in **1**, `upcasting` in **2**, `process manager` in **2**. For contrast: `saga` appears in 48 files and `idempoten*` in 149. An estate that has 149 files on idempotency and one on Marten has read the *theory* of this stack and never once stood up the *store*. That is the profile of a vocabulary without an implementation, and it is what this guide is written against.

[domain_driven_design_guide.md](domain_driven_design_guide.md) is the neighbouring anchor at **708 lines and 13 `##`-level sections**; it defines the aggregate and the domain event (§2) and the strategic design (§3), and it treats CQRS and event sourcing as "compatible extensions, not Evans-2003 core". No file in this repository is *about* CQRS or about event sourcing.

### 1.2 The boundary — what this guide does not own

I cross-reference these rather than re-teach them:

| Topic | Owned by | In that guide |
|---|---|---|
| The aggregate, the domain event, entities and value objects | [domain_driven_design_guide.md](domain_driven_design_guide.md) | §2 |
| Bounded contexts, context maps, the strategic design | [domain_driven_design_guide.md](domain_driven_design_guide.md) | §3 |
| The four topologies and the topology-choice table; which topology for which flow | [event_driven_architecture_guide.md](event_driven_architecture_guide.md) | §4 (and §8 for sagas as a topology question) |
| The modernization framing: strangling a core, CQRS as a migration pattern | [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) | §7 |
| The read-model storage choices (document, key-value, wide-column, graph) | [nosql_data_modelling_guide.md](nosql_data_modelling_guide.md) | §6.2 |
| Transport delivery guarantees: at-least-once, dedupe stores, outbox, lag monitoring | [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) | §10 (remedies), §11 (lag), §6 (dedupe) |
| The service-boundary story: how big a service, what a boundary costs | [monolith_to_microservices_guide.md](monolith_to_microservices_guide.md) | the decomposition and migration sections |

This guide owns **CQRS and event sourcing**: the two decisions, the store that event sourcing needs, the projections CQRS needs, and the bill for both.

### 1.3 The thesis

**CQRS and event sourcing are not a package deal, and the defining failure of this stack is selling them as one.**

- **Event sourcing** is a decision about *where the truth lives*. The append-only log is the system of record; state is a derived view. Its price: the event schema is forever, the aggregate is the transaction boundary, replay and snapshots are a production workload, and "rebuilding" is a permanent capability rather than a one-off migration.
- **CQRS** is a decision about *how many models serve reads*. One write model shaped for invariants, and one or more read models shaped for the query. Its price: eventual consistency becomes product behaviour (a customer sees a balance that has not posted), the read model is disposable and must be rebuildable, and the lag acquires an SLO.

Each is separately applicable and separately priced. Fowler's own CQRS note says it in one sentence: "Strictly CQRS isn't really about events, since you can use CQRS without any events present in your design" (read 1 January 2027). The two decisions are often made together because they *compose* well, not because either requires the other. Every "CQRS project" that died of complexity was, in my reading of the post-mortems, a project that bought the second decision and paid for the first.

**The rule this guide argues:** adopt event sourcing when the audit or temporal requirement is *intrinsic* to the domain — a ledger, a trade, a regulatory record; adopt CQRS when the read shape is genuinely different from the write shape *and* the write invariants are worth protecting. Never adopt either because the diagram looked good. Section 15 prints the case against this thesis at full strength, including the one that damages it most: a plain append-only journal plus a normalised model delivers most of the "audit" claim for a fraction of the cost, and the number that decides between them is usually the **read-rebuild window**.

### 1.4 "Should I use CQRS and event sourcing?"

One paragraph, the answer this guide would give across a table: **no, not as a pair — decide twice.** Choose event sourcing only if you can name the temporal question the business asks that a current-state row cannot answer ("what did we know on the 14th, and what did the rules say then?"), and if that question is a *requirement* rather than an *interest*; a ledger, a trade, a rate-reset history or a case file can clear that bar, and a customer master cannot. Choose CQRS only if you can point at a query the write model cannot serve cheaply or safely, and you are willing to run a second model, a projection, a lag SLO and a rebuild capability forever. If you need audit but not replay, write an append-only journal in the same transaction as the state change and keep the normalised model — that is one table, no projections, no eventual consistency, and it satisfies most auditors. If you need read scale but not history, add a read replica or a reporting database. Take both only when you can state, in a sentence each, the invariant the write model protects and the temporal requirement the log answers — and when you have computed the rebuild window (section 16) and it fits inside the window you can actually take.

## 2. Three Ideas, Three Decisions

DDD, CQRS and event sourcing are three different things that a diagram usually draws as one box. They were named at three different times by different people for different reasons, and they are bought separately.

### 2.1 The dates and the lineage

| Idea | What kind of decision | First named | As verified on 1 January 2027 |
|---|---|---|---|
| **Domain-driven design** | A *modelling discipline* — how you carve the model, the language and the boundaries | Evans, 2003 (per the repository's own guide) | [domain_driven_design_guide.md](domain_driven_design_guide.md) §1; not re-argued here |
| **Event sourcing** | A *storage decision* — the log is the system of record, state is derived | Martin Fowler, 12 December 2005, "Event Sourcing" in the EAA series | The page carries the date 12 December 2005 and describes itself as draft material from the mid-2000s; the *method* (accounts as event sources) predates the name by centuries — see 11.1 |
| **CQRS** | A *model-split decision* — separate models for update and for display | Martin Fowler's bliki, 14 July 2011: "a pattern that I first heard described by Greg Young" | martinfowler.com/bliki/CQRS.html, read 1 Jan 2027. Fowler's Further Reading names Greg Young's 2010 write-up "CQRS, Task Based UIs, Event Sourcing agh!" as "the summary from him that I like best" |
| **The separation of the two** | Fowler's 2017 note | 7 February 2017, "What do you mean by 'Event-Driven'?" | "Strictly CQRS isn't really about events, since you can use CQRS without any events present in your design. But commonly people do combine CQRS with the earlier patterns here" (read 1 Jan 2027) |

Two consequences of that lineage are worth stating plainly. First, **event sourcing is older than CQRS by five years in Fowler's writing** and older than the *name* CQRS entirely; the two were joined later, by the community, because they solved each other's problems. Second, **the person who named CQRS is on record warning against it**: "you should be very cautious about using CQRS… for most systems CQRS adds risky complexity… I've certainly seen cases where it's made a significant drag on productivity, adding an unwarranted amount of risk to the project, even in the hands of a capable team" (CQRS bliki, 14 July 2011, read 1 Jan 2027). Greg Young's own book-length treatment on validation is *Versioning in an Event Sourced System* (Leanpub, minimum $7.99 cash price shown on 1 Jan 2027), and its table of contents is a list of the bills in section 8: "Why can't I update an event?", "Weak Schema", "Changing Semantic Meaning", "Snapshots", "Two Aggregates, One Stream", "One Aggregate, Two Streams", "Versioning Process Managers".

### 2.2 "Simple CQRS" vs "CQRS + event sourcing"

The distinction that the vocabulary collapses, and the one that actually predicts project outcomes:

| | **Simple CQRS** | **CQRS + event sourcing** |
|---|---|---|
| Write model | Domain model over a normalised store | Aggregate rehydrated from its event stream |
| Store | One database (both models may share it) | Event store as system of record, plus read-model stores |
| Join between sides | Same database, or a trigger, or a view, or a synchronous call | A projection consuming the log, asynchronously |
| Read model | Denormalised view / separate schema / read replica | Disposable projection with a checkpoint |
| Consistency | Usually immediate (same transaction) | Eventual, with a measured lag and an SLO |
| Rebuild capability | Re-run the view's SQL; minutes | Replay the entire log; hours to days (section 16) |
| Versioning burden | Schema migrations on tables | Forever-compatible event contracts *and* tables |
| Who pays | One team | One team, forever |

Fowler's own wording for the middle case: "The in-memory models may share the same database, in which case the database acts as the communication between the two models. However they may also use separate databases, effectively making the query-side's database into a real-time ReportingDatabase" (CQRS bliki, read 1 Jan 2027). Most systems that say "CQRS" mean the first column. Most systems that *fail* under the label were in the second — and, per Fowler's 2017 note, sometimes the label was applied to the wrong one: "On one project the capable and experienced project manager told me that event sourcing had been a disaster — any change took twice the work to update both the read and write models. Just in that phrase I can detect a potential confusion between event-sourcing and CQRS… The tech lead on the project claimed the main problem was lots of asynchronous communications, certainly a known complexity-booster, but not one that's a necessary part of either."

### 2.3 The four combinations, and what each costs

| # | Event sourcing | CQRS | What you bought | What it costs | Where it fits |
|---|---|---|---|---|---|
| 1 | No | No | A CRUD store and a domain model | Nothing extra; read-modify-write contention on hot rows; no history | Most systems, most of the time — Microsoft's own framing: "for most systems and most parts of a system, traditional data management is sufficient" |
| 2 | No | Yes | A write model shaped for invariants and a read model shaped for the query, over one database or two | Two models to keep in step; if two stores, a projection and a lag; a rebuild script | Reporting-heavy domains, search screens, high-read low-write systems, read scale independent of write scale |
| 3 | Yes | No | The log as truth, and one derived state you query directly | Foremost: "you cannot query the truth" — every query is a replay or a cache you must maintain. In practice this collapses into #4 | Almost nowhere as a steady state; a stage on the way to #4 |
| 4 | Yes | Yes | The full stack: log as system of record, aggregates as streams, projections for reads | Everything in #2 and #3: two stores, a projection, an SLO, forever-schemas, a rebuild capability | Ledgers, trades, case records, regulatory histories — where the temporal question is intrinsic (section 11) |

Note row 3: **event sourcing without a read model is a design you can hold in your head for about a week**. Chris Richardson's event-sourcing page states the dependency in his own drawback list, verified 1 January 2027: "The event store is difficult to query since it requires typical queries to reconstruct the state of the business entities… As a result, the application must use Command Query Responsibility Segregation (CQRS) to implement queries. This in turn means that applications must handle eventually consistent data." The industry reads that as "event sourcing requires CQRS". It is more accurate to read it as "event sourcing forces *some* answer to the query problem" — a replay-on-request endpoint, a nightly extract, or a projection. Those are all read models; the only question is whether you admit it.

### 2.4 The vocabulary that gets conflated

Five words do most of the damage. Each has one meaning here.

- **Command** — an *intent*, imperative, addressed to one aggregate, may be rejected. `DebitAccount`. A command is not a fact; it can fail, and refusal is a normal outcome.
- **Event** — a *fact*, past tense, already true, immutable. `AccountDebited`. The difference is not grammatical: commands need an owner and a decision, events need a contract and a reader forever. A message named `AccountDebited` that a consumer is expected to act on is a command in a costume — the "passive-aggressive command" that the [event_driven_architecture_guide.md](event_driven_architecture_guide.md) §5 and Fowler's 2017 note both name.
- **Domain event** — the DDD object: something that happened in the domain, named in the ubiquitous language, owned by the aggregate that emitted it. [domain_driven_design_guide.md](domain_driven_design_guide.md) §2 defines it; I do not redefine it.
- **Read model** — a store shaped for one query, populated from the write side. Disposable.
- **Projection** — the *code and its checkpoint* that maintains a read model. It is a process, not a table; that distinction is why section 6 talks about checkpoints and section 13 about stuck projectors.
- **Saga / process manager** — a coordinator that drives several aggregates or services through a multi-step flow, with persisted state, timeouts and compensations. Section 10; the topology questions are in [event_driven_architecture_guide.md](event_driven_architecture_guide.md) §8.

The conflation that costs the most money is *event sourcing* read as *event-driven*. An event-driven architecture can be built with no log, no replay and no temporal claim (event notification is the cheapest topology in the EDA guide); an event-sourced system emits events that other systems may never see. Section 15 turns on this.
## 3. The Aggregate as the Transaction Boundary

### 3.1 What is taken as given

[domain_driven_design_guide.md](domain_driven_design_guide.md) §2 defines the aggregate: a cluster of objects treated as a unit, with one aggregate root, and the rule that everything outside the aggregate may hold only a reference to the root. I take that as given and do not re-teach it. What matters here is the *consequence* of that definition, which the DDD guide states and this guide prices.

An aggregate exists **because an invariant has to hold across several objects at once**. The invariant is what justifies the cluster; the cluster's boundary is drawn where the invariant's reach ends. "The balance never goes below the overdraft limit" spans the balance and the ledger lines; "the order total equals the sum of its lines" spans the order and its items. An invariant must be checked and enforced *atomically*, or it is not an invariant.

Atomicity lives in the transaction. Therefore:

> **the aggregate is the consistency boundary, and in a fully event-sourced design the consistency boundary is the event stream.**

Microsoft's event-sourcing page states the same join from its own vocabulary, verified 1 January 2027: "the entity that owns an eventstream is typically an aggregate, a consistency boundary that receives commands, enforces business rules, and emits events." Greg Young's *CQRS Documents* makes the load/save consequence explicit: "Conceptually an Aggregate is loaded and saved in its entirety… Simply load all of the events for an Aggregate and replay them. There can only ever be a single query on the system" (read 1 Jan 2027). In a relational design the aggregate is a *join*; in an event-sourced design it is a *range query on one stream*. That is the whole of the "how do you load an aggregate" answer (section 5.1).

### 3.2 One command changes one aggregate

The rule in the fully event-sourced design: **one command is handled by one aggregate instance and appends to one stream.** Not one rule of thumb — the rule that makes the rest coherent. Three reasons, in order of how much pain they cause when violated:

1. **The concurrency check becomes a single version compare.** Appending with `expectedVersion = n` to one stream is one atomic decision (section 4.1). Two streams means two appends, two checks, and no atomic way to fail both.
2. **The invariant has an owner.** If a command's validity depends on another aggregate's state, the invariant is enforced over a set the aggregate does not own — and the boundary has been drawn in the wrong place (a DDD problem, not a CQRS problem; see [domain_driven_design_guide.md](domain_driven_design_guide.md) §2).
3. **Replay stays a function of one stream.** Rebuilding an aggregate from its own events must not require other streams, or replay acquires a dependency graph and replay ordering becomes a scheduling problem.

The cost of the rule is the case it forbids: the flow the business actually wants, which touches two aggregates. That case is section 3.3, and it is *most* banking flows — a transfer debits one account and credits another; a trade settles two legs; a payment reserves on the customer and posts to the ledger.

### 3.3 When the model needs two aggregates: the process manager

You do not get to widen the aggregate. You get four options, and the first is a design smell:

| Option | What it is | Cost |
|---|---|---|
| **Widen the aggregate** | Put both accounts in one aggregate | Every transaction on either account now contends on one stream (3.4). A single hot aggregate serialises the product. Rejected for anything with volume |
| **One command, two appends, no coordination** | Handler appends to both streams | Not a transaction. A crash between appends leaves one side applied; the invariant is now a hope |
| **Process manager (saga)** | A durable coordinator that issues a command to each aggregate in turn, remembers where it got to, compensates on failure, times out | A new component, a new store for its state, a new failure mode, a new thing to monitor. But it is the only option that finishes |
| **Pick a different aggregate** | Make the *transfer instruction* the aggregate and let balances be projections | Shifts the invariant question: "no overdraft" must then be enforced by a reservation that spans the instruction and the account — i.e. you still need a process manager, plus a reservation concept |

The process manager is the standard answer and is section 10. Its shape in the banking case, stated now so the arithmetic later has something to attach to: `reserve funds on the account` (command 1, aggregate = account) → `post the entry` (command 2, aggregate = posting/journal) → `confirm or release` (command 3, aggregate = account). Three streams, three optimistic appends, one coordinator with persisted state. What the system has given up is one thing: **a transfer is no longer atomic as a product fact.** That is not a CQRS/event-sourcing penalty — a bank's payment is not atomic today either; the scheme, the clearing window and the return payment are the real world — but a designer must say so out loud, because the first stakeholder who reads "event sourcing gives you consistency" will assume otherwise.

### 3.4 The concurrency implication: two writers on one stream

Two appends at the same expected version cannot both succeed. That is the *feature*: it is how "no overdraft" survives concurrency. It is also the *limit*: one aggregate instance is a single writer.

- **Throughput ceiling.** An aggregate with one account is a serial stream. Concurrent commands to the same account queue behind each other; the retry loop (5.3) is what turns "queued" into "succeeded". An aggregate with a million accounts, one stream per account, parallelises perfectly.
- **The hot aggregate.** The failure pattern is an aggregate the whole business transacts through: a "system" account, a nostro, an FX position, a single house ledger with balance semantics, a shared sequence. Every payment in a bank's day debits a suspense account. Put that in one stream and the day's traffic is serialised through one row-version counter. The fixes are all modelling, not infrastructure: split the account into synthetic child accounts, make the aggregate the *posting* and let the balance be a projection with a reservation, or batch the high-frequency postings into one command that appends one event (which is what the clearing files already do).
- **The check is cheap, the retry is the cost.** A version compare is a row lock and a compare; the bill arrives when the retry rate is high, and it is paid in latency and in wasted work (section 5.3).

## 4. The Event Store: Contract and Minimum Schema

### 4.1 The contract

Whatever product or table you use, the store has to honour six things. If any of them is missing, the design is not event sourcing; it is a log-shaped table.

1. **Append-only.** A recorded event is never updated and never deleted (with the erasure caveat in 4.7). Greg Young's *CQRS Documents* has a section titled "There is no Delete": "It is not possible as previously jump into the time machine and say that an event never happened… As such it is necessary to model a delete explicitly as a new transaction" (read 1 Jan 2027).
2. **One stream per aggregate instance.** Stream identity = aggregate type + aggregate id. The stream is the aggregate's history, in order.
3. **A monotonic version within a stream.** Events are numbered 1..n per stream, with no gaps in the *business* version. The version is what "which state did I decide against" means.
4. **An expected-version check on append.** The append succeeds only if the stream's current version equals the version the handler read. This is optimistic concurrency, and it is the store's job, not the application's.
5. **A durable record before any consumer sees it.** The event is on disk (and, in a cluster, replicated to the acknowledged level) before the projection is offered it — otherwise the read side can be ahead of the truth, which is the one thing event sourcing cannot survive.
6. **A position to resume from.** Whether it is a global log position, a per-stream version, or both, a consumer must be able to say "I have processed up to here" and mean it durably (section 6).

### 4.2 The minimum schema

A minimal, product-agnostic shape. Every field earns its place; the two that teams most often drop are *metadata* and *global position*, and both are paid for later.

| Field | Example | Why it must exist | If you drop it |
|---|---|---|---|
| `stream_id` | `account-834712` | aggregate identity | you cannot load an aggregate |
| `version` | `41` | expected-version check; stream order | no optimistic concurrency, no "state I decided against" |
| `event_type` | `AccountDebited` | dispatch, schema lookup, upcasting | you parse payloads to find out what happened |
| `data` | `{"amount":{"ccy":"SGD","minor":15000},"ref":"PAY-…"}` | the fact | — |
| `metadata` | `{"causation_id":"cmd-…","correlation_id":"trx-…","actor":"tellernet","schema_version":2}` | traceability, lineage, the Actor/BCBS 239 story | you cannot answer "what did we know when", or reconcile an incident |
| `recorded_at` | `2027-01-01T09:15:22.418Z` | the store's clock, ordering evidence, temporal queries | you cannot order across streams, or audit against a wall clock |
| `global_position` | `99,120,447` | total order for a subscription to resume from | a projector cannot restart without rescanning every stream |

Two design notes that save real pain. **Keep the business timestamp apart from `recorded_at`.** A posting has a value date and a booking date; the store's `recorded_at` is neither — it is when the store learned about it. Mixing them is how a back-valued payment corrupts a temporal query. **Put the schema version in the metadata, not in the type name.** `AccountDebited` + `schema_version: 2` survives; `AccountDebitedV2` is a type that the next change will have to keep alive forever (section 8).

### 4.3 Ordering: per stream only

**The guarantee you have is per-stream order.** Events in `account-834712` are in the order the aggregate produced them, and that is the order a replay must use. There is no global business ordering between accounts, and there must not be one: a "total order of all events" is a single-writer bottleneck.

A **global position** exists for a different purpose — resumption. It tells a subscription "the next event you have not seen is at position 99,120,448", which is what makes a projector restartable. It is a *store-internal* sequence, not a business fact: two accounts' events at positions 5 and 6 have no meaningful order between them beyond "the store wrote 5 first". The one place this distinction bites is a projection that needs to merge two streams into one row (a "transfer" view reading both legs): it must not assume the position order reflects the business order, because the legs were appended by two commands minutes or days apart.

Vendor claim versus design fact: Kurrent (the product formerly called EventStoreDB) markets "Global event ordering" as an "Immutable, globally ordered log providing chronological sequencing across all events" (kurrent.io/event-store, read 1 Jan 2027). Read it as "a total position that consumers can resume from" — which is exactly the resumption property above — rather than as a promise that cross-stream ordering is meaningful to your domain.

### 4.4 Idempotency keys and at-least-once consumers

The store delivers at least once; [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) owns the delivery semantics. Two consequences here:

- **A command carries an idempotency key**, and the handler records it in the same atomic step as the append (an inbox table keyed `(consumer, command_id)`, or a unique constraint on a `command_id` column in the appended event's metadata). Otherwise a client retry after a timeout debits twice. Microsoft's compensating-transaction page says the same for a step that "might run multiple times when retried, so design each step as an idempotent command" (read 1 Jan 2027).
- **A consumer dedupes on the store's own identity**, not on a payload hash. The natural key is `(stream_id, version)`; an event seen twice is the same `(stream_id, version)` twice. Cheap, exact, and it survives a payload change.

### 4.5 The options

| Option | What it is | Strengths as a system of record | Costs | Read at source 1 Jan 2027 |
|---|---|---|---|---|
| **A dedicated event store** (EventStoreDB, now KurrentDB) | Purpose-built database: streams, versions, subscriptions, projections | Streams, optimistic concurrency and catch-up subscriptions out of the box; the vendor states the store "IS the audit log" (vendor claim) | A new datastore with a small talent pool; a second operational discipline; the vendor's projection subsystem has its own limits (JSON-only bodies, projections run on the leader, write amplification) | kurrent.io/event-store and docs.kurrent.io/server/v26.0/features/projections |
| **An embedded event store** (Marten, on PostgreSQL) | A library that uses PostgreSQL as the event store and its JSONB documents as read models | The event store *is* your existing database: one backup, one connection pool, one ACID transaction covering the append and the outbox | Postgres shaped for both workloads; stream volume eventually needs tuning; no dedicated projection engine | martendb.io: "Use proven PostgreSQL database engine… as the underlying data store" |
| **A table in the existing database** | `events(stream_id, version, type, data jsonb, metadata jsonb, recorded_at)` with a unique index on `(stream_id, version)` | Cheapest possible start: your transaction, your backup, your DBAs. The unique index gives you the expected-version check for free | You build the subscription, the checkpoint table and the projector yourself; a single table becomes a partition/tuning exercise | design note, not a vendor page |
| **A log with retention** (Kafka and similar) | Topic per aggregate type or per stream; ordering per partition | Throughput, replay by offset, the operational ecosystem of the streaming world | **Not a store by default.** Retention is a policy, compaction is by key not by version, there is no expected-version check, and a per-stream version has to be synthesised | see below |

**Why a log with retention is not an event store.** Jay Kreps — Kafka's initial developer — makes the strongest case *for* Kafka as storage, and even that case rests on you deciding to operate it as one: "Obviously this is possible, if you just set the retention to 'forever' or enable log compaction… The short answer is that it's not insane, people do this all the time, and Kafka was actually designed for this type of usage." But he immediately raises the bar: "Treating Kafka as a primary store does mean raising the bar for how you run it, though. Storage systems rightly have a huge burden in terms of correctness, uptime, and data integrity… [you] need to know the limitation the system has" (confluent.io/blog/okay-store-data-apache-kafka, read 1 Jan 2027 — a vendor blog written by the vendor's CEO, so read it as advocacy with a real technical argument inside). Three specific gaps for our purposes: **retention is finite unless someone remembers to change it** (a default of seven days is a silent data-deletion policy for a system of record); **ordering is per partition**, so a stream that outgrows a partition silently loses per-stream order; and **there is no expected-version check**, so two writers on one key both succeed and one event overwrites nothing — you simply get both, in whichever order the partition chose. Compaction, which Kreps offers for the "reload from offset zero" use case, keeps the last value per key by design; that is the opposite of keeping every version, which is what event sourcing is.

### 4.6 Retention: "never delete the truth"

The store grows forever. That is the price of the property: "for the same lifetime as the application state itself", in Fowler's words from the 2005 write-up. Two rules follow and one conflict:

- **Rule 1: archival is not deletion.** Old streams can be moved to object storage in the same versioned form; the store can keep a manifest. What may not happen is *rewriting*: an "optimised" store that drops intermediate events is a state store with a changelog.
- **Rule 2: stop growth before it stops you.** Forecast it (section 9.4, and the arithmetic in 16.3), and decide at year one whether the store is a database you grow or a database you partition by time.
- **The conflict: erasure.** PII does not go away because the log is append-only. The practical resolution is to keep the log free of personal data (identifiers, not names), which is also what pays in section 8; where personal data is unavoidably in the payload, the technique is to encrypt the field with a per-subject key and throw the key away on an erasure request (crypto-shredding), leaving the ciphertext in place. That preserves the log's integrity while honouring the erasure — and it must be designed before the first event is written, because retrofitting it to a billion events is its own migration.

## 5. The Write Side: Command Handling End to End

### 5.1 The pipeline

One command, end to end, in six steps. Every step has a well-known failure mode.

```
command ──▶ [1] validate shape + idempotency ──▶ [2] load stream ──▶ [3] rehydrate aggregate
                                                   (from version)       (apply events, fast-forward)
        ──▶ [4] decide (invariants) ──▶ [5] append (expectedVersion) ──▶ [6] publish / notify
                                          ▲ conflict ── retry from 2
```

1. **Validate the shape, not the business rule.** Malformed, unauthorised, or a duplicate of a command already handled (idempotency key, section 4.4). Business validation needs the aggregate's state, so it happens at step 4.
2. **Load the stream.** Read from the snapshot's version (section 9.1) plus every event after it, or from the beginning if there is no snapshot. One query, one stream — "there can only ever be a single query on the system", in Greg Young's phrasing.
3. **Rehydrate.** Apply each event to an empty aggregate. Every event type has an `apply` function; there is no other way to build an aggregate. This is why the aggregate has no public setters and no constructor that takes arguments: it can only *be built by its history*.
4. **Decide.** The command's handler runs the invariants against the state and produces either new events or a rejection. Rejection is a normal return path, not an exception that a retry can fix.
5. **Append with the expected version.** The version the handler read at step 2, not the state it thinks it has. `appendNewEvents(streamId, expectedVersion, events)` — atomic, all or nothing.
6. **Publish.** After the append commits, the store notifies subscribers (a catch-up subscription, a notification, a poll on the global position). Publishing before the commit is the dual-write bug; [event_driven_architecture_guide.md](event_driven_architecture_guide.md) §6 and [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §10 own the outbox remedy. In an event-sourced design the *store itself* is the outbox: the events are already durable, so the "publish" step is a reader, not a writer, and the exactly-once illusion of the dual write disappears.

### 5.2 The rule: no side effects, no clock, no randomness inside the aggregate

**Nothing inside the aggregate may depend on anything outside the stream.** No wall-clock read, no random ID, no call to another service, no lookup in another table, no locale-dependent date parse, no floating-point accumulation whose result depends on the platform. Everything that varies must arrive as *part of the command* (the timestamp the caller decided, the id the caller generated) and be recorded in the **event**.

The reason is replay, stated as a property: **replay must be deterministic**. If the aggregate reads `Instant.now()` when applying an event to decide what the event means, then rehydrating the same stream tomorrow produces a different aggregate. The store is then not a source of truth; it is a source of suggestions. The symptoms are real and they arrive late: a rebuild produces a read model that does not match the live one, a temporal query returns a balance that never existed, a "no overdraft" check passes on replay that failed in production.

Fowler's 2005 write-up names the same constraint from the outside: replay "becomes problematic when results depend on interactions with outside systems". And his 2017 note repeats it as one of event sourcing's three problems: "Replaying events becomes problematic when results depend on interactions with outside systems. We have to figure out how to deal with changes in the schema of events over time."

Two corollaries that teams resist:

- **Timestamps come from the command.** `command.effectiveAt` (or `command.requestedAt`) is written into the event; the aggregate uses *that*, never its own clock. `recorded_at` is the store's, and is not an input to the decision.
- **The aggregate is not the place for "did the payment network accept it".** An external answer is a *fact that arrives later*, so it becomes a new event produced by a new command (`PaymentAuthorised`, `PaymentDeclined`), appended after the external call returned. The call happens in the handler *outside* the aggregate, and the aggregate only ever sees its outcome as a command's data.

### 5.3 The concurrency conflict and the retry loop

The append at step 5 can fail because another writer appended first. Handling:

| Step | What to do | What not to do |
|---|---|---|
| Detect | `expectedVersion != currentVersion` → conflict | swallow it and append anyway (that is the lost update) |
| Retry | Re-load from the new version, re-replay, re-decide: the invariant may now legitimately fail | retry the *decision* against the stale state |
| Bound | 2–3 attempts, with jittered backoff | unbounded retry on a hot aggregate — that is a queue, not a retry |
| Give up | Return a conflict the caller can handle ("please retry"), or route to a process manager | surface it as a 500 |
| Measure | **retry rate per aggregate** | discover it from a latency graph in production |

A retry that *reuses* the idempotency key must not double-append. A retry that gets a different answer (the second attempt finds the balance no longer suffices) is correct behaviour and must be surfaced as a business rejection, not as an infrastructure error. Get this wrong and the bank has an account that never goes overdrawn because conflicting debits simply "failed" — and no record of the attempt.

### 5.4 Validation before vs after loading

- **Before loading** ("shape validation"): the request is well-formed, the actor is authorised, the idempotency key is not already used. Cheap, no state, can be done at the edge — Microsoft's CQRS page puts this in the client-side-validation row: "Validate specific conditions before you send the command to prevent obvious failures" and, server-side, "Enhance the business logic to handle edge cases and failures gracefully" (read 1 Jan 2027). It is also where the *product* decides whether to disable the button.
- **After loading** ("business validation"): the invariant — sufficient funds, limit not breached, state transition legal. Can only be done with the aggregate in hand, in the same atomic step as the append. Nothing may sit between the check and the append: a check that reads, then a service call, then an append is a check against the past.

The failure mode to name: **validating against a read model.** The read model is eventually consistent and disposable (section 6.4); a business rule validated against it is validated against a number that was some milliseconds or minutes old, and against a store you are allowed to rebuild. Read models answer *queries*; they must not answer *decisions*. The exception is a soft check for user experience ("this might fail because the balance looks low") — which is advice, not enforcement.

### 5.5 What a command handler must not do

A short denial list, each item a real incident somewhere:

- **Query another aggregate to decide.** That is a cross-aggregate invariant (section 3.3). If the handler loads `Account` and `Customer` and decides using both, it has made a transaction of two streams without a transaction.
- **Call an external service inside the decision.** The call is a side effect; the answer is a future fact. If the call must gate the decision, the flow is a process manager (section 10) with a reservation, not a handler with a `restTemplate`.
- **Publish to a broker before committing the append.** The dual write, and the one event-sourcing actually solves for free if you resist it.
- **Write to a read model directly.** That is the projection's job, and its checkpoint is the proof of what it has seen (section 6).
- **Hold a lock between the load and the append.** The expected-version check is the lock; the transaction is the append. A `SELECT ... FOR UPDATE` on a read model or a Redis lock around the handler reintroduces the contention CQRS was supposed to reduce.
- **Return "success" before the append is durable.** The command's acknowledgement means "the fact is recorded", not "the handler ran".

## 6. The Read Side: Projections, Checkpoints, Disposability

### 6.1 A projection is a function plus a checkpoint

The definition this guide uses, because it is the one that makes operations tractable:

> **A projection is a function from the event stream to a read model, together with a durable checkpoint recording which event it last applied.**

That is two artefacts and a discipline. The function is code, deployed like code, testable in isolation (section 13). The checkpoint is a row somewhere — `(projection_name, position, updated_at)` — and it is what turns "rebuild the world" from a migration project into a button. Kurrent's own documentation puts the checkpoint at the centre of the mechanics: a projection "starts up from a checkpoint, [and] first goes through all the events after that checkpoint"; and resetting a projection "will also reset the checkpoint… the projection will start processing events from the beginning of the event stream and not from the latest checkpoint" (docs.kurrent.io, read 1 Jan 2027).

Three properties of the checkpoint that are easy to miss:

- **It is written in the same transaction as the read-model change.** Otherwise the projection applies an event twice after a crash, or skips it. One transaction per batch: apply events, upsert rows, advance the checkpoint.
- **It is the source of the lag metric.** `lag = store_head_position - checkpoint.position`; that is the number behind section 7.4.
- **It can be reset, deliberately.** Resetting the checkpoint *is* the rebuild. A projection whose checkpoint cannot be reset is a read model that cannot be rebuilt — and a read model that cannot be rebuilt is not a read model, it is a second system of record.

### 6.2 Idempotence, because delivery is at least once

A projector will see the same event twice: after a crash between the read-model write and the checkpoint advance, after a rebalance, after a deliberate replay, after an operator resets the checkpoint to a slightly earlier position. Therefore the projection must be idempotent, and the practical forms are:

| Form | Mechanism | When it is enough |
|---|---|---|
| **Upsert by key** | `INSERT … ON CONFLICT (id) DO UPDATE SET …` derived from the event's full content | The row is a projection of the *latest* event's content (a balance recomputed *from* the event is risky; a balance summed *by* the event is fine if you replace rather than add) |
| **Dedupe table** | `(projection, stream_id, version)` written in the same transaction | Any incremental accumulation; the general answer |
| **Idempotent SQL** | `UPDATE acct SET balance = :newBalance WHERE id = :id` with `:newBalance` from the event | Only if the event carries the post-state, which it should for a balance |
| **Version-guarded row** | `WHERE last_version < :version` | Out-of-order delivery is possible (see 6.3), so the guard matters |

The trap: `balance = balance + amount` is *not* idempotent, and it is what everyone writes first. Either the event carries the resulting balance, or the update carries a dedupe guard. The second is better in a bank, because a replayed deposit must not be silently double-counted even once.

### 6.3 Ordering: per stream, and a global position for resumption

A subscription resumes from a position, so the projector has a total order over the log; but the *business* order it must respect is per stream. Design rules:

- **Partition by stream id** if the projection workers run in parallel, so one stream is handled by one worker and order within the stream is preserved.
- **Make the projection tolerant of a re-ordered cross-stream read.** Two streams' events can arrive in either order; a read model that needs "both legs of a transfer" must key on the transfer id and treat a partial application as legitimate interim state.
- **Assume the checkpoint can go backwards.** A rebalance, a reset, an operator decision — the projection must be safe from any position. That is the same property as idempotence, seen from the other side.

### 6.4 The read model is disposable

This is the design rule the whole section rests on, and Microsoft states it in one sentence on its materialized-view page (read 1 Jan 2027): "A key point is that a materialized view and the data it contains are completely disposable because they can be entirely rebuilt from the source data stores. Query consumers don't update the view directly… so it's a specialized cache."

Disposable means, concretely:

- **Nothing else writes to it.** No batch job, no "one-off" fix, no ad-hoc report landing in the same tables. The moment another writer touches it, the checkpoint no longer describes the contents and the rebuild is no longer equivalent.
- **It can be dropped and recreated in a runbook**, from an empty schema, with no manual steps. If rebuilding needs a DBA to restore a dump, it is not a read model.
- **Its schema can change and be re-projected.** Add a column: change the projection, reset the checkpoint, rebuild. The event store is not rewritten (section 8).
- **Its loss is an availability incident, not a data incident.** That is the honest way to describe a projection outage to the business, and it is only true if the rebuild exists.

### 6.5 Synchronous vs asynchronous projection

| | **Synchronous** (in the command's transaction, or immediately after) | **Asynchronous** (a subscription consuming the log) |
|---|---|---|
| Lag | Zero | Measured, bounded by an SLO |
| Consistency the customer sees | Read-your-writes trivially | Needs the tricks of section 7.2 |
| Availability coupling | The command fails if the read model is unavailable | The command succeeds; the read side catches up |
| Failure mode | A read-model defect blocks writes | A read-model defect produces lag and stale screens |
| Rebuild | Same as any write path | Reset checkpoint, replay |
| Fits | A single database with a materialised view or view table; a small team | Independent read stores, read scale, several read models, reporting |

The middle case is worth naming because it is most projects: **synchronous within one database, asynchronous where the read store is separate.** Don't split what you can't operate is section 12's rule and it applies here.

### 6.6 One log, many read models

The payoff of the whole design, and the reason "the read shape is genuinely different" is the CQRS trigger: the same log feeds a customer balance screen (denormalised, one row per account), a transaction list (indexed by date and amount), a risk aggregation (summed by product and counterparty), a search index (full-text on narrative), and a PDF statement (generated on demand). Each is a projection with its own checkpoint and its own lag. Adding a read model is *adding a projector*, not *changing the write model* — which is exactly what a normalised schema cannot offer, and the strongest argument on the case-for side of section 15.

### 6.7 What the vendor documentation calls these

Microsoft's event-sourcing page lists the related patterns by name, and they are the ones this section has described under other words (read 1 Jan 2027):

- **Materialized View** — "the data store that you use in an event sourcing system typically isn't suited for efficient querying. Instead, a common approach is to generate prepopulated views of the data at regular intervals or when the data changes." This is the read model.
- **Compensating Transaction** — "the system doesn't update existing data in an event sourcing store. Instead, it adds new entries… To reverse a change, it uses compensating entries because it can't reverse the previous change." This is section 10.
- **Domain analysis for microservices** — "the entity that owns an eventstream is typically an aggregate". This is section 3.

**Change data capture (CDC)** is the sibling technique: a log derived from a normalised database's own write-ahead log, consumed by projectors. It gets you the read models without the event sourcing decision — the truth stays in the tables and the log is a by-product. The repository's change_data_capture_solutions_guide.md covers the products; here the point is the trade: CDC gives you the read side of this architecture and none of the temporal claim, because the WAL contains *changes to rows*, not *business facts*, and it is retained for days, not for the life of the system.
## 7. Consistency, in Product Terms

### 7.1 The statement to put in the design document

> **Strong consistency inside the aggregate; eventual consistency between aggregates and between the write model and every read model.**

That sentence is the whole of the guarantee, and it is worth printing because the alternative sentences are all false: "the system is eventually consistent" (it is not, inside an aggregate) and "event sourcing gives you consistency" (it gives you *atomicity per aggregate* and *history*; it gives up nothing you had, but it does not give you cross-aggregate atomicity either).

Fowler's 2011 caution is the product translation: "Having separate models raises questions about how hard to keep those models consistent, which raises the likelihood of using eventual consistency" (read 1 Jan 2027). "Raises the likelihood" — not "requires". The design decision is whether the read model is on the same transaction (6.5) or on its own.

### 7.2 The customer who sees a balance that has not posted

The scenario, written the way a customer experiences it:

1. 09:15:22.418 — the customer transfers SGD 500 through the mobile app. The command is accepted; the append commits; the app returns 200 with a reference.
2. 09:15:22.5 — the app reloads the balance screen and calls the query API.
3. The query reads the read model, which the projector has not yet updated (its checkpoint is behind). The screen shows the *pre-transfer* balance.
4. The customer, seeing no movement, taps "transfer" again.

What the design has to do, in order of preference:

| Mechanism | How it works | Cost |
|---|---|---|
| **Read-your-own-writes** | The client sends the command's reference (or the aggregate's stream id and the version it read) to the query; the query waits until the projection's checkpoint is *at or beyond* that version, for that key, or falls back to the write model | A wait on the query path with a bound (e.g. 500 ms then fall back); needs per-key lag visibility |
| **Optimistic UI** | The screen shows the transfer as "pending" immediately, from the command's own data, not from the read model | Product work; must be reconciled when the projection catches up or the command fails |
| **"Pending" as a first class state** | The write model has a state for "accepted, not yet applied to all models"; the read model renders it | A state in the domain, a migration, a query change |
| **Polling** | The client polls the query until the pending item appears | Latency for the customer; load on the read path |
| **Synchronous projection** | 6.5 | Couples write availability to the read model |

The right answer for a bank's balance screen is usually the first two together: **optimistic UI plus a bounded wait**. The wrong answer, and the one that causes duplicate payments, is neither — a screen that reads a stale projection and gives the customer no indication that it is stale.

### 7.3 "Pending" is a domain concept, not an apology

If the read side lags, the product has states that lag. Name them, model them, and test them:

- **Accepted** — the command committed; the fact is in the log.
- **Applied to the balance** — the projection has caught up for this account.
- **Posted to the general ledger** — a different projection, a different lag, a different SLO.

A statement that says "your transfer is being processed" is honest; a screen that simply omits the transfer is a lie that the customer cannot distinguish from a lost payment. The strict version of the rule: **never let a read model be the only evidence that something happened.** The evidence is the event; the read model is a convenience.

### 7.4 The per-read-model lag SLO and its alert

The lag is not one number. Each read model has its own:

| Read model | SLO (illustrative) | Alert | Why this number |
|---|---|---|---|
| Account balance (mobile/online) | p99 < 2 s, max < 30 s | warn 30 s, page 5 min | the time in which a customer can be misled into a duplicate |
| Transaction list / statement | p99 < 60 s | page 10 min | "the statement is wrong" is a complaint; minutes-old is tolerable, hour-old is not |
| Search index | p99 < 5 min | ticket | nobody decides money on search |
| Risk / regulatory aggregation | p99 < 30 min | ticket, then page at the reporting cutoff | [../banking/risk_data_aggregation_guide.md](../banking/risk_data_aggregation_guide.md) owns the timeliness principle; see 11.5 |
| "Projection has stopped" | checkpoint age > 15 min with no advance | page | a stuck projector is invisible in a lag graph that only compares positions |

Two rules about the alert, learned from operation: **alert on the checkpoint's age as well as on the gap** (a projector that is 200 events behind and catching up is healthy; one that is 2 events behind and has not moved in ten minutes is broken), and **alert on the *rate* of retries of the command path** (5.3), because a hot aggregate looks like a slow query.

### 7.5 Cross-context consistency and the process manager

Between bounded contexts there is no transaction, and the process manager (section 10) is where consistency is manufactured as a sequence of steps that can be compensated. The shipping pattern for the product to describe is:

> "Your payment is confirmed by the bank (step 1) when the funds are reserved; it is completed when the beneficiary's bank confirms (step 3). Between those, the payment is *processing* and can be cancelled."

That sentence is not a technical caveat — it is the product, and it exists because the coordination is not atomic. [event_driven_architecture_guide.md](event_driven_architecture_guide.md) §8 owns the topology (choreography vs orchestration) and the compensation vocabulary; this section only claims the *product* consequence: if you cannot name the intermediate states a flow passes through, you cannot run the flow.

### 7.6 The honest statements, and who must hear them

Three claims to make explicitly, in the design review, in writing:

1. **"A balance shown on a screen may be up to N seconds old, and during a rebuild up to X hours old."** The second half is the one teams forget, and it is the reason a rebuild is a change-management event (section 9.6).
2. **"A transfer is two or more facts, and a failure between them leaves intermediate state that ops must be able to see."** If ops cannot query "payments in a reserved state", the process manager is not operable.
3. **"The log is the record; the read model can be wrong for a while and can be rebuilt."** If that sentence is impossible in the bank's governance vocabulary — if every store is presumed authoritative — the eventual consistency part is not going to be accepted by the people who audit it, whatever the engineers think.

## 8. Schemas Are Forever

### 8.1 The additive rule

The rule that makes the rest livable: **an event that has existed may only gain fields, and those fields must be optional.** Anything else is a new event type.

| Change | Verdict | Why |
|---|---|---|
| Add an optional field | Safe | Old readers ignore it; new readers see it (or its default) |
| Add a required field | Not safe | Old readers must then invent a value; new readers must reject old events |
| Rename a field | Not safe | It is a deletion plus an addition; readers of the old name now see nothing |
| Change a type (`string` → `object`, cents int → money object) | Not safe | Same reason, worse: silent misinterpretation |
| Delete or repurpose a field | Never | The field you cannot delete: every column of data outside the store, and every report, may be derived from it |
| Change the *meaning* while keeping the shape | Never without a new type | This is the one that beats every versioning scheme — Greg Young's table of contents has a chapter titled "Changing Semantic Meaning" |

Also: **an event type is not a message schema.** If the same event is also published to a broker, the broker's contract may have a compatibility rule (backward/forward/full) enforced by a registry; the store's contract is stronger, because the store keeps every version for the life of the system. [event_driven_architecture_guide.md](event_driven_architecture_guide.md) §9 owns the registry and its compatibility modes; here, the store must be able to read *all* of its own history forever, which is a stricter requirement than "the last two versions are compatible".

### 8.2 Upcasting vs in-place migration

| | **Upcasting** (transform on read) | **In-place migration** |
|---|---|---|
| What it is | A function from the old event version to the current shape, applied in the loader | Rewrite the stored events to the new shape |
| Preserves the log | Yes | **No** — it rewrites the record, which is the one thing event sourcing forbids |
| Cost | A growing set of translators, each with a test; a load path that runs them | A once-off batch, irreversible, and a new version of the truth that cannot answer "what did we know when" |
| Where it belongs | The default | Only for a store that is not really the system of record — at which point you are not event sourcing |

Greg Young's book handles this at length under "Weak Schema" and "Negotiation", and offers the practical trick that keeps upcasting cheap: **write events as a weak schema** (a map of named fields, with no positional structure), so that the loader can apply a default, a rename, or a wrapper without a rigid parser. The opposite school — strict schema, Avro or Protobuf, every version enumerated — gets schema guarantees at the cost of needing a registry and a new type for every change. Neither is wrong; the wrong choice is to start with a strict schema and no registry, which is a class of failures that only appears after the first deployment.

### 8.3 The event catalogue and its ownership

An event-sourced system has a public interface *inside* it, and it is the event catalogue. The rules:

- **Every event type has an owner** — the aggregate and bounded context that emits it — and that owner approves changes. Ownership is the [domain_driven_design_guide.md](domain_driven_design_guide.md) §3 answer applied to a schema: the team that owns the context owns the event.
- **The catalogue records, per type: name, owner, schema, versions, the aggregate that emits it, who consumes it, and the date of the last change.** A missing catalogue is the reason a six-month-old event cannot be safely changed.
- **Once anything else has consumed the event, it is a public interface.** That includes a read model inside the same service, because a read model is *code you do not redeploy* when it is mid-rebuild. It includes a report, an extract, an analyst's notebook, and the regulator's format. The moment the first consumer exists, the additive rule applies with no exceptions and no "we'll fix the consumer" clause.
- **The contract test is part of the build.** For each event type, a test that instantiates the *oldest* version shipped and asserts the current loader still produces a valid aggregate (section 13.2). A schema change that breaks it does not merge.

### 8.4 Serializer choice

| Serializer | Fit | Cost |
|---|---|---|
| **JSON** (with a schema-version field) | Default choice for most event stores; human-readable events are an operational asset at 3 a.m.; Kurrent's projections require JSON event bodies, which is itself a signal about where the ecosystem is | larger records (the 1.4 KB per event in section 16 is JSON-plus-metadata, illustrative); no compaction-level typing; "optional field" discipline is by convention |
| **Avro / Protobuf** | Compact, typed, registry-friendly; strong compatibility tooling | you need a registry, a build step and a strict schema discipline, and the registry becomes a dependency of the replay path — an offline rebuild now needs the registry to be up |
| **Hybrid** | Avro on the wire to consumers, JSON in the store | two contracts to keep in step, which is the thing the additive rule exists to prevent |

The decision rule I would use: **choose the serializer the rebuild path can run without external dependencies.** A rebuild that requires a schema registry, a build tool and a network is a rebuild that will not be run under pressure.

## 9. Snapshots, Replay and Time

### 9.1 What a snapshot is, and when to take one

A snapshot is the aggregate's state at a version, stored so that loading does not replay the whole stream. Greg Young calls it a *rolling snapshot* and describes exactly the arithmetic: "there may be a very large number of events between the beginning of time and the current point… The solution is to use a Rolling Snapshot, to place a denormalization of the state at a given point in time. It would then be possible to only play the events from that point in time forward" (read 1 Jan 2027).

Three properties that make snapshots safe:

- **A snapshot is keyed to a version** and is valid only at that version. Loading: read snapshot at version v, then replay v+1..n. Never trust a snapshot without recording which version it was taken at.
- **A snapshot is a cache.** Dropping it costs time, not data. Deleting all snapshots and replaying everything must produce identical state (that is the rebuild test, 13.3). A snapshot schema change means deleting snapshots, not migrating them — Young's note on the memento pattern makes exactly this point: separate the snapshot's versioning from the domain object's.
- **Do not start with snapshots.** Young's own advice: "It is generally recommended to handle development without snapshotting as it can always be introduced later as a simple performance enhancement." Start with none; add them when a load-time measurement says so.

**When to take one** — the threshold rule, in priority order:

1. **Every N events per stream** (e.g. N = 200; the arithmetic is in 16.3 and 16.4). Simple, predictable replay cost of at most N.
2. **On a size threshold** (stream events exceed X, or the aggregate is expensive to build — a large trade book, a portfolio).
3. **On a read-pattern threshold** (a specific hot stream that is loaded more than the rest — the hot aggregate of 3.4).
4. **Not on a timer**, unless the timer writes at the stream's current version, because a snapshot taken against a stale version is a wasted write.

Snapshots cost storage and a write on the command path (or a background writer). They buy back the load time. The trade is a measurement, not a religion, and the numbers are in section 16.

### 9.2 Replay cost arithmetic

The formula a design review should demand:

```
cold rebuild time = total events in the store
                    ÷ projection throughput (events/second)
                    ÷ parallel workers
```

Note three often-forgotten terms in it: **the total is the whole history**, not the current year (a read model rebuild cannot start mid-history unless the projection is designed to); **the throughput is the projection's, including its read-model writes**, which is far lower than the store's read throughput (a projection doing an upsert per event is a database write per event); and **the workers are only parallel if the projection is partitionable** — by stream id, which means the read model must be keyed by the same partition (a global unique index or a shared sequence destroys the parallelism).

That is where a rebuild arithmetic first goes wrong: 160 million events a year at 5,000 events/second is 8.9 hours *before* parallelism, and the answer to "it's only one year" is that in year four the rebuild is the four years (16.4).

### 9.3 Replay as the rebuild test and as the audit

Two uses of replay that are worth their cost:

- **The rebuild test (acceptance).** Drop the read model, replay the log from the beginning, and compare the result to the live one — row counts, checksums, a sample of accounts. If they differ, the projection has a bug or the log has an inconsistency, and you find out in a test rather than in an audit. This is the only test that proves the read model is disposability *in fact*.
- **Replay as an audit answer.** "Here is the state of account 834712 on 31 March 2026, and here is the state the morning after the rate change" — answered by replaying to a point, which is the temporal query of Fowler's 2005 write-up: "We can determine the application state at any point in time. Notionally we do this by starting with a blank state and rerunning the events up to a particular time or event."

### 9.4 Temporal queries and the two clocks

A temporal query has two clocks and must state which one it uses:

- **Valid time / value date** — when the fact was true in the world (a posting's value date, a back-valued correction).
- **Transaction time / recorded time** — when the system learned it (`recorded_at`, the store's clock).

"What was the balance on 30 June?" is valid time. "What did we know on 30 June about the balance on 30 June?" is both. The difference is exactly the difference between an event store and a history table, and it is the sentence that sells event sourcing to an audit function or a regulator: **bi-temporal questions cannot be answered by a state table, no matter how many audit columns it has.** If nobody is asking a bi-temporal question, this is the argument that does not apply to you.

### 9.5 Replay must be deterministic — the operational consequences

From 5.2, restated as an operational requirement: **a replay of the same events must produce the same state.** The corollaries the runbook depends on:

- **The replay environment must have the same code version as the one the events were written under.** Where a rule changed (a rate formula, a fee table, a rounding convention), the historical state was computed by the historical code. Greg Young's *CQRS Documents* notes that a system with retroactive rule changes needs the *rules* themselves versioned, and Fowler's 2005 write-up discusses the same "bi-temporal" mess and warns: "don't go down this path unless you really need it." If you do need it, the practical form is that the rule version is a field in the event or in the aggregate's metadata, and the loader dispatches on it.
- **No external calls on the replay path**, no clock, no random, no "look up the current FX rate".
- **A replay is not a repair.** If the replay produces a different answer, that is a defect report about the projection or the code, not a licence to fix production state by replaying it. The one legitimate exception is the deliberate rebuild of a read model (9.6).

### 9.6 Replay vs backup

These are often conflated in a design review, and they answer different questions:

| | **Replay** | **Backup / point-in-time restore** |
|---|---|---|
| Question answered | "Rebuild a read model", "what did we know then", "re-run the projection with new code" | "The event store itself is corrupt or lost — get it back" |
| Protects against | a projection bug, a new read model, a code change | disk loss, an operator's `DELETE`, a bad migration, a ransomware event |
| Requires | the log, intact and complete | a copy of the log, off the write path, restorable to a moment |
| Time | hours (section 16.4) | restore time + replay to the point of loss |
| Recovers | derived state | the record itself |

**Replay cannot recover the store.** An event store needs a backup, an off-site copy, and a restore drill — the arithmetic in 16 shows why: if the rebuild window is three days, the restore-from-backup path is the one that decides whether the bank reports on Monday.
## 10. Process Managers and Sagas

### 10.1 The pattern and its date

The saga pattern is from Garcia-Molina and Salem's paper "Sagas" (1987, ACM SIGMOD Conference; DOI 10.1145/38713.38742 — the bibliographic record for authors, title, year and venue was verified through a software index, and the ACM page refused automated access, per [event_driven_architecture_guide.md](event_driven_architecture_guide.md) §8.2; volume, issue and pages are not asserted here). The later, popular, microservice form is Chris Richardson's: on microservices.io (read 1 January 2027), "a saga is a reliably coordinated sequence of local transactions… ensures that the saga finishes: either all steps complete successfully or, if a local transaction fails because it violates a business rule, the changes made by the completed steps are undone by compensating transactions." Its own drawback list is the honest one: "Lack of automatic rollback" and "Lack of isolation (the 'I' in ACID)".

A **process manager** is the same thing at the aggregate level: a durable state machine that owns a multi-step flow, issues commands to aggregates, and remembers its position. Gregory Young's book has a chapter "Versioning Process Managers" — the versioning problem is real, because a process manager's state is itself data that must be readable after the flow's logic changed.

[event_driven_architecture_guide.md](event_driven_architecture_guide.md) §8 owns the topology question (choreography vs orchestration, and why 2PC is not an option). This section covers only what the process manager needs when the aggregates under it are event-sourced.

### 10.2 The state machine and its persistence

A process manager is three things:

1. **A state** — `AwaitingReservation`, `Reserved`, `Posted`, `Compensated`, `Failed`. Persisted *as events* in its own stream: `FundsReserved`, `PostingConfirmed`, `ReservationTimedOut`. Which means the process manager is itself an event-sourced aggregate (see 10.4), with a stream named after the flow instance (payment-9F3A).
2. **A timeout** — every waiting state has a deadline and an action at the deadline. Without one, a stalled reservation holds funds forever and appears in no dashboard.
3. **A compensation per step** — a *new fact* that reverses the effect, not a rollback: `FundsReleased`, `PostingReversed`. The compensation must be idempotent (it can be delivered twice) and semantically named (it will appear on a statement; see [event_driven_architecture_guide.md](event_driven_architecture_guide.md) §8.3).

Because the process manager's state lives in a stream, it inherits the good properties: it survives a restart, it is queryable historically ("what was this payment's flow doing at 09:16?"), and it is testable exactly like an aggregate.

### 10.3 The payment example: reserve → debit → confirm

| Step | Command (to) | Aggregate | Events | Failure path |
|---|---|---|---|---|
| 1 | `ReserveFunds(amount, ref)` → account 834712 | Account | `FundsReserved` | rejection: `ReservationRefused` → flow fails, no compensation needed |
| 2 | `PostEntry(amount, ref)` → the posting/journal aggregate | Posting | `EntryPosted` (double-entry legs) | failure/conflict → retry, then compensate step 1 |
| 3 | `ConfirmReservation(ref)` → account 834712 | Account | `ReservationConfirmed` (or `FundsDebited` when the posting settles) | the posting is now the truth; compensation becomes `PostingReversed` plus `FundsReleased` |
| — | timeout at step 2 (e.g. 30 s) | — | `ReservationTimedOut` | release the reservation; the customer sees "processing → released" |

Three points where this differs from the naive flow, and each is a bug the naive flow has:

- **"Debit" is two events, not one update.** The account sees a reservation and a confirmation; the ledger sees a posting. The product must be able to show a reserved-but-not-posted state (7.3).
- **The compensation after step 2 is `PostingReversed`, not `ReservationReleased`.** Reversing a ledger entry is a business transaction with a narrative that appears on the statement. It must be authorised like one.
- **The timeout lives in the process manager, not in a cron job that scans for stale rows.** A scan is a second coordinator with no state, and it will resurrect a flow that has since completed — the classic double release.

### 10.4 Why the process manager is not a fifth topology

It is an aggregate whose "domain" is a flow. It has a stream, invariants ("a payment is never confirmed after release"), and it emits events for others. That is also the answer to "can a process manager be event-sourced?" — it is; the alternative is a state table, which is a read model and must be rebuildable, which means the flow's history must still be somewhere. The simplest consistent choice in an event-sourced system is that its stream *is* its history.

### 10.5 Idempotence and duplicate flows

Two duplicate hazards, both common:

- **A duplicate start command** creates two flows for one payment. The fix is an idempotency key on the flow's identity (the payment reference), enforced by the process-manager stream's id: the stream name is the flow id, so a second start appends to an existing stream and the aggregate's own invariant ("already started") rejects it.
- **A duplicate reply event** advances the flow twice. The fix is dedupe on `(stream_id, version)` as in 4.4, or a state-machine guard that makes `Reserved → Posted` a legal transition only once.

The test for a process manager is a walk of the graph: every state × every event × every timeout, asserting the next state, the compensation issued, and the resulting events. That is 13.3's given/when/then applied to a machine rather than an aggregate.

## 11. Event Sourcing in a Bank: Where It Is Intrinsic, and Where It Is Not

### 11.1 The ledger: the fit is not modern

The strongest case for event sourcing in banking is not an IT argument; it predates software. Fowler's 2005 write-up says it in his own words (read 1 January 2027): "I've seen some particularly strong examples of Event Sourcing… in the context of accounting systems. The two have a very good synergy between them, both in their requirements (audit is very important for accounting systems) and in their implementation… Indeed one way of thinking about accounts is that the Accounting Entrys are a log of all of the events that change the value of an Account, so that an Account is itself an example of Event Sourcing."

Read that as a design brief: **the ledger is already event-sourced in the model, whatever the storage does.** The entries are append-only (a posting is not edited, it is reversed), the balance is derived (sum of entries since the last close, plus the opening balance), and the audit requirement is intrinsic — it is the reason the double-entry system exists. A bank that builds a ledger in an event store has not adopted a fashion; it has matched its storage to its accounting model. The [../banking/posting_engine_core_banking_guide.md](../banking/posting_engine_core_banking_guide.md) owns the posting lifecycle and the entry mechanics; this guide's claim is only that *this* is the domain for which the pattern was named.

### 11.2 The trade, and the statement

- **The trade** — an order, an execution, an allocation, a confirmation, an amendment, a cancellation. Each is a fact with a timestamp, an actor and a version; the position is a projection; "what was our position at the close on 31 December" is a temporal query nobody can answer from a position table. The repository's [../banking/capital_markets_architecture_guide.md](../banking/capital_markets_architecture_guide.md) is the context.
- **The statement** — a statement is literally a *replay*: take the entries since the last statement, in order, and render them. Storing the statement is storing a projection; not storing it is being able to produce any statement for any period, which is the requirement that arrives from a dispute six months later.

### 11.3 The regulatory record vs the audit log: say what is different

This is the distinction that gets lost in procurement language, so state it as a table:

| | **Event store as a record** | **Audit log as a record** |
|---|---|---|
| What it holds | The business facts that make up the state | Who did what to the system, and when |
| Who consumes it | The domain (replay), the read models, the regulators | Security, compliance, forensics |
| Completeness | Total by construction: state *is* the events | Only as complete as the code that writes it |
| Tamper evidence | Append-only plus an ordered position; a hash chain if required | Usually append-only by convention |
| Can rebuild the state | Yes | No |
| Retention driver | The life of the system plus the record-keeping rule | The audit and log retention rule |
| Cost of a gap | The state is wrong | The log is incomplete, and nobody knows what the missing entry was |

The trap: **an application audit log written by the same code path as the business write is not independent evidence**, because the code that forgot to write the event forgot to write the audit row in the same commit. Microsoft's own framing of why CRUD needs a separate log: "CRUD systems only store the latest state of the data. If you don't implement an auditing mechanism that records the details of each operation in a separate log, you lose data history" (event-sourcing page, read 1 Jan 2027). Event sourcing collapses the two by construction, which is its real regulatory selling point — and the reason a bank should still keep a *separate* security audit log for access.

### 11.4 KYC and case management

A KYC file is a case: documents arrive, checks run, a reviewer decides, an approval expires. "Why was this customer approved in March?" needs the state of the file *at* March, not the current state plus a change log that starts in June. Case management is therefore a natural event-sourced fit — the aggregate is the case, the events are the review steps, the read model is the worklist. It is also the place where the "temporal requirement is intrinsic" test is easiest to apply: if the supervisor's question is "what did the file look like when the reviewer approved it", you are asking a bi-temporal question and section 9.4 applies.

### 11.5 Risk data and lineage

BCBS 239 — "Principles for effective risk data aggregation and risk reporting", published by the Basel Committee on **9 January 2013** (bis.org/publ/bcbs239.htm, verified 1 January 2027; the standard's fourteen principles are set out in [../banking/risk_data_aggregation_guide.md](../banking/risk_data_aggregation_guide.md)) — asks for accuracy, completeness, timeliness and adaptability in risk data, and its audit trail expectation is that a reported number can be traced back to the source facts and the transformations. An event store helps with the *what*: the fact, its version, its actor and its recorded time are in the record, and the projection that aggregated it is code under version control. It does not, by itself, give you lineage across contexts — that remains a data-lineage problem, and the risk-data guide owns it. The one place event sourcing is decisive for BCBS 239 is the **re-run** requirement: a number computed under last quarter's rule can be recomputed, and compared, because the facts are still there and the rule is versioned.

### 11.6 Where NOT to event-source

Four families of data that should stay normalised, and why:

- **Customer master** — a mutable record with an authoritative owner elsewhere, a PII surface, and a requirement to be *correctable* rather than *historical*. Event sourcing makes the erasure harder (4.6) and the current-state query slower, for a temporal question nobody asks. Keep the history as a journal if audit needs it.
- **Product catalogue** — reference data with effective dates and a business owner. Effective-dated rows (valid-from/valid-to) give you temporal queries without an event store; the "events" are a publication process.
- **Configuration tables** — the last thing you want replayed. Configuration is read by the code at runtime; its history is a deployment concern, and a replay that depends on configuration is non-deterministic by construction (5.2).
- **Reference and static data** (calendar, currency codes, branch list) — a versioned table with effective dates is simpler, and the temporal question is "which version applied on date X", which effective dating answers.

The general rule: **event-source what the business transacts in; keep tables for what the business maintains.** A ledger is transacted in. A customer record is maintained.

### 11.7 The banking guides this leans on

Rather than re-teach the banking domain, the pointers: [../banking/posting_engine_core_banking_guide.md](../banking/posting_engine_core_banking_guide.md) (the posting lifecycle, entries, GL integration), [../banking/posting_rules_mechanics_guide.md](../banking/posting_rules_mechanics_guide.md) (rules, versions, rule-driven posting), [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md) (the core as a system of record), [../banking/core_banking_processes_guide.md](../banking/core_banking_processes_guide.md) (day-end, EOD processing), [../banking/payment_rails_guide.md](../banking/payment_rails_guide.md) (the rails and their cut-offs), [../banking/regulatory_reporting_chain_guide.md](../banking/regulatory_reporting_chain_guide.md) (the reporting chain from entry to report), [../banking/risk_data_aggregation_guide.md](../banking/risk_data_aggregation_guide.md) (BCBS 239 in full).

## 12. CQRS Without Event Sourcing

The cheaper variant, done properly, is most of the value at a fraction of the bill. It deserves its own section because the literature tends to skip straight to the full stack.

### 12.1 Two models over one database

| Mechanism | What it does | When it is enough | Its bill |
|---|---|---|---|
| **A read schema in the same database** | Separate tables (or a separate schema) shaped for the query, written by the same transaction as the write model | The read shape is genuinely different (a screen needs a denormalised view) and the volume is moderate | Two schemas to keep in step; a migration that must touch both; no independent scaling |
| **A database materialised view** | The engine maintains the view; you refresh it | The query is a join or aggregation and the engine supports it | Refresh cost on the write path; a refresh strategy that is a platform feature, not your code; Microsoft's caveat that this is narrower than the architectural pattern (its materialized-view page distinguishes the "database-native materialized-view object" from the broader pattern) |
| **A read replica** | A second database, replicated | Read scale, not read shape — the query is the same, there are simply too many of them | Replication lag (still eventual consistency, in your own product); replica promotions during failover |
| **A reporting database** | A separate store, populated periodically or on change | Demanding queries that must not touch the write path | Population lag; a second schema; Fowler's point that "with a reporting database you still use your main system for most queries, but offload the more demanding ones to the reporting database" |

The one that combines best with future event sourcing is **the separate read schema in the same database**: it is already a projection in shape, its writes are already in the write transaction, and converting "write to the view in the transaction" into "consume an event and write to the view" is a refactor of one function rather than a migration of the product.

### 12.2 What the split buys, and what it does not

- **Buys**: a write model that can enforce its invariants without being deformed by query needs; a read model that can be reshaped for a screen; clear ownership.
- **Does not buy**: history, temporal queries, replay, the ability to add a fifth read model by writing a projector instead of a schema migration, or independent read scale (unless you add a replica).
- **Does not require**: eventual consistency. If both models share the transaction, the customer sees the write immediately. That single fact is why the cheap variant is the right default for most systems.
- **Fowler's caution, at full strength**: "you should be very cautious about using CQRS. Many information systems fit well with the notion of an information base that is updated in the same way that it's read, adding CQRS to such a system can add significant complexity… beware that it is difficult to use well and you can easily chop off important bits if you mishandle it" (2011 bliki, read 1 Jan 2027). And his escape hatch for the case where the pain is queries only: "If your domain isn't suited to CQRS, but you have demanding queries that add complexity or performance problems, remember that you can still use a ReportingDatabase. CQRS uses a separate model for all queries."

### 12.3 The migration path from a simple system

If the system is CRUD today and the read shapes are starting to hurt, the sequence that most often works:

1. **Name the queries.** Catalogue the reads and their shapes. If the top ten are served by the current schema, stop here — the decision is no.
2. **Split the schema** into a write model and one read model, in the same database, in the same transaction. One migration. The invariant code stays untouched.
3. **Move the expensive reads** to a read replica or a reporting database if volume (not shape) is the problem.
4. **Only if a temporal requirement appears**, add an append-only journal (section 15.3) or — if the requirement is genuine and permanent — introduce event sourcing *per bounded context*, starting with the one that has the requirement.
5. **Only then** make the projection asynchronous, give it a checkpoint, an SLO and a rebuild (7.4, 6.4).

### 12.4 Don't split what you can't operate

The operational test, in three questions, all of which must be answered yes before the read store becomes a separate system:

- **Who is on call for the read store at 3 a.m.?** If the answer is "the write team, eventually", it is the same system and the split is cosmetic.
- **Can you rebuild it, unattended, inside a change window?** (9.2, 16.4.)
- **Can you tell a customer's balance is stale before the customer tells you?** (7.4.)

An honest no to any of these is an argument for the cheap variant, not for a braver plan.
## 13. Testing and Operations

### 13.1 The test strategy: four levels, one acceptance test

| Level | What it tests | Shape | Why it is cheap here |
|---|---|---|---|
| **Aggregate (given/when/then)** | An invariant, entirely in memory, no store | `given [events] when [command] then [events emitted or rejection]` | An aggregate is a pure function of history and a command; the test needs no database, no clock, no mock |
| **Stream / store** | The append contract: expected-version conflict, idempotency key, load and replay round-trip | Two writers on one stream; append with a stale version; append the same command twice | The store's job is small enough to test in full |
| **Projection** | A function from events to rows: apply events, assert rows; apply the same event twice, assert the same rows; reset the checkpoint, assert the same result | Reuse one event fixture across projections | The projection has no decisions, only transformations — a table test |
| **Rebuild (acceptance)** | The read model can be discarded and rebuilt from the log, and matches | Drop, replay all, compare counts/checksums/sample | This is the test that proves the whole design; it belongs in CI, or at least in a nightly, with a time budget |

Two of these earn their keep in a way the others do not:

- **The given/when/then aggregate test is the invariant's documentation.** A test named `debit_fails_when_it_would_breach_the_overdraft_limit` is worth more than a design document, and it does not rot, because the fixture is events and events do not change (section 8).
- **The rebuild test is the acceptance test of the architecture.** Without it, "the read model is disposable" is a hope. With it, you discover the non-determinism (5.2) and the missing index before the audit does. Put a **time budget** on it — if it takes longer than the window you can afford, it fails.

### 13.2 The contract test for schemas

Per event type, one test: construct the event in its **oldest shipped version** (the JSON fixture from the first release), run the loader and upcasters, and assert that the current code produces the expected aggregate state. This is the only defence against the additive rule being broken by someone who is convinced their change is additive. It is fast, it is mechanical, and it fails the build at the moment the break is introduced — which is the only moment the fix is cheap.

### 13.3 The operations runbook

| Situation | Detection | First action | The trap |
|---|---|---|---|
| **Projection lag above SLO** | `lag = head_position - checkpoint`; 7.4 | Check checkpoint advancement rate, not just the gap | Alerting on the gap alone: a healthy catch-up and a dead projector look similar for five minutes |
| **Stuck projector** | Checkpoint age > threshold with no advance; error rate on the projection | Read the last failed event; deploy the fix; restart from checkpoint | Restarting from *zero* as the reflex — after a message-loop restart, do it from the checkpoint |
| **Poison event** (one event that cannot be applied, always an exception) | The projection wedges on a single position, retrying | Move it to a dead-letter/skip list that records `(projection, position, reason)`; fix the code; replay the skipped span | Silently skipping: the read model now differs from the log and the rebuild test will fail — so **skip, record, and replay the span after the fix** |
| **Rebuild underway** | Operator action | Announce the staleness window; the read model serves stale or is version-swapped (build new, validate, switch) | Rebuilding in place, so queries read a half-built model; Microsoft's materialized-view guidance names the remedy: "atomic publication or versioned replacement, where your workload continues to serve and use the last complete view while you build and validate the new view" |
| **Event store restore** | Corruption, bad migration, deletion, ransomware | Restore the backup, replay to the point of loss | Assuming replay is the backup (9.6) — it recovers derived state only |
| **Growth forecast breached** | Bytes/month trend against the forecast (16.3) | Partition, archive older streams, or re-decide the retention | Discovering it at 95% disk on a Friday |
| **Hot aggregate** | Command retry rate per aggregate; tail latency | Split the aggregate, batch the postings, or move to reservation | Raising the retry count and calling it capacity |

The **restore drill** is the item teams defer and the only one that proves the store is protected: restore from backup into an isolated environment, replay to a chosen timestamp, and prove the balances match an independent extract. Do it quarterly, and write down the wall-clock time — that number is the bank's real recovery time objective, and it is usually the first honest measurement of it.

### 13.4 The metrics that matter

Nine, and no more. If the dashboard has thirty, none of them is being read.

| Metric | Definition | Why it is on the list |
|---|---|---|
| **Command rate and rejection rate by reason** | Commands/second; rejects by business rule | A spike in one rejection reason is a product or rule problem |
| **Append conflict / retry rate** | Conflicts ÷ appends, per aggregate type | The hot aggregate detector (3.4) |
| **Append latency p50/p99** | Time to durable append | The write path's SLO |
| **Projection lag, per read model** | Position gap and checkpoint age | The read side's SLO (7.4) |
| **Rebuild duration (last run)** | Wall-clock, and events/second | The capability's actual cost; it trends with growth |
| **Event store growth** | Bytes/day, events/day, streams | 16.3 |
| **Snapshot hit rate and load time** | Events replayed per load; p99 load time | Whether the snapshot policy is doing anything |
| **Dead-letter / skipped events** | Count, and age of the oldest | The read model's divergence from the log |
| **Restore drill time (last run)** | Wall-clock to a verified restore | The RTO you can evidence |

## 14. When Not To: The Anti-Patterns and the Honest Alternative

| Anti-pattern | What it looks like | Why it hurts | The honest alternative |
|---|---|---|---|
| **Event sourcing with no audit need** | The team can say "event sourcing is best practice" and cannot say which question the log answers | Pays forever-schemas and replay for a property nobody asked for | Normalised model; add an append-only journal if the audit question appears (15.3) |
| **CQRS on a CRUD app** | Two models, two stores, a projection, for a screen that lists customers | Fowler's "significant drag on productivity… unwarranted amount of risk" — with no invariant worth protecting and no read shape that differs | One model. If reads are slow, index or replicate |
| **"Everything is an event"** | Every table change becomes an event; the log is the database's changelog | The events are row-deltas, not facts; replay produces a state nobody can explain; the catalogue has 400 types | Events only for what the business transacts in (11.6). Row changes belong in CDC if you need them at all |
| **Reporting on the log** | Analysts query the event store directly; dashboards scan a billion events | The store is not shaped for queries (Richardson's drawback, verbatim); every report becomes a replay; the report's cost grows with history | A projection shaped for the report, or an export to the warehouse. The log is the source, not the query surface |
| **The distributed monolith** | Every service has an event-sourced store, and every command calls three other services synchronously | All the coupling of a monolith, all the failure modes of a distributed system | See [monolith_to_microservices_guide.md](monolith_to_microservices_guide.md): boundaries first, then storage |
| **Aggregate-per-table** | One aggregate per database table, one stream per row | Invariants that span rows have no owner; the aggregate boundary was copied from the schema | Draw the aggregate where the invariant is (3.1). This is always a DDD problem before it is a storage problem |
| **The two-week proof** | A pilot on one screen in a fortnight; a two-year migration of the ledger | The proof never sees the rebuild, the schema evolution, the replay cost or the year-five volume | Time-box the proof *and* the arithmetic (section 16) before committing to the migration |
| **The dual-write with a log beside it** | The old tables stay authoritative, the events are written "as well" | Two truths, in a race; the log is only as correct as the code that remembered to write it | Either the log is the truth or the table is. Decide. If the table is, use an outbox (message_queue_data_loss_guide.md §10) |
| **Replay as an operations tool** | "We'll replay the events to fix the balance" | Replay reproduces the bug deterministically; the fix is a compensating event, approved as a business transaction | Emit a correction event. Replay is for read models and analysis (9.5) |
| **Snapshots before measurement** | Snapshots on every stream from day one; a snapshot table bigger than the log | Storage and write cost for a load time nobody measured | No snapshots until a load-time number says so (9.1) |

## 15. The Case Against, and the Case For It

Both cases are printed at full strength. This guide does not declare a correct option, and the reason is that the deciding numbers are local — the rebuild window, the talent on the team, the regulator's question — and they are computed in section 16, not asserted here.

### 15.1 The case against

**The complexity budget is not one bill, it is six.** Two models, a store with its own operational discipline, a projection per read model, a rebuild capability, a schema-evolution discipline, and a process manager wherever a flow spans aggregates. Each is small; the product is not. Microsoft's own event-sourcing page opens with the warning, verified 1 January 2027: "Event sourcing is a complex pattern that introduces significant trade-offs. It changes how you store data, handle concurrency, evolve schemas, and query state. **It's costly to migrate to or from an event sourcing solution, and after you adopt the pattern, it constrains future design decisions in the parts of the system that use it.** Adopt event sourcing when its benefits, like auditability and historical reconstruction, justify the pattern's complexity. For most systems and most parts of a system, traditional data management is sufficient."

**The talent market is thin, and this repository shows it.** `EventStoreDB` in one file, `Marten` in one file, `upcasting` in two, `process manager` in two — against 149 files on idempotency. The people who can run this stack are the people who have run it; hiring for "event sourcing experience" is hiring for a niche, and the interview cannot distinguish a candidate who has rebuilt a projection from one who has read the same three blog posts. The cost lands on the *second* team, the one that inherits: they can read the code, but they have never operated the rebuild.

**The operational surface is bigger than the diagram suggests.** A new datastore to patch, back up, restore and fail over; a projector fleet to monitor; a checkpoint to alert on; a dead-letter process; a snapshot table; a lag SLO per read model; and a rebuild that is a change-management event. On top of that, Kurrent's own documentation lists operational limits a team must design around: projections require JSON bodies, run on the leader node, and cause "write amplification" — "adding one event to the database will, in fact, produce three additional events" with the common system projections enabled (docs.kurrent.io, read 1 Jan 2027). None of these is a defect. All of them are hours out of a team's week, every week.

**The rebuild window can exceed the outage window — and that is the number that decides.** A read model rebuild on a mature store is measured in hours: the arithmetic in 16.4 has a 10-year ledger at 88.9 hours single-threaded, 4.4 hours with 20 parallel workers. If the change window is two hours and the rebuild is five, then *every* projection change becomes a multi-window, multi-team, announced event, and the promise that "the read model is disposable" quietly stops being true in practice. A design whose rebuild cannot fit its window is not a CQRS design; it is a normalised database with extra steps and a slow restore.

**The audit claim is achievable far more cheaply.** This is the strongest argument against the package, so it gets the whole paragraph. Take one append-only `journal` table written in the same transaction as every state change: `(id, table_name, row_id, operation, before_image jsonb, after_image jsonb, actor, at, transaction_id)`. That gives you: who changed what, when, from what to what; a complete and tamper-evident trail; the ability to reconstruct any row's history; and an auditor's query surface that a normalised model already knows how to read. It costs one table, one insert per write, no projection, no replay, no eventual consistency, no forever-schema (the journal schema is one schema, and it can be rotated by year), no second store, and no new talent. What it does *not* give you is the two things event sourcing actually sells: **"what did we know when"** (the journal records changes, not decisions; it has no record of a rejected command or of the rule that was applied), and **re-derivation** (you cannot feed the journal into a new read model, because it holds row images, not facts). If the requirement is audit — "prove what happened" — the journal wins on cost by a wide margin, and any argument for event sourcing must therefore rest on the temporal requirement or the multi-read-model requirement, not on audit. Fowler says as much in the 2005 write-up: "While Event Sourcing is a good way of doing this, you could also do this with more regular logging mechanisms, and that way not have to deal with the odd interface."

**"You cannot query the truth" is a real, daily cost.** The event store is not a query surface; Richardson's drawback says it directly ("difficult to query since it requires typical queries to reconstruct the state"). Every question the business asks must be anticipated by a read model or answered by a replay. Greg Young's own documents devote a section to the store "as a queue" because the natural consumer is a projection, not a person. In practice this means an analyst with a SQL habit is now a person who files a ticket for a projection.

**Eventual consistency in a ledger is a money-shaped risk.** The customer who sees a stale balance can act on it (7.2). The reconciliation job that reads a projection can post a difference. The regulator's extract, taken at 23:59 on 30 June from a projection that is nine minutes behind, is wrong by nine minutes of a day's postings — and the error is *silent*. Every one of these has a mitigation (7.2, 7.4, read-your-writes, "as of" labelling), and every mitigation is a place where the design can be got wrong by a team that has not thought about it.

**It is hard to leave.** Microsoft's sentence again: "costly to migrate to or from". An event-sourced ledger is not a schema you refactor; the log *is* the business record, and the read models are downstream of its shape. The exit is a migration project with a multi-year horizon — which is the same argument the bank is making about its current core.

### 15.2 The case for it

**When the temporal requirement is intrinsic, nothing else delivers.** A ledger that can be re-derived, a trade book whose position at any instant is a fact, a KYC case whose state at approval is discoverable, a regulatory number re-computable under the rules of the day. These are not audit questions (the journal answers audit); they are *state-at-a-time* questions, and they are the only justification that survives section 15.1. When they exist, they exist permanently, and the alternative is an ever-growing pile of as-of tables.

**The domain fits, which is the cheapest kind of fit.** Fowler's accounting observation (11.1): accounts *are* event sourcing. A ledger team that adopts it is not translating its model into a foreign idiom; it is storing what the double-entry system already means. Where the fit is natural, the complexity budget is partly paid by the model itself — the aggregates are the accounting entities, the events are the entries, the invariants are the accounting rules, and the team already thinks that way.

**Policy-driven read models.** The same log feeds a balance screen, a statement, a risk aggregation, a search index and a 1099-style extract — and when a new requirement arrives, it is a new projector, not a schema migration and not a change to the write model (6.6). In a regulated bank, the ability to add a new regulatory view *without touching the ledger* is a governance property as much as a technical one: the change does not require the ledger team to re-open its core.

**"What did we know when" — the bi-temporal claim.** Section 9.4. Rejected commands, applied rules, and the recorded time of every fact are all in the record. This is the question supervisors actually ask, and it is the one a journal cannot answer, because the journal has no record of what the system *believed* and *decided*.

**The log is the outbox, and the dual write disappears.** In an event-sourced design the fact and its publication are the same durable write; there is no transaction that commits and then fails to publish. That property is worth real money in a bank, where the "posted but not published" gap is a reconciliation item. Microservices.io's event-sourcing page lists it first among the benefits: "It solves one of the key problems in implementing an event-driven architecture and makes it possible to reliably publish events whenever state changes." And the audit-log property, in the same list: "It provides a 100% reliable audit log of the changes made to a business entity."

**It is the only design in which "recompute under the new rule" is a normal operation.** A rate change, a fee correction, a regulatory reclassification: the facts are there, the rule is code under version control, the recomputation is a rebuild. For a bank that has lived through a back-valued correction, that is not a nice-to-have.

**It constrains the future, and sometimes that is the point.** Microsoft's warning says the pattern "constrains future design decisions". Read from the governance side: it forecloses the shortcut of editing history. A ledger where nobody can quietly `UPDATE` a balance is a control, and controls are what a bank is buying.
## 16. A Cymbal Bank Worked Example

**Cymbal Bank**, Singapore-incorporated, is the fictional bank this series uses. This is the current-account ledger of its retail bank: an event-sourced ledger with CQRS read models, a snapshot policy, a projection fleet and a lag SLO. **Every number in this section is either an *assumption* (illustrative, chosen to make the arithmetic checkable) or *derived* from those assumptions by the division shown. None is a benchmark, a vendor figure or a measurement.** Change any assumption and the conclusion moves; that is the point of printing the arithmetic rather than the answer.

### 16.1 The assumptions

| Assumption | Value | Label |
|---|---|---|
| Current accounts | 4,000,000 | illustrative |
| Events per account per year (postings, reservations, releases, corrections, mandate changes) | 40 | illustrative |
| Serialised event size (JSON payload ~900 B + metadata ~200 B + store keys/headers ~300 B) | 1,400 bytes | illustrative |
| Replication factor of the event store | 3 | illustrative |
| Rehydration speed (in-memory replay of events into an aggregate) | 20,000 events/s per core | illustrative — **not** a benchmark |
| Projection throughput (events applied, including the read-model write) | 5,000 events/s per worker | illustrative — **not** a benchmark |
| Snapshot policy | one snapshot every 200 events | illustrative |
| Snapshot size (aggregate state serialised) | 2 KB | illustrative |
| Change window for a read-model rebuild | 2 hours | illustrative |
| Balance-screen lag SLO | p99 ≤ 2 s, alert at 30 s of no checkpoint advance | illustrative |
| Share of events that are customer transfers | 20% | illustrative |

### 16.2 Aggregate sizing: what is in one stream

**Derived.** 40 events per account per year × 10 years = **400 events per stream at year ten**; 4,000,000 streams.

That is a healthy size for this pattern, and the reason is the choice of aggregate, not luck. Loading a 400-event account at the assumed 20,000 events/s rehydration rate is **400 ÷ 20,000 = 20 ms** — the whole history, no snapshot. Note what the sizing *rules out*: if the aggregate had been the *bank's* ledger account rather than the customer's, one stream would hold the day's 100,000+ postings, and the load would be seconds per command while every command contended on one version (3.4). The aggregate boundary is doing the capacity work here, and no amount of infrastructure covers for it.

Postings are unevenly distributed across accounts (most accounts have few, some have thousands). The *mean* is 40; the *p99* is what sizes the snapshot policy, which is why the policy in 16.4 is a threshold rather than a schedule.

### 16.3 Event-store growth: the arithmetic

**Derived.** `4,000,000 accounts × 40 events = 160,000,000 events per year.`
`160,000,000 × 1,400 bytes = 224,000,000,000 bytes ≈ 224 GB per year` (raw, uncompressed).

| Horizon | Raw | Replicated ×3 | What it means operationally |
|---|---|---|---|
| 1 year | 224 GB | 672 GB | one database backup, one quarterly restore drill |
| 5 years | 1.12 TB | 3.36 TB | a partition strategy and an archive decision are needed |
| 10 years | 2.24 TB | 6.72 TB | the store is the largest database in the retail estate, and its growth is linear and permanent |

Two observations the table makes visible. **First, this is affordable.** 6.72 TB replicated over ten years is a commodity storage bill — event sourcing's cost is not disk. **Second, this is a linear line with no plateau.** The archive decision (4.6) is not a "later" decision; at this size it is a *partitioning* decision taken in year one, because a 2.24 TB single table with a per-stream unique index is a maintenance operation with a window in it.

### 16.4 The snapshot policy: whether it is worth doing

**Derived.** Snapshot every 200 events → a stream of 400 events carries **2 snapshots over ten years** → 4,000,000 × 2 = **8,000,000 snapshot rows**, at 2 KB each = **16 GB** (vs 2.24 TB of events: 0.7%).

| | No snapshots | Snapshot every 200 |
|---|---|---|
| Events replayed on a load, worst case | 400 | 200 |
| Events replayed on a load, average | ~200 | ~100 |
| Load time at 20,000 events/s | ≤ 20 ms | ≤ 10 ms |
| Extra storage | 0 | 16 GB |
| Extra write | none | 1 snapshot per 200 appends |

The honest conclusion of that table: **at this scale the snapshot policy buys 10 milliseconds per load and costs 16 GB and a write path.** Greg Young's advice to develop without snapshots and add them when a measurement says so is exactly this arithmetic. Take no snapshots at year one; the policy exists for the account that has 200,000 events, and the threshold rule (9.1) means it will take one automatically when that account appears.

### 16.5 The rebuild window: the number that decides

**Derived.** Total events at year ten: `160,000,000 × 10 = 1,600,000,000`.

| Scope to rebuild | Events | ÷ 5,000 events/s per worker | Wall clock |
|---|---|---|---|
| One month | 13.3 M | 2,667 s | **0.74 h (44 min)** |
| One year | 160 M | 32,000 s | **8.9 h** |
| Ten years (the whole ledger) | 1.6 B | 320,000 s | **88.9 h (3.7 days)** |

Now parallelise, because the projection can be partitioned by account id:

| Workers | Ten-year rebuild | One-year rebuild |
|---|---|---|
| 1 | 88.9 h | 8.9 h |
| 16 | 5.6 h | 0.56 h |
| 20 | 4.4 h | 0.44 h |
| 32 | 2.8 h | 0.28 h |
| **45** | **2.0 h** | **0.20 h** |
| 64 | 1.4 h | 0.14 h |

**The decision that these numbers change.** The 2-hour change window is the constraint. Read the table:

- A **ten-year** rebuild never fits: 45 parallel workers to hit 2 hours, and 45 workers that must all be correct and all be able to write to the same read model without a shared unique index. That is not a rebuild; that is a project.
- A **one-year** rebuild fits comfortably (8.9 h single-threaded; about 34 minutes with 16 workers), because the live rate of 5 events/s (computed below) is 1,000× below the projection throughput. Which means the *rebuild* is only fast if the projection is designed to start from an **archive boundary** rather than from the beginning of time, and that is a design requirement of the read model, not a property of the store.
- The **consequence for the design**: the balance read model the customer screen reads must be rebuilt **synchronously, inside the ledger's own database**, because a 2-hour window and a 10-year history do not coexist. The asynchronous projections — search index, reporting, risk aggregation — are the ones where an hours-long rebuild is acceptable, and they are also the ones nobody decides money on.

**That is the answer section 15 said would be local: the rebuild window, not the audit requirement, chose the topology.** The event sourcing decision survives (the ledger's temporal requirement is intrinsic); what the arithmetic killed was *asynchronous projections for the balance* — the part of "CQRS" that CQRS does not actually require (6.5, 12.1).

### 16.6 The lag SLO and the incident it prevents

**Derived.** Average event rate: `160,000,000 ÷ (365 × 86,400 s) = 5.07 events/s`. Transfers (20%): **1.01/s**. Peak, at a deliberately generous 10× the average: **50.7 events/s** — still 100× below the 5,000/s projection throughput, which is why lag is not a capacity problem under normal operation.

So the lag's risk is not volume; it is **a projector that stops**. The exposure arithmetic, at the 1.01 transfers/s average:

| Time since the checkpoint stopped | Transfers posted to the ledger but not yet visible on the balance screen |
|---|---|
| 30 seconds (the alert) | ~30 |
| 10 minutes (the promise of an alert that was missed) | ~606 |
| 20 minutes (the regression, undetected) | ~1,212 |

**The incident this prevents, in the customer's words:** a customer transfers SGD 500; the ledger posts it; the balance screen — reading the projection, which has stopped — shows the old balance; the customer submits again, and the ledger correctly posts a second transfer. The bank now has a duplicate payment complaint, an ops case, and a reversal. With the SLO in place, **the 30-second checkpoint-age alert bounds the window at ~30 transfers instead of ~1,200**, and the read-your-writes wait (7.2) means the customer's own screen does not lie even in that window. Without the alert, the first evidence is the complaint — and by then the exposure is defined by how long until someone noticed, which in a quiet hour is not thirty seconds.

### 16.7 The decision the numbers produce

Stated as the design review would record it:

1. **Event sourcing: adopted**, for the current-account ledger and nothing else. The requirement is intrinsic (a ledger whose state at any instant must be reconstructible, and whose amendments are entries, not updates). Cost accepted: 224 GB/year growing to 2.24 TB in ten years (16.3), a forever-schema discipline (section 8), and a backup/restore discipline that is not replaced by replay (9.6).
2. **Snapshots: not at launch** (16.4 — 10 ms saved, 16 GB spent). A threshold rule at 200 events is enabled so the policy activates for hot streams only.
3. **CQRS: split**, but not everywhere. The balance read model is a **synchronous projection in the ledger's inbox database** because the 2-hour window and the 10-year history (16.5) cannot both be satisfied asynchronously. Search, reporting, risk aggregation: asynchronous, each with its own lag SLO (7.4) and each tolerant of an hours-long rebuild.
4. **Process manager: adopted for transfers** (reserve → post → confirm), because a transfer is two aggregates (3.3) and the alternative — a single hot aggregate with both accounts — has no capacity story at 50 events/s peak.
5. **Lag SLO: p99 2 s, alert on checkpoint age at 30 s**, with the exposure table in 16.6 as the argument to the product committee for why 2 s and not 2 minutes.
6. **The number that would reverse the whole decision**: if the read-model rebuild of one year fell inside the 2-hour window *without* parallelism, the asynchronous balance would be affordable and the split could be uniform. It does not — 8.9 h — and that single figure is what the architecture decision record should cite, alongside its assumptions so that a later reader can recompute it when the assumptions change.
## 17. The Claims Audit, What Could Not Be Verified, the Glossary, the Cross-References and the Close

### 17.1 Claims audit

Every claim below was read at source on 1 January 2027 unless another date is stated. Status: **verified** (read at a primary source this pass), **flagged** (partly verified, or verified only through a secondary index), **vendor claim** (the vendor's own assertion, labelled as such), **judgement** (this author's design opinion or the guide's own arithmetic, not a sourced fact).

| # | Claim | Status | Source, date read |
|---|---|---|---|
| 1 | CQRS: Fowler's bliki dated 14 July 2011; "a pattern that I first heard described by Greg Young"; "for most systems CQRS adds risky complexity" | verified | martinfowler.com/bliki/CQRS.html, read 1 Jan 2027 |
| 2 | Fowler's caution: "you should be very cautious about using CQRS… made a significant drag on productivity, adding an unwarranted amount of risk to the project, even in the hands of a capable team" | verified | same page, quoted verbatim |
| 3 | The two models "may share the same database, in which case the database acts as the communication between the two models", or use separate databases "effectively making the query-side's database into a real-time ReportingDatabase" | verified | same page, quoted |
| 4 | The escape hatch: with demanding queries you "can still use a ReportingDatabase… you still use your main system for most queries, but offload the more demanding ones to the reporting database" | verified | same page, quoted |
| 5 | "Strictly CQRS isn't really about events, since you can use CQRS without any events present in your design" | verified | martinfowler.com/articles/201701-event-driven.html, page dated 07 February 2017, read 1 Jan 2027 |
| 6 | The conflation anecdote: the project manager's "event sourcing had been a disaster — any change took twice the work to update both the read and write models" | verified | same page, quoted |
| 7 | Event sourcing: "Event Sourcing ensures that all changes to application state are stored as a sequence of events"; the three facilities — Complete Rebuild, Temporal Query, Event Replay; "stored… for the same lifetime as the application state itself" | verified | martinfowler.com/eaaDev/EventSourcing.html, page dated 12 December 2005 (draft material), read 1 Jan 2027 |
| 8 | "One way of thinking about accounts is that the Accounting Entrys are a log of all of the events that change the value of an Account, so that an Account is itself an example of Event Sourcing" | verified | same page, section "Events and Accounts", quoted |
| 9 | The audit-log passage: "you could also do this with more regular logging mechanisms, and that way not have to deal with the odd interface" | verified | same page ("When to Use It"), quoted |
| 10 | Replay problems: "Replaying events becomes problematic when results depend on interactions with outside systems" | verified | the 2017 note, read 1 Jan 2027 |
| 11 | Azure: event sourcing "is a complex pattern that introduces significant trade-offs… costly to migrate to or from… after you adopt the pattern, it constrains future design decisions"; "For most systems and most parts of a system, traditional data management is sufficient" | verified | learn.microsoft.com/…/patterns/event-sourcing, page says "Last updated on 03/28/2026", read 1 Jan 2027 |
| 12 | Azure: the event store "serves as the system of record"; events are "recorded in an append-only store"; current state is derived "by replaying all the events in its stream. This process is known as rehydration" | verified | same page |
| 13 | Azure: the entity owning an eventstream "is typically an aggregate, a consistency boundary that receives commands, enforces business rules, and emits events"; related patterns listed as Materialized View, Compensating Transaction, Domain analysis for microservices | verified | same page, quoted |
| 14 | Azure: "CRUD systems only store the latest state of the data. If you don't implement an auditing mechanism… you lose data history" | verified | same page, quoted |
| 15 | Azure materialized view: "A key point is that a materialized view and the data it contains are completely disposable because they can be entirely rebuilt from the source data stores"; the "atomic publication or versioned replacement" advice for a rebuild; the distinction between the pattern and a "database-native materialized-view object" | verified | learn.microsoft.com/…/patterns/materialized-view, page says "Last updated on 09/25/2026", read 1 Jan 2027 |
| 16 | Azure compensating transaction: a step "might run multiple times when retried, so design each step as an idempotent command" | verified | learn.microsoft.com/…/patterns/compensating-transaction, page says "Last updated on 04/20/2026", read 1 Jan 2027 |
| 17 | microservices.io saga: "2PC is not an option"; "a reliably coordinated sequence of local transactions"; choreography vs orchestration; drawbacks "lack of automatic rollback" and "lack of isolation" | verified | microservices.io/patterns/data/saga.html, read 1 Jan 2027 (the page's own text, read this pass — the volume/issue/pages of the 1987 paper are **not** verified, see 17.2) |
| 18 | microservices.io event sourcing: "persists the state of a business entity… as a sequence of state-changing events"; snapshots to optimise loading; drawbacks include "the event store is difficult to query" and "the application must use CQRS… applications must handle eventually consistent data"; benefit "100% reliable audit log" | verified | microservices.io/patterns/data/event-sourcing.html, read 1 Jan 2027 |
| 19 | microservices.io CQRS: is "necessary in an event sourced architecture"; drawbacks "increased complexity", "potential code duplication", "replication lag/eventually consistent views" | verified | microservices.io/patterns/data/cqrs.html, read 1 Jan 2027 |
| 20 | Greg Young, *CQRS Documents*: "There is no Delete"; rolling snapshots and their rationale; "it is generally recommended to handle development without snapshotting"; "there can only ever be a single query on the system"; event storage as a queue; the CQRS-plus-event-sourcing cost analysis | verified | cqrs.wordpress.com/…/cqrs_documents.pdf (cqrsinfo.com), read 1 Jan 2027 — the document carries **no publication date** in the text (see 17.2) |
| 21 | Greg Young, *Versioning in an Event Sourced System*: chapters "Why can't I update an event?", "Weak Schema", "Changing Semantic Meaning", "Snapshots", "Two Aggregates, One Stream", "One Aggregate, Two Streams", "Versioning Process Managers" | verified as the Leanpub page's own table of contents (minimum price $7.99 shown); the book's contents were not read | leanpub.com/esversioning, read 1 Jan 2027 |
| 22 | KurrentDB: "Global event ordering — Immutable, globally ordered log providing chronological sequencing across all events"; "Optimistic concurrency" via stream version; projection engine | vendor claim | kurrent.io/event-store, read 1 Jan 2027 |
| 23 | Kurrent projections: "require the event body to be in JSON"; projections emit events, so "adding one event to the database will, in fact, produce three additional events" with the usual system projections; "Projections only run on a leader node"; a projection restarts "from a checkpoint"; resetting a projection resets the checkpoint and soft-deletes output streams | verified as the vendor's documentation (vendor documentation, not independent) | docs.kurrent.io/server/v26.0/features/projections, read 1 Jan 2027 |
| 24 | Marten: "Use proven PostgreSQL database engine, its fantastic JSON support and ACID compliance as the underlying data store"; document DB and event store with projections | vendor claim | martendb.io, read 1 Jan 2027 |
| 25 | Axon: a framework of "commands, events and queries"; Axon Server "stores every event"; a testing module | vendor claim | docs.axoniq.io/reference-guide, read 1 Jan 2027 |
| 26 | Kafka as a store: "it's not insane, people do this all the time, and Kafka was actually designed for this type of usage"; retention "forever" or log compaction; "Treating Kafka as a primary store does mean raising the bar for how you run it"; clusters "with over a petabyte of stored data" | vendor claim (Confluent blog, by Kafka's initial developer — advocacy containing a real technical argument) | confluent.io/blog/okay-store-data-apache-kafka, read 1 Jan 2027 |
| 27 | BCBS 239, "Principles for effective risk data aggregation and risk reporting", date published **09 January 2013** | verified | bis.org/publ/bcbs239.htm, read 1 Jan 2027 |
| 28 | Repository counts: 743 markdown files; CQRS in 23 files; `event[ -]sourcing` in 26; per-file counts as printed in 1.1; `event store` 12 files, `EventStoreDB` 1, `Marten` 1, `upcasting` 2, `process manager` 2; DDD guide 708 lines and 13 `##` sections | verified by grep on this clone, 1 Jan 2027 |
| 29 | Section 15 in its entirety (both cases), the four-combination table of 2.3, the minimum-schema table of 4.2, the metrics of 13.4 | judgement — design opinion, no external source | this guide |
| 30 | Every number in section 16 | derived from the labelled illustrative assumptions; the divisions are shown in place. **No benchmark, no vendor figure** | this guide, 1 Jan 2027 |

### 17.2 What Could Not Be Verified

1. **The date of Greg Young's *CQRS Documents*.** The PDF's text (contents, body and footers) carries no publication date; only the URL path (`/2010/11/`) suggests a date, and Fowler's 2011 bliki points at a *different* 2010 write-up ("CQRS, Task Based UIs, Event Sourcing agh!", codebetter.com, 16 February 2010) as his preferred summary. I did not fetch that codebetter post, so I cannot confirm it is still reachable, and I therefore assert no date for either document beyond "before Fowler's July 2011 bliki" — which is all the lineage claim in 2.1 needs.
2. **The Sagas paper's volume, issue and pages.** Carried from [event_driven_architecture_guide.md](event_driven_architecture_guide.md) §8.2: the ACM Digital Library refused automated access on that pass; authors, title, year (1987) and venue family were verified through a software index, and no page range is asserted here.
3. **The eventstore.com → KurrentDB naming.** eventstore.com now serves KurrentDB branding and the documentation lives at docs.kurrent.io (read 1 Jan 2027). I did not find a dated announcement page for the rename on this pass, so "EventStoreDB is now KurrentDB" is stated as an observation of the current branding, not as a dated corporate fact.
4. **The contents of *Versioning in an Event Sourced System*.** Only the Leanpub table of contents was read. Sections 8 and 9 attribute positions to the book ("Weak Schema", "Changing Semantic Meaning", "Snapshots") because those are chapter titles on that page; no argument from inside the book is quoted, and a reader wanting the actual technique must buy it.
5. **Marten, Axon and Kurrent feature behaviour at scale.** All three are described from vendor documentation and marketing pages. No independent benchmark of throughput, lag or rebuild time was found or run this pass; the 5,000 events/s and 20,000 events/s figures in section 16 are explicitly *assumptions*, not measurements of any of these products.
6. **The claim that the "reporting on the log" and "distributed monolith" anti-patterns are common.** They are stated from the author's experience and from the drawbacks the vendors' own competitors list; no incidence data exists to cite, and none is implied.

### 17.3 Glossary

- **Aggregate** — the cluster of objects over which an invariant is enforced; the consistency boundary and, in an event-sourced design, the stream. Defined in [domain_driven_design_guide.md](domain_driven_design_guide.md) §2.
- **Checkpoint** — the durable record of which event a projection has applied; written in the same transaction as the read-model change; the source of the lag metric and the handle for a rebuild.
- **Command** — an intent addressed to one aggregate, which may be rejected; not a fact.
- **CQRS** — Command Query Responsibility Segregation: separate models for update and display, with or without separate stores, with or without events.
- **Domain event** — a fact in the domain, past tense, named in the ubiquitous language, owned by the aggregate that emitted it.
- **Event** — a recorded fact. In the store: stream id, version, type, data, metadata, recorded-at, position (4.2).
- **Event sourcing** — the storage decision that the append-only event log is the system of record and all state is derived by replay.
- **Event store** — the append-only store of streams with per-stream versions, an expected-version check and a resumable position.
- **Eventual consistency** — the state of a read model that is behind the write model by a measured, bounded interval; in this guide, the product behaviour of 7.2, not an apology.
- **Idempotency** — the property that applying the same operation twice leaves the same result; for a command, an idempotency key recorded with the append; for a projection, a dedupe guard or a replace-not-accumulate update.
- **Optimistic concurrency** — the append contract: succeed only if the stream's current version equals the version the handler read; the mechanism that enforces invariants under concurrent writers.
- **Process manager / saga** — a durable state machine coordinating several aggregates or services, with persisted state, timeouts and compensations.
- **Projection** — the function from stream to read model, plus its checkpoint. Not the table: the process.
- **Query** — a read that never alters state, returning a shape built for the screen or the report.
- **Read model** — a store shaped for one query and derived from the write side; disposable, rebuildable, never written by anything else.
- **Replay** — re-running projections (or a single aggregate) over historical events; deterministic by construction (5.2); the rebuild test (9.3); *not* a backup (9.6).
- **Snapshot** — the aggregate state at a version, stored to shorten a load; a cache, keyed to a version, safe to delete.
- **Stream** — the ordered, append-only sequence of events for one aggregate instance.
- **Upcasting** — transforming an old event version into the current shape on read, so that the stored event is never rewritten.

### 17.4 Cross-references

- [domain_driven_design_guide.md](domain_driven_design_guide.md) — §2 for the aggregate and the domain event (defined there, not here); §3 for the strategic design and context ownership; §1 for its own boundary statement on CQRS and event sourcing as extensions.
- [event_driven_architecture_guide.md](event_driven_architecture_guide.md) — §4 for the four topologies and their costs; §6 for delivery semantics and idempotency; §8 for sagas, compensation and the process manager as a topology question; §9 for schema compatibility and the registry.
- [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) — §7 for CQRS and event sourcing as modernization patterns, and the strangler framing this guide does not repeat.
- [nosql_data_modelling_guide.md](nosql_data_modelling_guide.md) — §6.2 for the read-model storage choices (document, key-value, wide-column, graph) and the "read the strong path for money decisions" rule.
- [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) — §10 for the outbox as the alternative to event sourcing for reliable publication; §11 for lag monitoring; §6 for dedupe stores.
- [monolith_to_microservices_guide.md](monolith_to_microservices_guide.md) — the service-boundary and migration story; §"the distributed monolith" anti-pattern of 14 is theirs in more depth.
- [ddia_study_companion_guide.md](ddia_study_companion_guide.md), [event_stream_processing_guide.md](event_stream_processing_guide.md) — the log as a data structure, and stream processing over it.
- [../banking/posting_engine_core_banking_guide.md](../banking/posting_engine_core_banking_guide.md), [../banking/posting_rules_mechanics_guide.md](../banking/posting_rules_mechanics_guide.md), [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md), [../banking/core_banking_processes_guide.md](../banking/core_banking_processes_guide.md), [../banking/payment_rails_guide.md](../banking/payment_rails_guide.md), [../banking/regulatory_reporting_chain_guide.md](../banking/regulatory_reporting_chain_guide.md), [../banking/risk_data_aggregation_guide.md](../banking/risk_data_aggregation_guide.md) — the banking domain this guide's section 11 leans on.

### 17.5 The close

This guide set out to separate two decisions that the industry sells as one, to price each, and to decline to name a correct option. The gap it was written into is measurable: 26 files in this repository mention event sourcing and one mentions Marten; 23 mention CQRS and none is about it. The thesis it argues is a rule for the design review rather than an answer: adopt event sourcing when the temporal requirement is intrinsic, adopt CQRS when the read shape differs and the invariants are worth protecting, and buy each at its own price. Section 15 prints the case against that rule at full strength — including the one that survives every rebuttal: **an append-only journal plus a normalised model delivers most of the audit claim for a fraction of the cost, so if audit is your only argument for event sourcing, you do not have an argument.** And it prints the case for it — the ledger that cannot be reconstructed from a journal, the read model that costs a projector instead of a migration, the "what did we know when" that a state table cannot answer. The number that decides between them, in the only worked example this series has run, was not either of those: it was **88.9 hours of ten-year replay against a two-hour change window**, and what that number killed was the asynchronous balance screen, not the event store. The one sentence to carry into the design review: **if you cannot state the invariant the write model protects, name the temporal question the log answers, and compute the rebuild against the window you actually have, you are not choosing between CQRS and event sourcing — you are buying both on the strength of a diagram.**

> *Written and verified at source on 1 January 2027 by Jack Liu Shurui, Solution Architect. Citations carry the date they were read; where a source could not be reached or a product figure could not be independently confirmed, section 17.2 says so rather than guessing.*
