# Event-Driven Architecture: An Architecture Style, Its Bills, and the Case Against It

> **By:** Jack Liu Shurui, Solution Architect
> **Context:** Technology / Architecture — Event-Driven Architecture as an architectural style
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Last Updated:** December 2026
> **Sources read at source on:** 29 December 2026 (all dates below are the dates I read the page, unless the page carries its own date)

## Table of Contents

1. [Overview: The Gap, the Boundary and the Thesis](#1-overview-the-gap-the-boundary-and-the-thesis)
2. [What "Event-Driven" Means, and What It Is Not](#2-what-event-driven-means-and-what-it-is-not)
3. [The Vocabulary the Rest of the Guide Uses](#3-the-vocabulary-the-rest-of-the-guide-uses)
4. [The Four Topologies and What Each Costs](#4-the-four-topologies-and-what-each-costs)
5. [Events as Facts: Naming, Granularity, and the Disguised Command](#5-events-as-facts-naming-granularity-and-the-disguised-command)
6. [Delivery Semantics and Idempotency](#6-delivery-semantics-and-idempotency)
7. [Ordering, Partitioning and the Key Decision](#7-ordering-partitioning-and-the-key-decision)
8. [Transactions Across Services: Sagas, Compensation, and the Process Manager](#8-transactions-across-services-sagas-compensation-and-the-process-manager)
9. [The Schema Contract: Evolution, Compatibility, and the Registry](#9-the-schema-contract-evolution-compatibility-and-the-registry)
10. [The Reliability Machinery and Its SLOs](#10-the-reliability-machinery-and-its-slos)
11. [Observability and Debugging in an Async World](#11-observability-and-debugging-in-an-async-world)
12. [Testing Event-Driven Systems](#12-testing-event-driven-systems)
13. [Security, PII and Compliance in Streams](#13-security-pii-and-compliance-in-streams)
14. [The Organisational Side](#14-the-organisational-side)
15. [When NOT to Event-Driven, and the Case Against the Thesis](#15-when-not-to-event-driven-and-the-case-against-the-thesis)
16. [A Cymbal Bank Worked Example](#16-a-cymbal-bank-worked-example)
17. [The Claims Audit, What Could Not Be Verified, the Glossary, the Cross-References and the Close](#17-the-claims-audit-what-could-not-be-verified-the-glossary-the-cross-references-and-the-close)

## 1. Overview: The Gap, the Boundary and the Thesis

### 1.1 The gap, measured

This repository has 735 markdown files. On 29 December 2026 I re-ran the term counts and got numbers identical to the dispatcher's: `event-driven architecture` appears in 43 files, and the single largest concentration is 12 mentions inside [event_stream_processing_guide.md](event_stream_processing_guide.md) — a guide about *event stream processing*, which covers the architectural style only in its section 8, roughly 75 lines (lines 900–973). No file in the repository is *about* event-driven architecture. The vocabulary that the discipline depends on is close to absent. The full set of counts for that run, files containing the term (case-insensitive): `event-carried state transfer` 1, `event storming` 1, `choreography` 16, `CQRS` 22, `event sourcing` 23, `pub/sub` 30, `outbox` 39, `saga` 47, `event-driven architecture` 43. Read that list again. "Event-driven architecture" is *named* in 43 files but the four patterns that make it an architecture are named in one file each — which is what a vocabulary-free label looks like. Estates that talk this way usually have the noun and not the discipline. That is the subject of this guide.

### 1.2 The boundary — what this guide does not own

I cross-reference these rather than repeat them:

| Topic | Owned by |
|---|---|
| ESP-in-EDA view: the request-vs-event table, the four patterns one paragraph each, Kafka/Flink/ksqlDB roles, schema compatibility names, data mesh, enterprise event bus | [event_stream_processing_guide.md](event_stream_processing_guide.md) §8 (lines 900–973) |
| Transactional outbox and event-sourcing mechanics as a **data-loss remedy** (three loss points, acks, offsets, dedupe store, DLQ, broker guarantees per vendor) | [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §10 |
| Legacy integration pattern catalogue — event-driven, CQRS, outbox as modernization patterns | [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) §7 |
| Complex event processing, pattern matching over windows | [complex_event_processing_guide.md](complex_event_processing_guide.md) |
| Brokers and runtimes | [kafka_alternatives_guide.md](kafka_alternatives_guide.md), [nats_guide.md](nats_guide.md), [apache_eventmesh_guide.md](apache_eventmesh_guide.md), [kafka_virtualization_guide.md](kafka_virtualization_guide.md) |
| Decomposition and migration | [monolith_to_microservices_guide.md](monolith_to_microservices_guide.md) |
| Middleware estate, BPM and the saga in the platform context | [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §3.9 |
| Schema drift over time as a data problem | [schema_evolution_data_drift_guide.md](schema_evolution_data_drift_guide.md) |
| Siblings worth reading alongside | [temporal_workflow_guide.md](temporal_workflow_guide.md), [ddia_study_companion_guide.md](ddia_study_companion_guide.md), [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) |

Note on the broker links: there is **no** `technology/kafka_guide.md` in this repository. Kafka claims in this guide rest on `kafka.apache.org` documentation and are linked to [kafka_alternatives_guide.md](kafka_alternatives_guide.md) and [kafka_virtualization_guide.md](kafka_virtualization_guide.md) for broker comparison and runtime questions. This guide owns one thing: **event-driven architecture as an architecture style** — the definition, the four topologies and their costs, events-as-facts design, delivery semantics and idempotency, ordering and partition keys, sagas and compensation, the schema contract, the reliability and observability machinery, testing, security, the organisational question, and the case against.

### 1.3 The thesis

Event-driven architecture is not "we use a broker". The style is defined by **the direction of the dependency**: a producer publishes a stated fact and does not know who consumes it, when, or how many times. The decoupling is the product. The bill arrives later, as consistency, ordering, delivery and debugging problems that a request/response design never had — and the discipline is the set of decisions that pay that bill:

- events that are **facts**, named in the past tense, not commands in disguise;
- a **topology chosen on purpose** (event notification, event-carried state transfer, event sourcing, CQRS) with its costs stated out loud;
- **delivery semantics with idempotency** on the consumer, because at-least-once is what you actually get;
- the **transactional outbox** for the dual-write problem;
- a **saga with semantic compensations** instead of a two-phase commit across services;
- a **partition key** chosen so that the invariant and the ordering sit on the same key;
- a **schema contract** with a compatibility rule;
- **observability** that can follow one business event across the hops.

The failure mode is short and common: **"we have Kafka, therefore we have event-driven architecture."** Most estates that call themselves event-driven are event-notified, with commands disguised as events. They pay the cost of asynchrony — lag, duplicates, partial state, three-in-the-morning debugging — and take none of the decoupling, because the producer still knows exactly who is supposed to act and what they are supposed to do. Corollary, and it is the operational heart of this guide: **the decision is per-service and per-invariant, not per-organisation.** A bank does not become event-driven. One flow, on one invariant boundary, gets events; the rest stays as it was. Any architecture-review conversation that begins "our target is event-driven" has already skipped the decision.

### 1.4 The one-paragraph answer a banker would accept

An event-driven architecture is one in which a service that changes something *publishes a statement of fact* to a channel it does not control — for example, "this payment was posted to the ledger" — and the services that care about that fact pick it up on their own schedule, over their own connection, at whatever speed they can sustain. The publisher does not have a list of who is listening, does not wait for them, and does not know how many times they will read the same fact; each consumer is expected to cope with seeing it twice and with seeing it late. What the bank buys is that the payment service can be built, changed, ring-fenced and taken down without renegotiating seven integrations, and that a new reporting or fraud consumer can be attached to the same facts without the payer being modified or redeployed. What the bank owes is that every consumer's view of the payment is *eventually* right rather than immediately right, that someone owns the ordering guarantee on the account, that duplicates are harmless by construction, and that when the view is wrong there is a way to find which hop dropped or duplicated the fact. It is a trade of "everything agrees right now" for "everything is agreed eventually, and the parts don't have to be up at the same time" — a trade that is worth making where the fan-out is genuine, and not worth making where a database transaction would have finished the job.

## 2. What "Event-Driven" Means, and What It Is Not

### 2.1 The anchor: four different things people call "event-driven"

Martin Fowler's note ["What do you mean by 'Event-Driven'?"](https://martinfowler.com/articles/201701-event-driven.html) is dated **07 February 2017** on the page (read 29 December 2026), with an "Updates 2017-02-08" line noting a tweak to the discussion of the event log versus application state. It exists because a Thoughtworks workshop found that "when people talk about 'events', they actually mean some quite different things." Its four patterns are not four flavours of one architecture; they are four architectures that share a word:

1. **Event Notification** — a system sends messages to notify others of a change in its domain; the source "doesn't really care much about the response", and the event "need not carry much data on it, often just some id information and a link back to the sender". Low coupling, simple to set up. Its trap, in Fowler's words: "it's very easy to make nicely decoupled systems with event notification, without realizing that you're losing sight of that larger-scale flow, and thus set yourself up for trouble in future years."
2. **Event-Carried State Transfer** — events carry the changed data, so "they don't need to contact the source system in order to do further work". The recipient keeps its own copy; it can work when the source is down. The cost is that "there's lots of data schlepped around and lots of copies" and "more complexity on the receiver".
3. **Event-Sourcing** — "whenever we make a change to the state of a system, we record that state change as an event, and we can confidently rebuild the system state by reprocessing the events at any time in the future. The event store becomes the principal source of truth." Fowler flags two misconceptions worth keeping: there is "no need for event processing to be asynchronous" for event sourcing (git commits are synchronous), and not everyone in an event-sourced system needs to understand the log — there should be "a clear separation between domain processing and deriving a working copy from the event log."
4. **CQRS** — separate models for update and read. Fowler's own caveat in the 2017 note: "Strictly CQRS isn't really about events, since you can use CQRS without any events present in your design."

And his framing sentence, which is the most load-bearing line in the note for a practising architect: the core problem "is confusing the different patterns", and "all these patterns are good in the right place and bad when put on the wrong terrain. But it's hard to figure out what the right terrain is when we conflate the patterns." That is the same failure as "we have Kafka therefore we have EDA", one level up: a *conflation* failure, not a tooling failure. Two supporting dates, read 29 December 2026. Fowler's Event Sourcing write-up at `martinfowler.com/eaaDev/EventSourcing.html` is dated **12 December 2005** and describes itself as draft material from the mid-2000s that the author has not had time to revise; its one-line summary is "Capture all changes to an application state as a sequence of events." His CQRS bliki page `martinfowler.com/bliki/CQRS.html` is dated **14 July 2011** — the date is confirmed, not contested, on this run — credits the term to Greg Young, and warns that "for most systems CQRS adds risky complexity" and "you should be very cautious about using CQRS". (The repo's [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) §11 flags this date against a mis-citation of "Fowler 2010"; the 2011 page date is what I read.)

### 2.2 Event, command, query — and the past-tense test

Microsoft's Azure Architecture Center draws the distinction in one line each (page read 29 December 2026, "Last updated on 02/18/2026"): "A *command* is a message that requests a specific action from the consumer. An *event* is a message that informs the consumer that an action occurred." The producer of an event "has no expectation that the event will result in any specific action", may have "multiple subscribers or no subscribers at all", and does not expect an acknowledgement. A command, by contrast, "must be delivered at least once" and "consumers shouldn't process a command more than one time". The same page's architecture-style article puts the decoupling in one sentence: "a producer doesn't know which consumers are listening." The practical test is grammatical and it is surprisingly effective: take the topic name, drop the noun, and ask whether the verb is past tense. An imperative name (`PostPayment`) tells you the sender has a recipient in mind; a past-tense name (`PaymentPosted`) does not. An event is a fact. Facts are past tense, already true, unowned by the consumer, and cannot be rejected — a consumer may be surprised by a fact but cannot veto it. A command is a request that can be refused. Mixing them is the single most expensive design error in this field (section 5).

### 2.3 What EDA does not mean

- **Not a broker.** A broker is a component; the style is a dependency direction. You can run Kafka perfectly and have no event-driven architecture (a `SendEmail` topic with one consumer is RPC with extra steps). You can have the style with a plain database table and no broker at all — an outbox table plus a consumer reading it is event-driven in every sense that matters, only slow.
- **Not a batch file.** A batch file hands over control: the sender decides what the receiver will do and when. Events invert that. (A file can *carry* events, and nightly extracts can be the last-mile transport of a stream — see [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md). What makes it a batch *file* is the handover of control, not the format.)
- **Not a message queue by another name.** A queue is a *destination*: it exists so a named consumer can pick up work, and it competes messages away. A log is a *record*: multiple unrelated consumers each get their own position (section 7). Point-to-point queue integration is the *competing-consumers* shape, and Azure's style page explicitly distinguishes it from the publish-subscribe shape.
- **Not automatically scalable.** The broker scales. Your consumer group scales only to the partition count, your partition count is fixed at topic creation and repartitioning is a migration, and your database is now receiving the same write volume as the transaction that produced the event, plus the state you kept when you stopped calling the producer (section 7).
- **Not automatically decoupled.** If the event schema is the producer's internal table row, if the consumer reads the producer's database to complete the picture, or if the event name tells the consumer what to do, you have a coupled design with a broker in the middle. Azure's own "Other considerations" warns that "events are often visible to multiple components in a workload, even if those components don't consume them or aren't meant to consume them."
- **Not eventual consistency by decree.** If the business needs a straight answer, a saga returning "we will let you know" is a product decision, not an architecture decision (section 15).

### 2.4 Sync, async, streaming: a spectrum, not a switch

The repository already carries the request-versus-event comparison table in [event_stream_processing_guide.md](event_stream_processing_guide.md) §8.1 (lines 906–917), and I am deliberately not copying it. What the table does not show is that the three shapes sit on a spectrum with different *who-holds-the-state* answers:

| Shape | Who waits | Who holds the state between steps | Failure mode the caller sees |
|---|---|---|---|
| Synchronous request/response | the caller | nobody (a call stack) | an error, immediately, at the caller |
| Asynchronous request/reply (a reply queue) | the caller, or its polling loop | the broker | a timeout, then a puzzle: did it happen? |
| Event notification / pub-sub | nobody | each consumer, in its own store | silence — nobody is waiting, so nobody is told |
| Event streaming (a log) | nobody; readers are at offsets | the log itself, plus each reader's projection | lag, and a stream that is behind rather than broken |

The right-hand column is the whole argument of sections 10 through 12: the further right you go, the less the failure is reported to you and the more it has to be *monitored*. That is not a flaw to be engineered away. It is the price of the column to its left being empty.

## 3. The Vocabulary the Rest of the Guide Uses

One sentence each; the alphabetical glossary is in section 17.

- **Event** — a statement, in the past tense, that something happened, which a consumer cannot reject.
- **Command** — a request that a named consumer do something, which can be refused; not an event, and never to be routed as one.
- **Fact** — the property an event is supposed to have: it was true at the moment it was emitted, and it stays true.
- **Topic** — a named, durable, append-only collection of events in a broker; the unit of subscription and of retention.
- **Stream** — a topic understood as an unbounded ordered sequence of events over time.
- **Log** — the storage structure underneath a stream: an append-only file of offset-indexed records, replicated to a quorum.
- **Partition** — a shard of a topic; ordering exists inside it and nowhere above it.
- **Offset** — a record's position in a partition; a consumer's position (its "committed offset") is the consumer's bookmark.
- **Consumer group** — a set of consumer instances that share the partitions of a topic, one owner per partition at a time; the unit of scaling.
- **Broker** — the server that stores and serves the log.
- **Producer / consumer** — the process that appends to a topic / the process that reads from it at its own offset.
- **Delivery semantics** — promise about how many times a record is delivered: *at-most-once* (may be lost, never duplicated), *at-least-once* (never lost, may be duplicated), *exactly-once* (in the narrow sense section 6 pins down).
- **Idempotency** — the property that processing the same message twice leaves the same outcome as processing it once; for a consumer, the property the delivery guarantee makes mandatory.
- **Outbox** — a table, written in the same database transaction as the business change, holding events that must still be published.
- **Inbox** — the consumer-side mirror: a table of message identifiers already processed, used to discard duplicates.
- **Saga** — a business transaction spanning services, implemented as a coordinated sequence of local transactions with compensating transactions for the steps that must be undone.
- **Choreography** — coordination by each participant reacting to the events of the previous one, with no coordinator.
- **Orchestration** — coordination by a coordinator that tells each participant what to do and tracks the outcome.
- **Process manager** — the stateful coordinator of a long-running flow, holding the state a choreography would have nowhere to keep.
- **Correlation ID** — an identifier shared by all messages belonging to one business transaction, used to find them again.
- **Causation ID** — the identifier of the message that directly caused this one; the edge in the graph.
- **CloudEvents envelope** — a vendor-neutral set of context attributes (`id`, `source`, `type`, `specversion`, `time`, `subject`, plus extensions) describing an event, independent of its payload format.
- **Schema registry** — a service that stores event schemas by subject and version, and enforces a compatibility rule on every new version.
- **Compaction** — a retention mode that keeps the latest record per key rather than deleting by age; the topic becomes a changelog of current state rather than a history of events.

## 4. The Four Topologies and What Each Costs

"Topology" here means the shape of the dependency that the event introduces, not the network diagram. Fowler's four patterns are the four topologies; the fifth thing — the process manager — is not a fifth topology but the stateful coordinator that makes the first four survivable when a flow spans several hops. Azure's style page calls the same distinction "broker topology" versus "mediator topology": in the broker shape "no component owns or is aware of the state of any multistep business transaction", which is "highly decoupled" and also "a source of data inconsistency"; the mediator "maintains the state and manages error handling and restart capabilities" but "introduces increased coupling between components, and the event mediator can become a bottleneck or a reliability concern." Both pages are describing one trade in two vocabularies.

### 4.1 Event notification (thin event)

The producer emits an identifier and a hint; the consumer calls back for the rest. Costs, in the order they arrive: it is chatty (one event becomes N calls back to the producer, so the producer's read path now carries the fan-out it was told to avoid); **temporal coupling returns through the side door** — the consumer cannot process the event if the producer's API is down, so "the producer doesn't know who consumes" is true but "the producer doesn't need to be up" is false; and the flow that runs across the events is "not explicit in any program text", which Fowler names as the trap (you can only see it by monitoring a live system). What it buys: the smallest contract surface of the four — the payload is nearly stable by construction, so schema churn is minimal, and PII in the stream is minimal (section 13).

### 4.2 Event-carried state transfer (fat event)

The event carries the changed data; consumers keep a replica. Buys: no callback, so the consumer is genuinely independent of the producer's availability — "greater resilience, since the recipient systems can function if the customer system becomes unavailable", lower latency, no read load on the producer, per Fowler. Costs: data duplication (n copies of the customer), a receiver that must "sort out maintaining all of the state", and a **contract that now includes the data, not just the identifier** — every field you add is a field you must keep compatible forever and a field that is now in the log, replicated, retained, and subject to erasure (section 13). Azure's version of the same choice: "Include all required attributes in the payload" gives consumers everything but "larger payloads increase transport cost and bandwidth consumption, and can lead to data consistency problems because of multiple systems of record."

### 4.3 Event sourcing (the log is the source of truth)

State is derived by replaying facts; the event store is the principal source of truth (Fowler, 2017 note; and the 2005 write-up). Buys: a strong audit capability ("accounting transactions are an event source for account balances", in Fowler's words), the ability to "recreate historic states by replaying the event log up to a point", alternative histories by injecting hypothetical events, and non-durable working copies (snapshots) — plus the property the repo's reliability guide cares about: the fact is durable even if the broker loses the message ([message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §10). Costs: replay is expensive and needs snapshots; **replay becomes problematic "when results depend on interactions with outside systems"** (Fowler's own caveat — an event-sourced design that called a payment network during replay cannot be replayed); schema evolution is permanent work because old events are never rewritten; retention is forever unless you archive; and "many people find the event processing adds a lot of complexity to an application". For a bank's posting engine this is the natural fit — a posting is a fact, a balance is a projection — see [banking/posting_engine_core_banking_guide.md](../banking/posting_engine_core_banking_guide.md).

### 4.4 CQRS (two models, two stores)

Separate write and read models, usually two stores, joined by events. Buys: each side is shaped for its job — the write side for invariants, the read side for the query that actually gets run; read scale independent of write scale; and the read side can be rebuilt. Costs: two stores and two deployments; **projection lag** as a first-class product behaviour ("your payment is posted, but the balance screen may still show the old number for a second"); a rebuild cost measured in replay time (section 16 computes one: 31 minutes for a month of events at 20k events/s, illustrative); and the risk Fowler names outright — a project where "any change took twice the work to update both the read and write models". Note his warning that this is often a *conflation* failure: that project manager's "event sourcing had been a disaster" was probably CQRS's bill.

### 4.5 The table

| Topology | Optimises for | What it costs | What breaks first |
|---|---|---|---|
| **Event notification** | minimum contract surface, minimum coupling in the type system | chatty callbacks; temporal coupling to the producer's read API; an invisible end-to-end flow | the producer's read path under fan-out; then the flow nobody can see |
| **Event-carried state transfer** | consumer independence and latency | duplicated data; a data-bearing contract; PII in the log | the contract (fields you cannot remove) and the erasure story |
| **Event sourcing** | audit, replay, temporal queries, derived views | replay cost, snapshots, forever-schema, event-store retention | replay determinism (external calls) and storage growth |
| **CQRS** | read model shaped for the query; independent read scale | two stores, projection lag, rebuild cost, double maintenance | projection lag under load; then a rebuild that takes longer than the window you have |

### 4.6 The fifth thing: the process manager

Choreography has no place to keep state. The moment a flow needs to remember "we reserved funds 40 seconds ago and the ledger post has not come back", something must hold that fact, and in a choreography it is held implicitly — in whatever the next consumer happens to infer. The process manager makes the state explicit: a stateful coordinator with a persisted state machine, timeouts, and compensation logic. microservices.io's saga pattern calls the same thing an orchestrator, "an orchestrator (object) tells the participants what local transactions to execute", against choreography where "each local transaction publishes domain events that trigger local transactions in other services". When it beats choreography: when the flow has more than about three steps, when it needs a timeout decision ("reserved but not posted after 30 seconds — release"), when the flow needs to be queried ("where is this payment?"), when a step can be retried from a known point, or when the compensation order matters. Azure's mediator topology sentence is the same conclusion: the mediator "maintains the state and manages error handling and restart capabilities". The durable-execution implementations of this idea are in [temporal_workflow_guide.md](temporal_workflow_guide.md); the BPM lineage is in [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §3.9.

## 5. Events as Facts: Naming, Granularity, and the Disguised Command

### 5.1 The past-tense test, applied

The test from section 2.2 is not a style preference; it is a diagnostic. Take the topic name, drop the noun, and ask whether the verb is past tense. `PaymentInitiated` passes. `InitiatePayment` fails, and the failure tells you something specific: a message whose name is an imperative has a *known recipient* in the sender's head. Turn it back into a fact and the sender's mental model changes with the name.

### 5.2 Domain event versus integration event

Two different artefacts are often given one name.

- The **domain event** is internal to a bounded context: `FundsReserved` inside the payments context, with fields that reflect the domain's language and no promise about stability across contexts.
- The **integration event** is the published contract: the subset of the fact that leaves the boundary, with a schema, a version, a compatibility rule, a retention, a PII classification, and an owner.

The discipline is to publish *integration events* derived from domain events, and never to publish the domain object directly. The moment a consumer deserialises your aggregate, your aggregate's refactoring is a breaking change to another team's deployment. That is the failure the repo's [monolith_to_microservices_guide.md](monolith_to_microservices_guide.md) treats as a decomposition problem; here it is an event-design problem. The integration event also gives you the place to put the security decision of section 13: a field can be in the domain event and absent from the integration event.

### 5.3 The disguised command

Fowler's sentence is the anchor, from the 2017 note (read 29 December 2026): "A simple example of this trap is when an event is used as a passive-aggressive command. This happens when the source system expects the recipient to carry out an action, and ought to use a command message to show that intention, but styles the message as an event instead." (This sits under Event Notification — the name for a fact that is really a request.) The symptoms, in the order a reviewer meets them:

1. **One consumer, and the producer knows its name.** There is one consumer group and the producer's team refers to it in design documents. If the consumer is replaced, the producer's team is in the change approval. That is point-to-point coupling with a broker subscription instead of a URL.
2. **The event name is an imperative**, or the payload contains instructions: `notifyCustomer: true`, `targetQueue: "collections"`, `ifStatus: "APPROVED"`. Fields that tell the consumer what to do are the tell.
3. **The producer waits for the effect, or assumes it.** A downstream "daily reconciliation" exists because the producer cannot know whether the instruction was carried out. The producer has reconstructed a callback out of a monitoring job.
4. **The consumer is the only possible reader of the payload.** A thin event whose fields only make sense to one consumer means the event was addressed, whatever the header says.
5. **Removing the consumer requires a producer change.** If deleting a subscription requires the producer to stop producing, the subscription was never independent.

The cure is either (a) renaming and re-shaping it into a command and sending it *as* a command to one named consumer, honestly — which is a legitimate design, and a queue is then the right channel (section 15); or (b) finding the fact underneath. "Send a payment reminder email" is a command. The fact may be `PaymentDueDatePassed` — and once you have that fact, the reminder is one consumer among several who could use it. There is a second, subtler version: the event is a fact, but the *ordering* between two events is load-bearing and the producer polices it ("consumers must process `FundsReserved` before `LedgerPosted`"). That is a disguised command in the ordering dimension, addressed in section 7.

### 5.4 Thin versus fat, and what each does to the contract

| | Thin event (notification) | Fat event (state transfer) | Event sourcing (change + state) |
|---|---|---|---|
| Payload | identifiers and a hint | the changed data | the change itself, with enough data to apply it |
| Consumer needs the producer's API | yes, per event | no | no |
| Schema surface | small, stable | grows with the data model | the domain's facts |
| PII in the log | minimal | whatever the entity holds | whatever the facts contain |
| Coupling left | temporal (producer must be up) | data model (every field is a promise) | domain language and fact granularity |

Azure's style-page guidance names both payload approaches and their opposite costs: include all attributes and you get "data consistency problems because of multiple systems of record, especially after updates. Contract management and versioning can also become complex"; include only keys and you get "better data consistency because there is a single system of record" but "worse performance than the first approach because consumers must query the data source frequently." The choice is per-event, not per-system. A `CustomerAddressChanged` event that carries the new address and the effective date is often right, because the address is small, non-volatile, and the consumer genuinely needs it to do its work without a callback. A `CustomerProfileUpdated` event carrying the whole profile is usually wrong: it is fat, it trends toward PII, and it will grow a field every quarter.

### 5.5 One event per business fact, at the right granularity

Granularity is the design decision with the least textbook guidance and the highest cost of getting wrong. Both directions have a failure, and Azure's challenge list names both: "Generating an excessive number of fine-grained events can saturate and overwhelm the system. An excessive volume of events makes it difficult to effectively analyze the overall flow of events. This problem is exacerbated when changes need to be rolled back. Conversely, overly consolidating events can also create problems, which results in unnecessary processing and responses from event consumers." Its own example of the right shape: a compliance component that needs only success or failure can be served by two event types, *compliant* and *noncompliant*. Three rules of thumb that I use, stated as judgement rather than citation:

- **One event per state transition the business would recognize and reconcile.** If the business would write it in a log line, approve it, or reverse it, it is a fact. If it is an internal step of one aggregate's mutation, it is not published.
- **The event should be replayable into the consumer's state without the producer.** If a consumer needs three events to build one row and the third can arrive without the second, the granularity is below what the consumer's invariant can tolerate.
- **A rollback after publication is never one event.** If a business action produces five events that later must be reversed, you owe five compensations (section 8). Fine-grained events multiply the compensation surface. This is the argument for slightly coarser facts at an integration boundary, and for event sourcing internally where the fine grain *is* the state.

### 5.6 The naming table

| Bad | Why | Better |
|---|---|---|
| `InitiatePayment` | imperative — this is a command | `PaymentInitiated` |
| `SendNotification` | imperative, addressed | `PaymentPosted` (the notification is a consumer's job) |
| `UpdateBalance` | imperative and internal | `AccountBalanceChanged` / `AmountDebited` |
| `PaymentRequested` | ambiguous: requested by whom, of whom? | `PaymentInitiated` (the fact) or `PostPayment` (the command) |
| `PaymentEvent` | no verb, no fact | `PaymentPosted` |
| `PaymentPostedV2` | version in the name (see section 9) | `PaymentPosted` + schema major version |
| `customer.updated` | noun + generic verb, leaks nothing true | `CustomerAddressChanged` |
| `e1`, `msg_8832` | identifiers named for the transport | `PaymentPosted`, and `event_id` for identity |

The last row is worth a moment. The event's `id` and the event's `type` answer different questions: `id` is "which occurrence is this" (dedupe key, section 6); `type` is "what kind of thing happened" (routing, schema lookup, catalogue entry). Naming a type for its occurrence number guarantees that no consumer can write a `switch` statement.

## 6. Delivery Semantics and Idempotency

### 6.1 What the three words actually buy

Kafka's design documentation (read 29 December 2026) is blunt about the vocabulary — this is a quotation from the page:

> "Many systems claim to provide 'exactly-once' delivery semantics, but it is important to read the fine print, because sometimes these claims are misleading (i.e. they don't translate to the case where consumers or producers can fail, cases where there are multiple consumer processes, or cases where data written to disk can be lost)."

The same page then states the default plainly: "Kafka guarantees at-least-once delivery by default, and allows the user to implement at-most-once delivery by disabling retries on the producer and committing offsets in the consumer prior to processing a batch of messages." The consumer-side mechanism, in its own words, is a choice of ordering: read-then-commit-then-process corresponds to at-most-once ("as in the case of a consumer failure messages may not be processed"); process-then-commit corresponds to at-least-once ("the new process that takes over the first few messages it receives will already have been processed"), and "In many cases messages have a primary key and so the updates are idempotent (receiving the same message twice just overwrites a record with another copy of itself)." So: at-most-once and at-least-once are not *broker features* you pick; they are properties of where the consumer commits its offset relative to its side effect. That is why the answer to duplicates lives in the consumer.

### 6.2 What Kafka's exactly-once actually covers

From the same page:

- **Idempotent producer.** "Since 0.11.0.0, the Kafka producer also supports an idempotent delivery option which guarantees that resending will not result in duplicate entries in the log. To achieve this, the broker assigns each producer an ID and deduplicates messages using a sequence number that is sent by the producer along with every message." Scope: duplicates *in the log* from a retrying producer, within a producer session.
- **Transactions.** "the producer supports the ability to send messages atomically to multiple topic partitions using transactions, so that either all messages are successfully written or none of them are." Scope: Kafka-to-Kafka writes, plus the consumer offset as a record in an internal topic.
- **Exactly-once.** "the consumer's position is stored as a message in an internal topic, so we can write the offset to Kafka in the same transaction as the output topics receiving the processed data." And then the boundary: "Exactly-once delivery for other destination systems generally requires cooperation with such systems, but Kafka provides the primitives which makes implementing this feasible." The docs also note the configuration discipline — `isolation.level=read_committed`, `enable.auto.commit=false`, `transactional.id` on the producer — and that "Kafka supports exactly-once delivery in Kafka Streams" specifically.

Read that as a scope statement rather than a feature list: **exactly-once is a Kafka-to-Kafka property.** It does not cover your write to a customer ledger in Oracle, your charge to a card scheme, your email, or your HTTP call to the core. The moment the transaction's other participant is not Kafka, you are back to "at-least-once plus idempotency", and the docs say so. This is the distinction I would put on a slide in a design review: **exactly-once in the plumbing is not exactly-once in the system.** For the system, exactly-once means exactly one business effect, and the only way to get it is to make the effect detectable and suppressible — a dedupe key the *business* already agrees on.

### 6.3 Where the idempotency must live: the consumer

microservices.io's Idempotent Consumer pattern (read 29 December 2026 at `microservices.io/patterns/communication-style/idempotent-consumer.html` — note that `…/patterns/data/idempotent-consumer.html` returns 404, see section 17) states the obligation: "a consumer must be idempotent: the outcome of processing the same message repeatedly must be the same as processing the message once." Its example is exactly a banking one: "a consumer of an `AccountDebited` message that subtracts the debit amount from the current balance would calculate the incorrect balance." The solution is to "record the IDs of processed messages in the database", either in a separate `PROCESSED_MESSAGES` table or by storing the ID in the business entities, with a primary key that makes the duplicate insert fail: the handler inserts the message ID after "starting the database transaction", the insert "will fail if the message has been already processed successfully", and "the message handler can then rollback the transaction and ignore the message." Two things to add that the pattern page does not emphasise and that decide whether it works in practice:

1. **The dedupe insert and the business write must be in the same local transaction.** If the dedupe is a Redis `SETNX` and the business write is in Postgres, you have re-created the dual-write problem inside the consumer (section 6.1 defines it). The inbox row goes in the same transaction as the effect. This is why the pattern's primary key trick works: the duplicate causes a constraint violation inside the transaction you were going to roll back anyway.
2. **A business key is better than a message ID when you have one.** A `payment_id` plus an `entry_type` is a natural key the business already enforces; deduping on it means even a *reconstructed* message (a replay, a corrected re-emit) is harmless. Deduping on `event_id` only protects against the same message twice — not against the same business fact arriving under a new ID because someone re-emitted it from a replay or a manual fix.

### 6.4 The dual-write problem, and the outbox as the answer

An application that must (a) commit a business change to its database and (b) publish an event to a broker cannot do both atomically. The failure modes are symmetric and both are real: crash after commit and the event is lost (the customer's money moved, nobody was told); crash after publish and the event is a phantom (the ledger is told about money that did not move). The pattern page for the transactional outbox (read 29 December 2026) puts the force directly: "it is not viable to use a traditional distributed transaction (2PC) that spans the database and the message broker. The database and/or the message broker might not support 2PC. And even if they do, it's often undesirable to couple the service to both the database and the message broker." The remedy — the outbox table written in the same transaction, plus a relay — is owned by [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §10 as a *data-loss* remedy, and I will not re-argue it. What that section does not do is design the thing. That is the rest of this section.

#### 6.4.1 The outbox table's shape

The considerations, in the order they bite:

| Column | Why it is there | The mistake |
|---|---|---|
| `id` (bigserial/uuid) | ordering and relay cursor | random UUIDs destroy insert locality and make cursor ordering unusable; use a monotonic id for the cursor and a separate stable `event_id` for identity |
| `event_id` (uuid) | stable dedupe key the consumer uses; survives relay retries and replays | generating a new `event_id` on each relay attempt — that makes the consumer's dedupe useless |
| `aggregate_type`, `aggregate_id` | the key for ordering (section 7) and for debugging | omitting them and putting the key only inside the payload, where the relay cannot see it |
| `event_type` | routing, catalogue, schema subject | putting the version in the type string |
| `payload` (jsonb/bytes) | the event as the consumer will receive it | storing a pointer to the business row ("read row 8812 when you get this") — that is an event notification with a stale-data bug built in |
| `headers` (optional) | CloudEvents context attributes, trace context, correlation/causation ids | stuffing headers into payload and losing the ability to route on them |
| `published_at` / `status` | relay's progress | `status` with three states and no index; or deleting rows and losing the ability to answer "did we ever publish this" |

The primary key for ordering deserves a sentence of its own. Two service instances writing to the same aggregate must produce events that the relay publishes in transaction order — the outbox pattern page requires that "messages must be sent to the message broker in the order they were sent by the service", and "this ordering must be preserved across multiple service instances that update the same aggregate", with the example "since `T1` precedes `T2`, event `E1` must be published before `E2`." Two instances means two database sessions and interleaved sequence values; so either you serialise the aggregate's writes (a row lock, or a single writer per aggregate) or you reconcile the outbox order against the aggregate's own version. The clean version is the second: put the aggregate's monotonic version in the outbox row (`aggregate_version`) and let the relay and the consumer both order by `(aggregate_id, aggregate_version)` rather than by `id`. That turns "the relay must not reorder" from a hope into a check — the consumer can *detect* a gap.

#### 6.4.2 The relay: polling publisher or CDC

microservices.io lists exactly two implementations ("There are two patterns for implementing the Message relay: the Transaction log tailing pattern, the Polling publisher pattern"), and [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §10.4 compares them operationally. The design detail that matters at review time:

- **Polling.** `SELECT ... FROM outbox WHERE published_at IS NULL ORDER BY aggregate_version, id LIMIT 500 FOR UPDATE SKIP LOCKED`, publish, then `UPDATE ... SET published_at = now()`. `SKIP LOCKED` is what lets you run two relay instances without duplicate publishing; the cost is the polling interval on your publish latency floor and an index on `(published_at, id)` to keep the query cheap as the table grows.
- **CDC (transaction-log tailing).** The database's own replication log is the cursor; the relay cannot skip a row and cannot see a row the transaction rolled back. It removes the polling latency and the `SKIP LOCKED` dance, at the cost of a second operational dependency and a coupling between your outbox's physical layout and your event's contract (a column rename is now an event change).

The relay publishes **at least once**, by design. The pattern page is explicit: "The Message relay might publish a message more than once. It might, for example, crash after publishing a message but before recording the fact that it has done so. When it restarts, it will then publish the message again. As a result, a message consumer must be idempotent, perhaps by tracking the IDs of the messages that it has already processed." Do not try to make the relay exactly-once. Make it at-least-once and make the consumer idempotent; the two layers compose, and the attempt to get exactly-once out of the relay re-creates the dual write you just removed.

#### 6.4.3 Cleanup and the outbox's own retention

Rows are deleted (or archived) only when the relay has published them *and* a window has passed that is longer than the worst-case late consumer of the outbox itself — usually 24–72 hours, because a row is the evidence for "did this event ever exist". Deleting immediately turns the outbox into a queue with no receipts: when a consumer reports "the posting for payment X never arrived", the outbox is the only place that can answer "we did publish it, and here is the event_id". Keep it long enough to answer that question, and put the retention on the operational dashboard (section 10) as a table size, not just as a row count. The second cleanup question is the payload. An outbox retaining event payloads retains PII for that window. Section 13's erasure argument applies to the outbox as much as to a topic; if the payload must be in the outbox, the retention window is a data-protection decision, not only an engineering one.

#### 6.4.4 The inbox, and why "at least once plus dedupe" is the whole answer

The consumer's inbox is the same table shape in reverse: `(subscriber_id, event_id)` primary key, the business write, and the inbox insert in one transaction. If the effect is naturally idempotent — an upsert keyed by a business id, a state machine that rejects an illegal transition — the inbox is optional. If the effect appends, increments, or sends, it is not optional. The practical selection rule: **write the effect so it is idempotent by construction where you can; buy an inbox where you cannot.** Most "consumer not idempotent" bugs are appends masquerading as upserts — an `INSERT INTO ledger_entry` where the author mentally pictured an update.

### 6.5 Vendor-slide exactly-once versus system exactly-once

| Claim | What it actually says | What it does not cover |
|---|---|---|
| "Exactly-once delivery" (broker marketing) | on the vendor's own hop, duplicates are suppressed by transactional commit — Kafka's own docs restrict this to Kafka Streams and Kafka-to-Kafka with read-committed | your DB write, your downstream API, your email |
| "Idempotent producer" | a retrying producer does not create duplicates in the log | a second producer instance with a new producer id; a re-emit from a replay |
| "Exactly-once processing" (stream processor) | the operator's state and the offsets advance atomically | non-transactional side effects (sink connectors, HTTP calls) unless the system cooperates — Kafka's docs: "generally requires cooperation with such systems" |
| "Exactly-once into our warehouse" | typically: the loader dedupes on a key, i.e. at-least-once plus idempotency | the case where the key is not what the loader thinks it is |
| System exactly-once (the thing you actually want) | exactly one *business effect* per business fact | nothing — but it is achieved by *idempotency*, not by delivery |

For a bank, only the last row matters, and it is a property of your ledger's key design. Which is a good place to say that the ledger already knows this: a double-entry posting keyed on `(payment_id, entry_sequence)` is idempotent for exactly the same reason a `PROCESSED_MESSAGES` table is.

## 7. Ordering, Partitioning and the Key Decision

### 7.1 Ordering is per partition and nothing above it

A log gives you an order *inside* a partition, and a partition is the unit of both ordering and replication — Kafka's design page: "The unit of replication is the topic partition", and the replicated log is a linear sequence with identical offsets on every replica. Across partitions there is no order at all: two events for the same customer written to two different partitions have no relation the consumer can rely on, no matter what the timestamps say. Timestamps are producer clocks and cannot be trusted for ordering across machines; the log's offset is the only order the broker guarantees, and it is per-partition. Azure's style page states the same in one clause: for event streaming, "Events are strictly ordered within a partition and are durable." **The micro-rule.** If two messages must be seen in order, they must share a key, and therefore a partition. Nothing else gives you that, and no amount of consumer-side buffering gives it to you safely (a reordering buffer needs to know the missing message is never coming, which it cannot know). **What the rule forces on the business invariant.** Sharing a key means sharing a partition means sharing a consumer's serial attention means the two facts are *contended*. That is usually exactly right, and it is the point:

| Invariant | Key that must carry it | The consequence accepted |
|---|---|---|
| "Balance never goes negative" | account number | one account's postings are serial; a single account's throughput is one consumer thread |
| "An order is never shipped before payment clears" | order id | order-level parallelism only |
| "Cards are not issued twice for one customer" | customer id | customer-level parallelism |
| "The trade and its confirmation are in the same sequence" | trade/booking id | trade-level parallelism |

If the invariant is "no more than X per *day* per *product*", then the key must be that product-day, and your throughput is one consumer for the whole product. That is the moment to ask whether the invariant is genuinely global: a global limit is a centralised serialisation point whether you write it as a partition key, a database lock, or a counter service. Events do not remove it; they let you choose where it sits.

### 7.2 Hot keys and skew

A key that is too fine gives you no ordering where you needed it. A key that is too coarse gives you one partition doing the work. The arithmetic is simple enough to do at design time, and I do it in section 16 for a Cymbal Bank example: a peak of 25 payments per second distributed over a largest-account share of 1% puts 1.1 events per second on the hottest key — nothing. The same peak with one account at 30% of volume puts 33 events per second on one partition, which is the signal that the invariant should be re-scoped (for example, partition by account *and* something, or split a batch-settlement account into per-batch keys). The numbers are illustrative but the method is not: **measure the largest key's share before you choose the partition count**, and remember that a partition count chosen for average throughput is wrong for a single dominant key. Two skew patterns specific to banking:

- **The settlement or suspense account.** One account receives every counterparty's entries; daily volume concentrates there. Its invariant is a batch total, not an individual order, so the key can be the batch id rather than the account — if you name the invariant correctly first.
- **The month-end or payroll spike.** Skew in time rather than in key. The partition count is fine; the consumer is not provisioned for it, and consumer lag grows monotonically for six hours. That is a capacity decision (section 10's lag SLO) made by knowing the calendar.

### 7.3 Repartitioning is a migration

You cannot change a topic's partition count without changing the key-to-partition mapping, which breaks ordering for every key that moves. Kafka's own position — "the consumer uses partition assignment to ensure that it is the only consumer in the consumer group currently processing each partition" — means the partition count also caps the consumer group's parallelism: "The number of consumers in a share group can exceed the number of partitions in a topic" is stated as a *distinguishing* property of the newer share groups, which confirms by contrast that in ordinary consumer groups the partition count is the ceiling. So a partition-count increase is a migration, not a config change:

1. Create the new topic with the new partition count (and the same schema).
2. Dual-write from the producer, or re-produce from the outbox with a replay marker.
3. Let consumers rebuild projections from both topics, deduping on `event_id`.
4. Cut over reads; keep the old topic for the retention window.
5. Retire the old topic after a documented date.

The cost is a projection rebuild and a period of double event volume — and this is precisely why the **outbox** (section 6.4) is also an operational asset: the facts are re-emittable from your own database, so a repartition, a topic rename, or a "we lost the topic access" incident is a replay from source rather than a data loss.

### 7.4 Retention and compaction as a storage contract

Retention is a contract with your consumers: "the last N days of events are available for you to rebuild from". It is not a storage-cost knob to be tuned to the cheapest setting. Three positions exist:

- **Time/size retention.** The classic log: old records are discarded. Fine for event streams where each record stands alone. The consumer that rebuilds from scratch after a week's downtime gets a truncated history and needs a snapshot instead.
- **Compaction.** "Log compaction ensures that Kafka will always retain at least the last known value for each message key within the log of data for a single topic partition" — and the page is explicit about the trade: "The simple log retention mechanism which throws away old updates will bound space but the log is no longer a way to restore the current state–now restoring from the beginning of the log no longer recreates the current state as old updates may not be captured at all." Compaction is what makes a topic a *changelog* you can rebuild state from, and it comes with **tombstones**: "A message with a key and a null payload will be treated as a delete from the log. Such a record is sometimes referred to as a *tombstone*. This delete marker will cause any prior message with that key to be removed". Note "after a period of time" for the tombstone itself — compaction is eventual, so a tombstone is not an immediate erasure of a consumer's copy (section 13).
- **No expiry, archive only.** The event-sourced case: the log is the record, and the question becomes how long the regulator wants it (section 13).

The third position needs an explicit decision, and it belongs in the event's catalogue entry, not in a broker config file somebody edits on a Friday.

### 7.5 The log as a replay source, and its limits

Replay is the capability that request/response cannot buy at any price: the ability to take a consumer, put its offset back at 03:00 yesterday, and re-run it against the same facts. Uses: a projection rebuilt after a bug ("reprocessing after a bug fix", in Azure's wording), a new consumer backfilled with history, a duplicate-suppressing correction pass, an audit investigation. Its limits, which are the source of the worst incidents in this style:

- **Replay re-emits side effects.** A consumer that sends email will send it again. Side-effecting steps must be *outside* the replayed set, or guarded by the dedupe that makes them idempotent.
- **Replay does not reset other consumers.** Rewinding one consumer group rewinds one group.
- **Replay takes time proportional to history.** Section 16: a month of events at 20k events/s is 31 minutes (illustrative), which is why snapshots exist.
- **Replay against a changed schema is not a replay.** If the event schema has evolved, the old events deserialise under the old schema; whether your current code can consume them depends on the compatibility rule (section 9). This is the strongest practical argument for backward-compatible evolution and for upcasting on read.

## 8. Transactions Across Services: Sagas, Compensation, and the Process Manager

### 8.1 Why 2PC is not available, and what it would cost

microservices.io's Saga page lists the force in four words: "2PC is not an option". The transactional outbox page gives the reasons in full: "The database and/or the message broker might not support 2PC. And even if they do, it's often undesirable to couple the service to both the database and the message broker." For the saga specifically the context is "Database per Service" — each service has its own database, so "the application cannot simply use a local ACID transaction". What 2PC would cost if you could have it, stated so the trade is visible:

| Cost | Where it lands in a bank |
|---|---|
| Locks held across the network for the duration of the slowest participant | a held row lock in the ledger while a notification service is slow |
| A coordinator that is now a single point of failure for all participating services | a new component whose outage stops payments rather than one reporting view |
| Availability becomes the *product* of the participants' availabilities | five 99.9% services give a 99.5% flow |
| Participant support required, and it is often missing at the edges | the card scheme will not join your transaction |
| Failure of the coordinator in the commit phase leaves participants blocked | an operator, a manual script, and an incident |

For a bank, the last two rows are decisive: the participants include systems you do not operate. Compensation is the only mechanism that works when one party is an external payment network that will not roll back on your coordinator's instruction — because "compensation" for that party is a *return payment*, a business transaction, not a rollback.

### 8.2 The saga, and its date

The pattern is from Garcia-Molina and Salem's paper "Sagas" (1987). The bibliographic record I could verify on 29 December 2026 came from the Semantic Scholar API for DOI `10.1145/38713.38742`: title **Sagas**, authors **H. Garcia-Molina** and **K. Salem**, year **1987**, venue **ACM SIGMOD Conference**. The ACM Digital Library page itself refused automated access on this run, so **volume, issue and page numbers are not verified** — see section 17. What I can state from the verified record is the authors, the title, the year and the venue family; the pattern's later popular form as a microservices pattern is Chris Richardson's, on microservices.io. microservices.io's solution wording (read 29 December 2026): "A saga is a reliably coordinated sequence of local transactions. The coordination mechanism, which often uses asynchronous messaging, ensures that the saga finishes: either all steps complete successfully or, if a local transaction fails because it violates a business rule, the changes made by the completed steps are undone by compensating transactions." Note the word "reliably" and note what it does *not* say: it does not say "atomically", and it does not say "isolated". The pattern page's own drawback list is the honest one — "Lack of automatic rollback - a developer must design compensating transactions that explicitly undo changes made earlier in a saga rather than relying on the automatic rollback feature of ACID transactions", and "Lack of isolation (the 'I' in ACID)", where "the lack of isolation means that there's risk that the concurrent execution of multiple sagas and transactions can use data anomalies" and the developer "must typical use countermeasures".

### 8.3 Compensation is semantic, not a rollback

This is the sentence I would put on the wall of a payments architecture review: **a compensation is a new business fact that undoes the effect of an earlier one; it is not the absence of the earlier one.**

| Rollback | Compensation |
|---|---|
| the earlier change never happened | the earlier change happened and is now reversed by a second change |
| invisible in the ledger | a second ledger entry with a reference to the first |
| no audit record needed | the audit record *is* the point |
| restores the previous state exactly | restores the *business* position, which may differ (fees, interest, FX) |
| can be generated mechanically | must be designed, named, and often approved |

Consequences that follow directly, and that catch teams out:

- **The compensating transaction must itself be idempotent** — it can be delivered twice like any other message (section 6.4).
- **The compensated state is not the original state.** A payment that reserved and then released funds is not a payment that never started; the ledger has two entries and the customer's statement has a line. Products must be written to expect the pair.
- **Some effects cannot be compensated.** An email sent, a card authorised at a scheme, a payment instruction sent to a clearing system. For those the saga must either put the step *last* (after everything reversible) or design a forward correction ("reverse the payment" is a product, not a technical undo). This is the argument for ordering saga steps so the irreversible ones come last, and for treating the irreversible step as the commit point.
- **Compensation order is the reverse of execution order**, and that ordering must itself be enforced (section 7's key rule applies to the compensations too).

### 8.4 Choreography, orchestration, and who owns the state

| | Choreography | Orchestration |
|---|---|---|
| Coordination | "each local transaction publishes domain events that trigger local transactions in other services" (microservices.io) | "an orchestrator (object) tells the participants what local transactions to execute" |
| Who knows the flow | nobody, explicitly — Fowler's exact complaint about the notification pattern | the coordinator |
| State of the flow | held implicitly by whoever received the last event | held by the coordinator, persistently |
| Adding a step | a new consumer subscribes; the flow changes invisibly | the coordinator changes; the flow is reviewable |
| Debugging | "where is this payment?" requires correlating several services' logs (section 11) | a query against the coordinator's state |
| Failure mode | an event with no receiver anywhere, silently | the coordinator as bottleneck and reliability concern |
| Compensation | every participant must know what to compensate and when | the coordinator can drive compensation from a known state |

The honest position: choreography is cheaper for flows with two or three steps that are naturally reactive ("when a payment is posted, the notification consumer emails; the reconciliation consumer logs"), and orchestration is cheaper for flows that need to answer "where is it?", need timeouts, or need a defined compensation order. Most banks end up with both: choreography between domains, orchestration inside a domain's process. Azure's phrasing supports treating this as a trade rather than a best practice — the mediator "can become a bottleneck or a reliability concern" is a real cost, not a footnote.

### 8.5 The process manager and its state machine

The process manager is the orchestrator with a persisted state machine. Its design decisions, in order:

1. **What is the state, and where does it live?** One row per saga instance, keyed by the business identifier (`payment_id`), with the current step, the data needed for later steps, and a deadline. Not in memory: the process manager restarts.
2. **What are the transitions?** Explicit, enumerate-able, and driven only by facts (replies or events), never by a timer alone. The timer *triggers a decision*, and the decision is recorded.
3. **What happens on timeout?** A timeout is not a failure; it is "unknown". The correct next step for "unknown" is usually a *query* of the participant ("did you post payment X?") rather than a blind compensation, because a blind compensation against an unknown outcome can double-reverse (see 8.7).
4. **What is the idempotency key for each outbound command?** The saga instance id plus the step name. If the coordinator sends the same command twice, the participant must dedupe.
5. **How is the coordinator itself recovered?** Its database is now the state of many in-flight business transactions; that makes it a tier-0 system, which is a real architectural consequence of choosing orchestration.

Durable-execution runtimes exist to own exactly these five decisions — [temporal_workflow_guide.md](temporal_workflow_guide.md) is the sibling guide for that; the BPM-product lineage is [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §3.9. Build-vs-buy here is a real question, and the build cost is the fifth row above, not the first four.

### 8.6 A money example

A customer payment that must reserve, debit, post to the ledger, and notify. Steps, in the order that puts the irreversible step last:

| # | Step | Service | Local transaction | Compensation |
|---|---|---|---|---|
| 1 | Reserve funds | Payments | `payments` row `RESERVED`; reserve entry | Release reservation |
| 2 | Screen (limits/fraud/AML) | Screening | read-only, no state change | none needed |
| 3 | Debit the customer account | Accounts | balance row updated, debit entry | Credit back (a second entry, referencing the debit) |
| 4 | Post to the ledger | Ledger | `ledger_entry` rows, balanced | Reverse posting (a second balanced pair) |
| 5 | Notify the customer | Notification | none (irreversible side effect) | none — a correction notice |

Read the table as the argument for the ordering: step 5 is irreversible and therefore last; step 2 holds no state and therefore needs no compensation; steps 1, 3 and 4 are each reversible *by a designed transaction*, and each reversal is a business fact with a name (`ReservationReleased`, `DebitReversed`, `PostingReversed`) rather than a `DELETE`.

### 8.7 Failure modes and what each needs

| Failure | What actually happened | What the flow needs |
|---|---|---|
| **Timeout after commit** — the participant committed, the reply was lost | the effect exists; the coordinator believes it may not | a **query** before any compensation ("did you post it?"), not a blind reverse; the participant exposes a lookup by the idempotency key |
| **Duplicate compensation** — the reverse arrives twice | two reversals unless deduped | the compensation carries the same idempotency key discipline as the forward step; the participant's inbox rejects the second |
| **Lost reply / no reply** | indistinguishable from "still running" until a deadline | a deadline, then the query, then a human queue — the three-outcome design: yes / no / unknown, with "unknown" a first-class state rather than an exception |
| **Participant down for a long time** | the flow is blocked, not failed | a per-step deadline and a pause-and-resume, not a failure; alert on the age of in-flight sagas, not on the count |
| **Coordinator crash mid-flow** | the state is lost if it was in memory | durable state before the command is sent; the coordinator's recovery is a replay of its own log |
| **Compensation cannot succeed** (scheme already settled) | the business fact cannot be undone | a forward correction path (a return payment) and a product decision — this is not an engineering fallback |
| **Order inversion** (compensation overtakes forward step) | the event stream is not ordered on that key | section 7's key rule; fail the design review if the compensation and the step are on different keys |

The last row is the one that most often fails in practice and the cheapest to prevent: if the forward command and the compensation for the same saga instance do not share a partition key, no amount of coordinator logic will keep their order, and the coordinator's state machine will see transitions that never happened.

## 9. The Schema Contract: Evolution, Compatibility, and the Registry

### 9.1 The event schema is the API contract

This is the sentence that teams absorb late. In a request/response system, the contract is a URL plus a payload, it is checked at design time, and the consumer can be asked to change. In an event-driven system, the same contract is checked at *runtime*, on every message, by consumers you have never met, some of whom are not deployed yet. Azure's style page names the consequence: "Producers and consumers are deployed independently, so you can't update all of them at the same time. When a producer changes the structure of an event, consumers that don't yet understand the new schema can break. Define a schema versioning strategy early and design consumers to handle event versions that they don't recognize." Design consumers to handle versions they do not recognise. That is a design requirement, not advice: a consumer that throws on an unknown field, or that routes on a closed enum without a default, cannot be deployed before or after a schema change safely. [event_stream_processing_guide.md](event_stream_processing_guide.md) §8.4 names the four compatibility modes; the definitions below are what the vendor's own documentation says, verified this run.

### 9.2 The four compatibility modes, exact meanings

Confluent's Schema Registry documentation (page read 29 December 2026) states them as short bullets:

| Mode | Vendor's definition (quoted) | Who may deploy first | What it permits |
|---|---|---|---|
| **Backward** | "consumers using new schema can read data written with old schema (add optional fields, remove fields)" | consumer, then producer | additive, and removal of fields the old writer could omit |
| **Forward** | "consumers using old schema can read data written with new schema (remove optional fields, add fields)" | producer, then consumer | additive, and removal of fields the old reader does not require |
| **Full** | "both backward and forward compatible (add/remove optional fields only)" | either order, and rolling deployments | strictly additive-with-defaults, symmetric |
| **Transitive** | "compatibility checked against all previous versions, not just the last one" | — | the *check* is against every version, not just the previous; it is a modifier on the other three, not a fourth rule |

And the detail that decides most real debates: "The **default compatibility mode** is BACKWARD." So a topic with no explicit mode gets backward compatibility, which means the safe deployment order is consumer-first. If your release process deploys producers first, the default is wrong for you and you must say so in the topic's catalogue entry — a default that contradicts your deployment order is a latent incident. One sentence on the semantics of "compatible" that the bullets compress: compatibility is a property of *pairs of versions and a direction of reading*, and the direction is which side is old. Transitive changes the set of pairs.

### 9.3 Wire formats

The registry page summarises compatibility rules per format for **Avro**, **Protobuf** and **JSON Schema** — the three the vendor supports — and notes that "the allowed changes are dependent on how fields are originally defined", with the example that deleting a field while staying compatible "requires that the field was either specified as optional or provided a default value in the original version". That is the whole argument in one sentence: **compatibility is not a property of the format alone; it is a property of each field's declaration.** Working rules I use, stated as judgement rather than citation:

- **Avro** — the schema travels with the data (via a schema id in the message); new fields need defaults to read old data; renaming is a breaking change unless you use aliases. Its strength is that the writer's and reader's schemas are both known and the reader's missing/default behaviour is well defined.
- **Protobuf** — field *numbers* are the contract, names are not; unknown fields are preserved by default in most implementations; never reuse a tag number. The strength is that the contract is numeric and stable across renames.
- **JSON Schema** — usually open by default (unknown properties allowed), which is friendly to additive change and hostile to contract discipline; the registry enforces compatibility only if the schema is closed or the mode is strict. Its strength is readability and ubiquity; its weakness is that nothing stops a producer from shipping a new field nobody validated.

Whatever the format, the registry's version identifier must be carried in the message (so the consumer can deserialise without a lookup round-trip per message) — the usual design is a schema id prefix on the payload, resolved from a registry the consumer caches.

### 9.4 The registry's failure mode: a hard dependency you did not budget for

A schema registry is a synchronous, central dependency on the *consumer's deserialisation path*. The failure modes to design against:

- **Registry unavailable at consume time.** If the consumer resolves the schema id by calling the registry on each message, the registry's availability is now the consumer's availability — worse, each consumer's cold start is a fan-out of registry calls. Mitigation: cache schemas by id, and set the cache to survive a registry outage; and note that a *new* schema id will then fail until the registry returns, which is a partial outage, not a full one.
- **Registry unavailable at produce time.** The producer typically needs a subject's latest version to check compatibility. A producer that cannot reach the registry must fail closed (refuse to publish) rather than guess. That converts the registry into a **publish-path dependency**, and the outbox gives you some protection here: the business transaction commits, the outbox retains the event, and the relay publishes when the registry returns. (This is a good argument for the polling relay in 6.4.2 — it can back off.)
- **Schema changes without a registry.** Teams that skip the registry and validate in code have re-invented a worse registry with no audit and no compatibility check. If you genuinely cannot run a registry, then the compatibility rule must be written down and enforced in CI (section 12) and the topic must carry a version in its name or its envelope (section 9.5).
- **Registry as a coupling point.** A registry subject per *event type* is a contract per type; a subject per *topic* couples every type on that topic into one compatibility line. The first is the right shape.

### 9.5 Versioning strategies

Three are named in [event_stream_processing_guide.md](event_stream_processing_guide.md) §8.4 as the standard set: registry versioning, upcasting, dual writing. The design question each answers:

| Strategy | What it does | Cost | When it is the right tool |
|---|---|---|---|
| **Registry versioning** | each schema version is registered; the message carries the id | a central dependency (9.4); consumers must handle multiple versions | the default; additive change only |
| **Upcasting** | old events are transformed to the current schema *on read* | a transform layer you own forever; lossy unless careful; the original stays in the log, so the transform must be deterministic and versioned | breaking changes where the event store is immutable and long-lived (event sourcing, replays) |
| **Dual write** | producer writes the old and new forms during migration | double volume, two consumers to run, a defined end date | a breaking change where you cannot upcast and cannot wait for every consumer |

And the one I would rule out by name, since it is the one that keeps appearing: **topic-per-version** (`payments.posted.v2`). It solves the compatibility problem by making every consumer's subscription a deployment, multiplies topics and retentions, breaks "the stream is the history" (a consumer follows v1 and v2 in two subscriptions with no defined order between them), and does not actually remove the need for a compatibility rule — it just moves it into "what changed between v1 and v2", where nobody checks. Version belongs in the schema and the envelope, not the topic name.

### 9.6 CloudEvents: the envelope, and what it does not do

From `cloudevents.io` and the specification repository (both read 29 December 2026): CloudEvents "is a specification for describing event data in a common way", a "vendor-neutral specification for defining the format of event data"; the 1.0 specification was released **24 October 2019**, 1.0.1 on **10 December 2020**, 1.0.2 on **5 February 2022**, and the specification's `main` branch on the day I read it is headed **"CloudEvents - Version 1.0.3-wip"** — so 1.0.x is the live line and 1.0.3 is in progress at the time of writing. The project was approved as a CNCF "Graduated" project on **25 January 2024**. "All implementations MUST support the JSON format"; the envelope's context attributes are (from the spec) `specversion`, `type`, `source`, `id`, `time`, `subject`, `datacontenttype` and arbitrary extension attributes, with the payload in `data`. What it standardises:

- **A common envelope**: identity (`id`), origin (`source`), kind (`type`), declared spec version, an optional time and subject — so routers, tracing systems and cross-vendor tooling can handle an event without knowing its payload schema.
- **A format for the envelope in JSON**, plus protocol bindings (HTTP, and others maintained separately).
- **An extension convention**, so correlation ids, tenant ids, and causation ids can ride as named attributes rather than as payload fields the consumer must parse.

What it does not do, and what people assume it does:

- **It does not define your `type` catalogue.** `type` is a string; whether `sg.cymbalbank.payments.PaymentPosted` is the right name, whether it is versioned, and who owns it are all yours (sections 5.6 and 14).
- **It does not version your payload.** `specversion` versions the *envelope*, not your data. Your data's schema and compatibility rule are section 9.2.
- **It does not define ordering, delivery, retries, or dedupe.** `id` is an identifier, not a dedupe store.
- **It does not define your envelope's relationship to your registry.** The usual pattern is CloudEvents attributes in headers plus a registry-encoded payload in `data`.
- **It is not a security control.** The spec's own Privacy & Security section says sensitive information "SHOULD NOT be carried or represented in context attributes" (they may be logged and introspected by intermediaries), and that domain event data "SHOULD be encrypted" with the mechanism being "an agreement between producers and consumers and thus outside the scope of this specification". Read that as: the envelope is metadata you must treat as public to the estate.

### 9.7 AsyncAPI as descriptor

AsyncAPI describes the asynchronous surface the way OpenAPI describes a synchronous one: channels, messages, operations, servers, and protocol bindings. Its own documentation (read 29 December 2026) states its purpose: "AsyncAPI is an open source initiative that seeks to improve the current state of Event-Driven Architectures (EDA). Our long-term goal is to make working with EDAs as easy as working with REST APIs." The 3.x specification's own table of contents lists Server, Application, Sender, Receiver, Message, Channel, Protocol and Bindings objects — the vocabulary maps onto the sections of this guide.

On version, precisely what I found on 29 December 2026: both **v3.0.0** and **v3.1.0** specification pages are published on the site, the Reference index's "Up Next" points to **3.1.0**, and the 3.0.0 page's own "Go Back" points to 3.1.0 — so **3.1.0 is the current line as the site presents it**, with 3.0.0 still available; the docs also carry a Migration section for "how to upgrade to newer AsyncAPI versions". I did not find an explicit "latest" badge in the extracted text, so this is an inference from navigation order — flagged in section 17. (2.x is the previous generation; documents written for 2.x do not convert to 3.x by changing a version string, which is the migration section's subject.) What AsyncAPI gives a bank that a schema registry does not: the registry knows *shapes*; AsyncAPI knows *channels, operations and bindings* — who can publish, who is subscribed, what the message looks like, and over what protocol. The two are complements, and a mature estate has both in the same pull request. What it does not give: the runtime compatibility enforcement (registry) or the governance of who may change what (section 14).

### 9.8 Data contracts and the ownership of an event type

A schema is a shape; a **data contract** is a shape plus the promises attached to it. The fields a contract needs, in the event catalogue entry:

| Field | Example | Why |
|---|---|---|
| event type | `PaymentPosted` | the contract's identity |
| owner | Payments team (`payments@`) | "who do I call when this event changes" (section 14) |
| schema and subject | `payments-payment-posted-value`, version 7 | what the registry enforces |
| compatibility mode | BACKWARD (or FULL) | decides deployment order |
| partition key | `account_id` | section 7's invariant |
| retention | 90 days, then archive | the storage contract (7.4) |
| classification | internal / confidential / restricted + PII fields | section 13 |
| SLA | p99 publish-to-consume lag < 2 s | section 10 |
| consumers | enumerated, with the date they subscribed | the migration list when you break it |

The last row is the one nobody maintains and the one you most need. A contract with no consumer list is a contract you cannot change safely, and the list is only trustworthy if it comes from the platform's own subscription inventory rather than from a wiki page.

## 10. The Reliability Machinery and Its SLOs

### 10.1 Retries, and the arithmetic of a retry storm

Retries are how at-least-once delivery becomes delivery; they are also how a single slow dependency becomes an outage. The standard shape — exponential backoff with jitter, a maximum attempt count, and a dead-letter destination — is well known. The parts that are usually wrong:

- **Retry where the failure is, not where the message is.** A consumer whose database is down should not retry the message in-memory 20 times; it should stop consuming and let the partition's lag grow, because the broker is the buffer. (Azure's style page names the mechanism: an event-driven architecture "enhance[s] system performance by eliminating bottlenecks and providing back pressure during high-request volumes".) A consumer whose *message* is bad should fail fast to the DLQ. These are different failures and must not share a policy.
- **Amplification.** If a transient failure rate per attempt is `f`, the attempts per successfully delivered message are `1/(1-f)`. In section 16 the illustrative `f` is 0.6%, giving 1.006 attempts per message — negligible. During a 12-minute outage at peak with immediate retries, the same flow produced 237,600 delivery attempts for 79,200 messages (3 tries each, illustrative). The lesson is not the number; it is that **an outage multiplies the work by the retry count at exactly the moment the dependency is least able to absorb it.** Backoff with jitter plus a maximum attempts budget is what stops the multiplication; a re-queue interval measured in minutes is what stops the storm.
- **Retry storms are synchronous.** If ten consumers all retry at the same interval they re-synchronise on the dependency's recovery; jitter is not a nicety.
- **Retries break ordering.** Azure's error-handling challenge says it plainly about the error-handler processor: resubmitted events "are processed out of sequence." If order matters (section 7), a retry that jumps the queue breaks the invariant — so an ordered consumer must block the partition rather than skip ahead, which means its retry policy is "pause the partition, do not skip the message" and its availability is tied to the dependency's.

### 10.2 DLQs and poison messages

A dead-letter queue is where messages go when processing cannot succeed. Three design points decide whether it helps:

1. **A DLQ is an operational queue, not a graveyard.** It needs an owner, an alert on depth and age, a triage runbook, and a redrive path that is idempotent (the redrive re-delivers; the consumer dedupes). A DLQ nobody looks at is a silent data-loss mechanism with better PR.
2. **Poison and outage look alike and must be distinguished.** A malformed message fails deterministically; a dependency outage fails for everyone at once. Test: does the failure rate jump across all messages, or only for one class of payload? If you cannot tell from your metrics, you will redrive an outage into a poison message queue or quarantine a schema bug.
3. **The DLQ message must carry its context** — original topic, partition, offset, headers, the error, the attempt count, the consumer's version. Without the offset, the redrive cannot be reasoned about; without the headers, the trace is gone (section 11).

Illustrative sizing from section 16: at a 0.05% permanent-failure rate on 37.4M events per month, the DLQ takes ~18,700 events a month, ~26 an hour at steady state — and a 12-minute consumer outage at peak can put 79,200 into the "failed" path in a quarter of an hour. Your alerting has to be scaled for the second number, not the first.

### 10.3 Back-pressure and consumer lag as the new queue depth

In a request/response estate the health question is "what is the latency and error rate of this endpoint?". In an event-driven estate the equivalent question is "**how far behind is this consumer, and is it catching up?**" Consumer lag — the difference between the partition's head offset and the group's committed offset — is the queue depth of this architecture, and it has three properties worth internalising:

- **Lag is *per partition per group*.** An average across a topic hides the one partition that is stuck. Alert on max-per-partition and on the *rate of change*, not on the mean.
- **Lag can be *intentional*.** A batch consumer that runs hourly should have an hour of lag by design. SLOs must state the intended access pattern, or every batch consumer pages someone.
- **Lag is not the only backlog.** The outbox is a backlog before the broker (outbox depth), a DLQ is a backlog beside the broker, and each consumer's own retry queue is a backlog inside it. "Lag is zero" with an outbox at 400,000 rows is an incident.

Back-pressure in this style is mostly an *admission* decision: if a consumer cannot keep up, it stops committing, its lag grows, and the broker retains (retention permitting). The thing that must not happen is the consumer continuing to commit offsets past work it did not finish — which is exactly the at-most-once failure of section 6.1.

### 10.4 Timeouts, and the difference between slow and lost

Every wait needs a deadline; the deadline is what converts "unknown" into an actionable state. The discipline:

| Wait | Deadline on | On expiry |
|---|---|---|
| consumer processing one message | the message's visibility/lease timeout | release the message; another consumer picks it up (and the dedupe absorbs the duplicate) |
| producer publishing | a send timeout, with retries | the event stays in the outbox; the relay retries (6.4.2) |
| saga step | a per-step deadline | query the participant, then compensate or escalate (8.7) |
| replica acknowledgment | the producer's `acks` and timeout settings | the broker is telling you about durability, not latency — read the reply, do not just retry |

The Kafka design page's own framing of the producer's trade is worth keeping: "if the producer specifies that it wants to wait on the message being committed, this can take on the order of 10 ms. However the producer can also specify that it wants to perform the send completely asynchronously or that it wants to wait only until the leader (but not necessarily the followers) have the message." That is a durability decision wearing a latency costume; it belongs next to the SLO, not in a config file.

### 10.5 Publishable SLOs for an event-driven service

These are the SLO shapes I would insist on before a service is allowed to publish. The targets are illustrative; the *shape* is the proposal.

| SLI | Definition | Illustrative SLO | Why it is the right SLI |
|---|---|---|---|
| **Outbox lag** | age of the oldest unpublished outbox row | p99 < 2 s, and no row older than 15 min | the producer's own promise-keeping; catches relay stalls before consumers notice |
| **Outbox depth** | count of unpublished rows | < 5,000 (alert), < 1% of daily volume | a depth alarm catches a relay that is alive but not publishing |
| **Consumer lag** | head offset − committed offset, per partition | p99 < 60 s of event time (operational consumers); hourly for batch | the consumer's freshness promise; max-per-partition, not mean |
| **Processing latency** | event time → effect committed | p99 < 2 s | the business's promise; the one to put in the catalogue |
| **DLQ arrival rate** | messages per hour entering the DLQ | < 0.01% of volume, with a hard cap | the reliability signal that no other SLI shows |
| **DLQ age** | age of the oldest un-triaged DLQ message | < 4 h to triage | turns the DLQ into an operational queue rather than a bin |
| **In-flight saga age** | age of the oldest non-terminal saga | < 5 min (p99) | the only signal that a saga is stuck rather than slow |

Two properties matter more than the numbers. First, **each of these SLIs is a business statement**, and should be written that way in the contract: outbox lag is "the bank's promise that a posted payment generates its event in under two seconds", not "Kafka healthy". Second, **lag SLOs must be stated in event time and wall-clock terms** and the difference matters at month-end when volume doubles: 60,000 messages of lag at 100/s is ten minutes, at 1,000/s it is a minute.

### 10.6 The operational console of an event-driven estate

The console has five panels, and an estate without them is not operated — it is watched:

1. **Per-topic throughput and lag**, per consumer group, max-per-partition, with the backlog trend.
2. **Outbox health**, per service: depth, lag, relay instance count, last publish time.
3. **DLQ**, per consumer: depth, age, oldest message's id, triage state.
4. **Replay/rebuild jobs**: which consumer group is being rewound, to what offset, how far along, what the ETA is. Rebuilds are planned incidents and need to be visible as such to everyone who can see the console.
5. **Saga inventory**: states per step, in-flight count, oldest age, compensation count.

Two further entries belong on the console and are not metrics: **the date of the last successful replay test** (section 12) and **the date someone last exercised the DLQ redrive path**. Both are the difference between a capability and a claim.

## 11. Observability and Debugging in an Async World

### 11.1 There is no call stack

Azure's challenge is stated better than I can improve on: "In synchronous architectures, you can trace a request through a call stack. In event-driven architectures, a single business transaction can span multiple producers, channels, and consumers that run independently and asynchronously. When something fails or behaves unexpectedly, determining which component misbehaved and why is harder because there's no shared call context." And its remedy is the one this section is about: "include a correlation ID in every event so that all downstream consumers and logging systems can connect related operations into a single trace. Plan for this instrumentation from the start of the design, because retrofitting observability into a decoupled system is substantially more difficult than building it in." The mechanism that replaces the call stack is two identifiers and one graph:

- **`correlation_id`** — constant across the whole business transaction. Every event, every log line, every downstream effect carries it. It is created once, at the edge, from the business identifier where one exists (`payment_id` is a better correlation id than a UUID, because the customer can quote it to a call centre).
- **`causation_id`** — the `event_id` of the message that caused this one. One correlation id, many causation edges, forming a DAG.
- **`trace_id` / `span_id`** — the technical trace, per section 11.2. It is *not* the same thing as the correlation id and should not be conflated: a trace can be sampled and dropped; the correlation id must not be.

### 11.2 W3C Trace Context, and the broker gap

The [W3C Trace Context specification](https://www.w3.org/TR/trace-context/) is, as read on 29 December 2026, a **W3C Recommendation dated 23 November 2021**, editors Sergey Kanzhelev (Microsoft), Morgan McLean (Google), Alois Reitbauer (Dynatrace), Bogdan Drutu (Google), Nik Molnar (Microsoft) and Yuri Shkuro (Invited Expert); the page notes errata exist and that it "includes editorial updates since the 6 February 2020 W3C Recommendation". Its abstract defines it as standard **HTTP headers** and a value format "to propagate context information that enables distributed tracing scenarios", standardising "how context information is sent and modified between services". Two things follow, and both matter operationally:

1. **The standard propagates over HTTP.** Carrying `traceparent`/`tracestate` through a broker is a matter of putting those values into message headers and having the consumer continue the trace. That is usually described as a protocol binding or a convention rather than as part of the Level 1 specification; I could not read the protocols registry page on this run (it failed to fetch — section 17), so I will not claim which non-HTTP bindings are registered.
2. **The trace cannot be the audit trail.** It is sampled, it expires with your observability retention (days, not years), and it is owned by the platform team while the audit trail is owned by compliance. Section 11.5 is the separation.

The design instruction, in one line: **put the CloudEvents context attributes and the trace context in the same place** — the message headers — and have the consumer copy them into its own log context before doing anything. Then the outbox row's `headers` column (6.4.1) is what makes the span continuous *before* the broker is involved.

### 11.3 The span chain you should be able to draw

For a payment, the spans that should form one trace:

```
HTTP request                (edge, trace_id created, correlation_id = payment_id)
 └─ payment handler         (validate, begin tx) → outbox insert (event_id) → commit
[transaction commits — trace ends here if the request returns]
relay                       (new span, parent = traceparent from the outbox headers)
 └─ publish to topic        [broker: no span; offsets give position]
consumer: ledger            (new span, parent = traceparent header)
 └─ dedupe insert + posting (one tx) → outbox insert → relay → notification consumer
```

Three practical points that this drawing makes visible and most implementations get wrong:

- **The outbox insert happens after the trace context is captured and before the transaction commits** — so the traceparent is durable with the event, and the chain does not depend on the process staying alive (it does not; the relay may be a different process, days later).
- **The chain is broken at the broker unless the relay copies the traceparent into the message headers.** A consumer cannot invent the parent context.
- **A single trace will span processes that were never alive at the same time.** Trace UIs handle this; the mental model of "a request" does not, which is why reviewers misread traces of async flows as "the consumer ran after the HTTP response, so it's not part of the request" — it is, and the correlation id says so.

### 11.4 The business event ledger: "where is my payment?" in one query

The single most valuable observability artefact in an event-driven bank is not a trace; it is a **business event ledger**: an append-only table of every business event emitted in the flow, keyed by the business identifier, with `event_type`, `occurred_at`, `correlation_id`, `causation_id`, the producing service, and the resulting state. It is deliberately *not* a technical log — no stack traces, no debug, no sampling — and it is written by the producer as part of the same discipline as the outbox (in practice, it is often the outbox, or an alias of it, with a different retention). Its three uses:

1. **The one-query answer.** "Where is payment 8812?" is `SELECT * FROM business_event_ledger WHERE business_id = '8812' ORDER BY occurred_at`. In a synchronous estate this question is answered by the request log; in an async estate it would otherwise be answered by correlating five services' logs, i.e. by a person with three browser tabs and a bad afternoon.
2. **The causal graph, human-readable.** Because `causation_id` is in the ledger, the answer includes *why* each step happened: this event caused that one, which caused that one. In an incident review this replaces the guesswork of "what triggered the retry?".
3. **The debugging artefact for schema and replay problems.** "Which version of the schema produced this event, and with which fields?" is a query, not an archaeology project, if the ledger records the schema id or the producing service version.

The design principle: **the ledger is written at the producer, not reconstructed from the broker.** A broker's retention window is not an audit window (section 13), and a topic's messages do not carry business state.

### 11.5 Technical trace versus business audit trail

| | Technical trace | Business event ledger / audit trail |
|---|---|---|
| Question | why was this slow / why did this fail | what happened to this payment, in what order, and to whose instruction |
| Sampling | usually sampled | never sampled; every event |
| Retention | days to weeks | the regulated record-keeping period |
| Owner | platform / SRE | compliance / the business |
| Granularity | spans, timings, errors | business facts and their application |
| Failure story | acceptable to lose | must not silently lose — this is where the outbox and the inbox earn their place |

A regulated institution needs both, and the common failure is treating the trace as if it were the audit trail because it is already there. The audit trail answers "did the bank post this payment, when, and on whose authority" — a question with a retention period measured in years and a regulator behind it. The trace answers "why did it take 4 seconds". Confusing them is a compliance finding waiting to be written up.

### 11.6 The event catalogue as a debugging artefact

The catalogue entry (9.8) is not only governance; during an incident it is the fastest way to answer "is this event supposed to be arriving?" — owner, schema, partition key, retention, consumers, SLA. The operative part is the **consumer list**: "who is supposed to react to this?" is the question that ends an incident, and a catalogue that cannot answer it (or whose answer is stale because the list was maintained by hand) is a wiki page. Section 14 argues that the catalogue must be generated from the platform's subscription state for exactly this reason: the same artefact serves governance, debugging, and the migration list of a schema change.

## 12. Testing Event-Driven Systems

### 12.1 The anti-pattern: testing the broker

The tempting test is the one that asserts the framework works — publish, consume, assert the message arrived — against an embedded broker. It passes in every environment, proves nothing about your code, and gives false confidence in the one thing you did not test (the broker's behaviour under your load, with your schema, which is the vendor's job and the platform's test). The behaviour to test is **the handler's effect and its contract obligations**, and the broker is a fixture.

### 12.2 The asymmetric test pyramid

In a synchronous system the pyramid is unit → integration → end-to-end on one call chain. Event-driven systems need a wider middle, because the interesting failures are at the boundaries:

| Layer | What it asserts | Where it runs |
|---|---|---|
| **Handler unit tests** | given this event, this state → this effect; every branch including the duplicate branch | in-process, no broker |
| **Idempotency tests** | the same event twice produces one effect | in-process with a real database (or a real transaction semantics) |
| **Contract tests** | the producer's actual serialised bytes satisfy the consumer's schema; both directions if forward-compatible | CI, no broker |
| **Schema compatibility check** | the new schema against all previous versions (transitive) fails the build | CI, registry or compatibility checker |
| **Consumer integration** | real DB + real broker semantics (offset commit, redelivery) | Testcontainers or a shared cluster |
| **Replay test** | rewind a group and re-run against a recorded event log; assert converged state | CI nightly, with a real broker |
| **Chaos / failure injection** | kill a consumer mid-batch; assert redelivery and no duplicate effect | scheduled, on a non-prod cluster |
| **Saga / process tests** | timeout → query → compensate; duplicate compensation; lost reply | in-process state machine + simulated clock |
| **End-to-end** | the business outcome only ("payment 8812 ends posted") | staging, few, slow |

The middle three rows are the ones a team new to this style omits, and they are the ones that hurt: contract tests catch the change that compiles and breaks a consumer; the compatibility check catches the change that would have broken a consumer *next week*; the replay test catches the consumer that cannot rebuild from history, which you find out otherwise during an incident.

### 12.3 Consumer-driven contracts

A consumer-driven contract (the pattern popularised by Pact, which I name as a tool rather than a citation) has the consumer declare what it expects and the producer verify it. In an event-driven estate the direction is worth thinking about carefully:

- For an **event-carried-state-transfer** contract, consumer-driven contracts are appropriate: consumers really do depend on fields.
- For an **event-notification** contract, they are usually wrong: they couple the producer to fields the consumer happens to read, and they produce false failures the day a consumer stops caring. The right assertion there is structural (the envelope is valid, the identifier is present, the payload is opaque).
- For **schema-registry-managed** contracts, the registry's compatibility check is the contract enforcement, and the consumer-driven test adds the *consumer's own* parse test — "our handler can deserialise every schema version currently in the registry", which is a schema-registry-driven test rather than a peer-negotiated one.

### 12.4 In-memory broker versus Testcontainers

| | In-memory broker | Testcontainers / real broker |
|---|---|---|
| Speed | milliseconds | tens of seconds per container |
| What it proves | your handler and serialisation | the semantics you actually depend on: partition assignment, offset commit order, redelivery, ordering on a key |
| Fidelity risk | the fixture's delivery semantics are not the platform's — an embedded broker that delivers once and in order will hide exactly the bugs of section 6 | resource cost, flakiness if not managed |
| Right use | the handler unit and idempotency layers | the consumer integration layer, and any test whose name contains "duplicate", "retry", "order", or "lag" |

The rule I use: **if the test's name is about the message, a fixture is fine; if it is about the delivery, it must be a real broker.** A test named `duplicate_delivery_is_harmless` running against an in-memory broker that never duplicates is a test that asserts its own fixture.

### 12.5 Deterministic time, scheduled events, and the clock

Anything that waits needs a clock you control, or the test is a sleep race. The design consequences, which must be decided before the first test:

- **Deadlines and timeouts take an injectable clock.** A saga's "query the participant after 30 seconds" must be testable in milliseconds.
- **Scheduled/timer-driven events** (a nightly reconciliation, a "payment overdue" fact) must be emitted by a component whose clock can be moved; a test that cannot move the clock will either sleep or be deleted.
- **`occurred_at` versus `published_at` are different timestamps and both are testable.** The event's time is a business fact (11.4); the publication time is a platform fact (10.5's outbox lag). Conflating them makes lag unmeasurable and replay non-deterministic.
- **Time in a replay** is the classic bug: the consumer computes "is this overdue?" against `now()` rather than the event's time, and the replay produces different answers than the original run. For replayable consumers, all business-time decisions use the event's timestamp.

### 12.6 The replay test — the one most estates lack

A replay test does what it sounds like: take a recorded event log (a real one, anonymised, from a known-good day), point a fresh consumer at it from offset zero, and assert the resulting state equals the state of the production consumer, and that the run time is within a budget. It is the only test that proves:

- the consumer can rebuild (which is the promise of every CQRS projection in section 4.4);
- the schema evolution story is real — the recorded log contains every schema version in the retention window, and the current code must read them all;
- the dedupe is genuinely idempotent (the same events produce the same state, byte for byte, or at least key for key);
- the replay cost is known before the incident (section 16 computes an illustrative 31 minutes for a month at 20k events/s).

If the estate has no replay test, then "we can always rebuild the projection" is a belief, not a capability. The date of the last successful replay test belongs on the operational console (10.6).

### 12.7 The chaos test that matters most

Kill a consumer mid-batch, with the transaction open, at the moment it has committed some of its work. Then assert: the messages are redelivered (not lost), the effects are not duplicated, and the lag recovers within the SLO. That single test exercises the offset-commit discipline (6.1), the inbox (6.4.4), and the redelivery policy (10.1) simultaneously — and it is the failure the architecture was chosen to survive. Runs of it also tell you the *recovery time*, which is a number worth putting in the contract next to the SLI. Two more worth scheduling: kill a relay mid-outbox-drain (assert the outbox is not skipped and the broker receives at-least-once); and cut the schema registry (assert the consumer survives on cache, and the producer fails closed rather than publishing something invalid).

## 13. Security, PII and Compliance in Streams

### 13.1 An event carries its data forever

The defining difficulty of this section is one sentence: **in a request/response system a payload is forgotten when the connection closes; in an event-driven system the payload is retained, replicated, and replayed.** A field that leaks into a topic is in the broker's log for the retention period, in every replica, in every consumer's projection, in every backup, and in every downstream copy — including the ones nobody enumerated. Azure's "assume breach" framing is the right lens: "A request is only visible to the request-handling component. But events are often visible to multiple components in a workload, even if those components don't consume them or aren't meant to consume them. To operate with an 'assume breach' mindset, be mindful of what information you include in events to prevent unintended information exposure."

### 13.2 Retention versus erasure

A data-protection erasure obligation and an append-only log are in direct tension. The mechanical options, and their honest limits:

| Mechanism | How it works | What it does not do |
|---|---|---|
| **Time-based retention** | records older than N days are deleted by the broker | nothing for a subject who asks today about a record from yesterday |
| **Compaction with a tombstone** | "A message with a key and a null payload will be treated as a delete from the log", and the marker "will cause any prior message with that key to be removed" — after which the tombstone itself is "cleaned out of the log after a period of time" (Kafka docs, read 29 December 2026) | removes the *topic's* history of that key, eventually, and nothing else: consumers' projections, derived topics, warehouses and backups are untouched |
| **Crypto-shredding** | payloads are encrypted per data subject; erasure is destruction of that subject's key | any copy already decrypted elsewhere persists; the ciphertexts remain in the log until retention expires; key management becomes a compliance-critical system |
| **Do not put it in the event** | identical data stays in the system of record, which has its own erasure process | nothing — and this is the only mechanism that scales |

The conclusion this table forces is that **erasure has to be designed at the contract, not at the log.** The event carries a token (a customer reference, an account reference) rather than the identifying value; the identifying value lives in the system of record where erasure is an established process. If a downstream consumer genuinely needs the name, it resolves it through the system of record, which is then accountable for the access. Crypto-shredding is the fallback for the cases where the payload genuinely must carry the data — it is a real technique, not a paper one, but it converts key management into a tier-0 compliance dependency, and it should be a deliberate decision recorded in the contract.

### 13.3 PII minimisation at the contract

The classification belongs in the contract (9.8) and the rule is simple: **the integration event carries the minimum data the consumers' stated purpose requires, and the classification is a property of the field, not the topic.** Practical measures, in order of preference:

1. **Don't carry it.** The most effective control. Ask for the consumer's purpose; if the answer is "we might want it", the field stays in the system of record.
2. **Tokenise.** `customer_ref` (opaque, mapped in the system of record) instead of NRIC, passport, name, address, phone. Tokens are joinable inside the estate and meaningless outside it, and they survive an erasure request because the mapping does.
3. **Truncate or bucket where the use allows.** A masked card number (last four) where the use is display; a postcode sector where the use is risk.
4. **Encrypt the payload** (crypto-shredding, 13.2) — the last resort, with the key-management cost.
5. **Envelope discipline.** The CloudEvents spec's own position: sensitive information "SHOULD NOT be carried or represented in context attributes" because "CloudEvent producers, consumers, and intermediaries MAY introspect and log context attributes", and domain data "SHOULD be encrypted" with the mechanism left to producers and consumers. So the `subject`, `type`, and extension attributes are, by design, the *less* confidential part of the message — or they should be.

### 13.4 Access control: what topic-level grants can and cannot do

Topic-level authorisation (ACL/RBAC per principal and topic) is necessary and insufficient:

| Can | Cannot |
|---|---|
| decide which services may read a topic | distinguish fields within a topic — a consumer entitled to the topic sees every field on it |
| decide which services may publish | revoke a message already consumed |
| be enforced per consumer group | prevent inference: a `PaymentFailed` stream tells you about a customer even with no fields |
| be audited (who has access) | tell you who actually read what, unless you log consumption itself |

Field-level separation therefore requires either separate topics (a `payments.posted.restricted` topic with the sensitive projection, granted to fewer principals) or encryption at the field (13.2). In a bank this becomes concrete very quickly: the ordinary `PaymentPosted` stream is broadly readable inside the payments domain; the stream that carries remittance free-text (which customers fill with anything, including family details) is a restricted topic with a named principal list. **The topic name is metadata.** `payments.privatebank.highvalue.failed` tells anyone who can list topics — and anyone who can read a broker's logs, metrics or error messages — the existence of a private-banking high-value failure class. Names should describe the event, not the segment, the customer tier, or the internal org: `PaymentPosted`, not `pb.hv.posted`. This costs nothing and is routinely violated.

### 13.5 What the log gives as audit, and what it does not

| The log gives | The log does not give |
|---|---|
| a complete, ordered, immutable-by-convention record of what was published | admissibility guarantees: authorisation is a platform configuration, not an evidentiary property |
| replay, so the record can be tested against the code | proof of non-tampering: an administrator with broker access can delete or rewrite; retention is a config value |
| the evidence for a technical reconstruction | a record of *business authority* — who approved, on whose instruction, under what mandate |
| the fact of publication | who read it (unless consumption is itself logged, which the broker's offsets can support but rarely does per-subject) |

The audit trail of section 11.5 is the answer to the right-hand column: it is written by the producer and the consumer as a business record, retained on the compliance calendar, and it is the thing a regulator reads. The log is evidence that supports it, not a substitute for it.

### 13.6 The obligations that bite in a Singapore bank

Three, and they are not optional for a design review (the repository's compliance material is in [data/data_compliance_frameworks.md](data/data_compliance_frameworks.md) and [data_governance_guide.md](data_governance_guide.md); the jurisdiction's supervisory material is in [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) — I cross-reference rather than re-teach):

- **Record keeping.** A regulated firm must be able to produce the record of a transaction on request, for a retention period set by the regime. A broker retention of 7 or 14 days is not a record-keeping solution. The archive of the event log (or of the business event ledger) becomes a designated record with its own retention, integrity and retrieval story — and "we have it in Kafka" is not that story.
- **Data residency.** Where the data may be stored and processed is a jurisdictional question. A multi-region or cloud-managed broker replicates by default; replication is a cross-border transfer unless the replication is confined. This is a broker-topology decision made with the compliance function, not a Kafka config item — [kafka_virtualization_guide.md](kafka_virtualization_guide.md) and [kafka_alternatives_guide.md](kafka_alternatives_guide.md) are the places to compare deployment shapes.
- **Erasure against immutability.** The tension of 13.2 in its hardest form: the record must be kept, and the personal data must be erasable. The resolution in practice is to architect the log so the *regulatory record* and the *personal data* are separable — a record that identifies the transaction and the token, and a system of record that holds the identity and can delete it — and to write that down as a design principle rather than discovering it during a rights request.

One more, which is not a regulation but is treated as one inside banks: **card data**. If a topic can carry a PAN it is in scope for the card-data standard's segmentation rules, and the cheapest answer is that no topic carries a PAN — a token does. That is a contract rule (13.3), enforceable in CI with a payload field scan.

## 14. The Organisational Side

### 14.1 Conway's law, and events as team boundaries

Fowler's bliki page on Conway's Law (read 29 December 2026, dated **20 October 2022**) quotes the law's author directly: "Any organization that designs a system (defined broadly) will produce a design whose structure is a copy of the organization's communication structure." The bliki's footnote points to Melvin Conway's 1968 article, "How Do Committees Invent?", published in *Datamation* (the original at `melconway.com` did not resolve for me on this run — the 404 is noted in section 17, so my date for the article is the one Fowler's footnote states). Fowler's own gloss: the law is "powerful enough that you're doomed to defeat if you try to fight it", and the page also names the "inverse Conway maneuver" (term coined by Jonny LeRoy and Matt Simons, in a December 2010 *Cutter IT Journal* article, per his footnote). Applied here: **an event stream is a communications channel between teams, and the way your streams are drawn will reproduce your org chart.** If the "payments" event is emitted by a team that owns the payment API and consumed by a team that owns the ledger, and the two teams report to different people with a shared release calendar, the stream will be governed like a point-to-point integration — a ticket, a meeting, a coordinated release. The technical decoupling is only as real as the organisational decoupling behind it. This is the strongest argument for aligning a stream's ownership with the team that owns the invariant, and the strongest argument against a "central events team" that owns all streams: it makes every stream a cross-team dependency, which is the thing the architecture was bought to avoid.

### 14.2 Who owns what

| Artefact | Owner | Not the owner |
|---|---|---|
| the event type's name, schema, compatibility mode, key, retention | the producing team (the domain that owns the fact) | the platform team; the consuming team |
| subscriptions, offsets, lag, dedupe, projections | the consuming team | the producer |
| broker, registry, ACL provisioning, quotas, replay tooling, console | the platform team | the domains |
| the catalogue's correctness (the entry exists, the fields are filled) | the producing team | the platform team (which provides the mechanism) |
| a schema change's migration plan and its consumer list | the producer, with the consumers named | — |

The two rules that make this work: **the producer owns the contract and cannot change it without telling the consumers it knows about**, and **the consumer owns its subscription and cannot ask the producer to change the contract to suit it without a conversation.** Both halves are needed; a producer-owned contract with no consumer list is as broken as a consumer-driven contract where every consumer can demand fields (section 12.3).

### 14.3 Internal versus external streams

A stream consumed only inside the estate is an internal contract: internal names, internal tokens, internal SLAs, and a change process that is a pull request and a notification. A stream consumed by a partner, a regulator, a group entity or a customer is a **product**, with the consequences that follow: a published version and a deprecation policy, no internal field names or internal identifiers, an authenticated endpoint with per-consumer credentials, a documented availability and latency commitment, and a commercial conversation about volume and retention. The cheapest mistake in this area is to promote an internal topic to external status by granting an ACL — the ACL is the easy part; the contract promotion is the work.

### 14.4 The event catalogue as an org chart of data

If the catalogue lists each event type with its owner, its consumers and its SLA (9.8), it becomes the most accurate org chart the firm has of its data flows — more accurate than the architecture diagram, which is a drawing, and more accurate than the team chart, which does not say who reads what. Two governance consequences:

- **Naming is a governance artefact, not a style guide.** A naming convention (`<domain>.<aggregate>.<PastTenseFact>`) that is enforced in CI, plus a registry subject naming convention, plus an owner field, is what makes the catalogue searchable and the consumers findable. Section 5.6's table is the rule set; the CI check is the enforcement.
- **"Who do I call when this event changes?"** must have a single answer per event type, and the answer must be a rota, not a team name. A team name in the owner field of a catalogue entry is a ticket that will be reassigned twice before anyone replies.

### 14.5 Event storming, and a vendor flag

EventStorming is a workshop format for exactly the problem this guide's section 5 describes: finding the facts, naming them in the past tense, and discovering where the boundaries are. Its own site (read 29 December 2026) describes it as "a flexible workshop format for collaborative exploration of complex business domains", with four named styles — Improve, Envision, Explore, Design — and claims it can be used "to design clean and maintainable Event-Driven software, to support rapidly evolving businesses". **Flag: this is one-vendor territory.** The method is associated with its originator, Alberto Brandolini (the site advertises his master classes and facilitation services), and the site is also the commercial front for that facilitation and training. That does not make the method wrong — a workshop format that produces past-tense facts and explicit boundaries is worth a day of a payments team's time — but the citation should be understood as the method's home page rather than as an independent evaluation, and a firm adopting it should treat the certification and the facilitation as a separate purchasing decision from the method itself. I found no independent adoption evidence in this pass.

### 14.6 Governance of the registry and the naming

The minimum viable governance, stated as a policy a review board can approve in one sitting:

1. **Every topic has an owning team, declared at creation.** No owner, no topic. The platform team should refuse to provision without it.
2. **Every event type has a registry subject, a compatibility mode and a classification.** The mode is explicit when it differs from the default (BACKWARD), because the default assumes consumer-first deploys.
3. **Names are enforced in CI**, both the event type (`PaymentPosted`) and the subject (`payments-payment-posted-value`), against section 5.6.
4. **A new event type requires a stated consumer or a stated reason to exist.** Events with no consumer are permitted — a fact may be published for the future — but "no consumer and no reason" is how topics proliferate.
5. **Deprecation is dated.** An event type or a field is deprecated with a date and a named replacement, and the date is in the catalogue; otherwise old versions are live forever.
6. **The consumer list is generated, not written.** It comes from the platform's subscription inventory; a hand-maintained list is wrong within a quarter.

## 15. When NOT to Event-Driven, and the Case Against the Thesis

This section is written to be as strong as I can make it. The thesis of this guide is that EDA is a trade, and a trade is only defensible if the other side is stated at its best. I am not going to hedge the objection and then knock it down; I am going to state it as its best advocate would.

### 15.1 The case against, at full strength

**A transaction in a database is a wonderful thing.** It is atomic, isolated and durable, and it has been the correct answer to "move money from A to B" for forty years. It gives you all-or-nothing without a single compensating transaction, a rollback that actually rolls back, a consistent read at any instant, and a failure mode that is a single error message. An event-driven design asks you to give up atomicity, give up isolation, and re-acquire both by hand, in application code, one saga at a time. The compensation you write is a business transaction with its own failure modes, its own audit trail and its own customer-visible artefact — and you will write one for every step of every flow. A bank that has spent decades getting its ledger right is being invited to move the ledger's guarantees from the database into its application code, which is exactly the layer where it has the least confidence.

**The batch file is still the best tool for most of banking work.** Consider what end-of-day actually needs: a cut-off time that everyone agrees on, a complete set of the day's items (a file is closed — it has a beginning and an end and a control total), a deterministic rerun (the same file produces the same result, which is a legal requirement in some contexts and an operational comfort in all of them), and a reconciliation that either balances to the cent or does not. Batch files and a nightly database transaction deliver all four with a technology stack that has been stable for decades. Eventual consistency delivers *none* of the four: it delivers a continuous, uncertain present in which the total is still moving. For interest accrual, card settlement, regulatory reporting, fee billing, standing-order processing, statement generation and the entire accounting close, the batch file with a control total is not a legacy compromise — it is the correct instrument. The event-driven estate has to rebuild the control total, the cut-off and the rerun by hand, and then explain to the auditor why "the number may still change" is now a normal state.

**Eventual consistency is a product decision, not an architecture decision.** When a customer asks "did my payment go through?", the answer they want is yes or no. An event-driven design answers "we accepted it"; the debit may be a second away, the notification may be a minute away, the statement may be tomorrow. In a product where the customer's mental model is "money moved", the architecture's honest answer is a *smaller* promise than the customer's question. Sometimes that is fine (the app shows "processing", the customer waits, the ledger settles in 300 ms) and sometimes it is a queue of complaints about a balance that "went backwards", a payment that "shows twice", or a limit that "did not apply". Every one of those complaints is a projection lag or a duplicate that the request/response design could not have produced, because it could not have been half-applied.

**The debugging cost is real and it is permanent.** Section 11 is careful and correct, and read it again as a cost estimate: correlation ids, causation ids, trace context carried through brokers by hand, a business event ledger, a console with five panels, the catalogue as an incident tool, and a replay test you must keep passing. None of that is needed for `BEGIN; ... COMMIT;`. In a synchronous system the stack trace tells you what happened; in this one you consult a graph you built, in a system you also built, and you hope the sampled trace was sampled. When an incident crosses three services — and it will — the mean time to identify is measured in hours on a good day, and the on-call engineer needs a skill set that is not the same as the one the estate has.

**The operational headcount is a real line item.** A broker cluster, a schema registry, a relay fleet, the console, the replay tooling, the DLQ triage rota, the consumer lag SLOs, the chaos tests, the upgrade path, the capacity model for partition counts and hot keys: it is a platform, and platforms need people. Section 16 puts an illustrative number on it — 1.2 FTE of platform labour against the same flow's synchronous alternative at 0.3 FTE — and that number is the one that decides most business cases. The alternative is not free either, but it is *cheaper*, and pretending otherwise is how architecture proposals lose their credibility with a CFO.

**A broker nobody needs is a cost and a risk, not an option.** A three-broker cluster with replication is a system with its own patching cadence, its own CVEs, its own certificate rotation, its own version upgrades, its own capacity incidents, its own backup and restore story, and its own access review. In a two-service estate that satisfies no decoupling objective at all: the producer knows the consumer, there is one of them, and the messages are commands. The honest name for that design is a queue, and the honest implementation is a queue — smaller, cheaper, and with a delivery model the team already understands.

**The vendor story is not a reason.** "Event-driven" is a sales category. Every broker vendor will describe your estate as event-driven the moment you have a topic; every conference talk that says "we are event-driven" is describing the two flows that worked and not the four that were quietly returned to REST. The hype has a specific and damaging effect: it makes the topology decision (section 4) look like a maturity question rather than a trade, so teams adopt event sourcing and CQRS as aspirations rather than as instruments, and end up with Fowler's project manager: "event sourcing had been a disaster — any change took twice the work to update both the read and write models", which he diagnoses as a conflation of event sourcing with CQRS. Hype produces conflated designs, and conflated designs produce exactly the failures that then get blamed on the pattern.

**The distributed monolith is the most likely outcome.** Take a synchronous chain of five services, replace the calls with events, keep one consumer each, keep the producer's expectation of what happens and when, and keep the shared release calendar. You now have the same coupling, the same deployments, the same data model, and the same failure modes — with a broker in the middle adding latency, lag, duplicates and a new operational surface. This is not a straw man; it is the modal outcome of "we have Kafka, therefore we have EDA", and it is *worse* than where the team started, because the coupling is now invisible to the call graph.

### 15.2 The checklist: when the simple thing is right

| If the flow is… | then use | because |
|---|---|---|
| one caller, one callee, one answer needed now | **synchronous request/response** | the answer is the deliverable; a broker adds a hop and removes nothing |
| one caller, one callee, work that can wait, must not be lost | **a queue** (a real queue, named as such) | competing consumers, retries, and a DLQ with an owner; no pretence of publish-subscribe |
| a whole set of items must be applied together or not at all, at a cut-off | **a batch file and a database transaction** | completeness, control totals, deterministic rerun, an auditable cut-off |
| a regulated report or a settlement cycle | **batch, with reconciliation** | the regime expects a closed period and a total; "may still change" is not a filing |
| several consumers, independent availability, a need to add a consumer without touching the producer, a need to replay | **event-driven** | section 4's topologies were built for exactly this |
| a need to answer "what did the state look like on 3 March?" | **event sourcing** (only if you also need replay and audit as products) | section 4.3's costs are permanent |
| a read model that cannot be served by the write model at the required scale | **CQRS**, with a projection you can rebuild | section 4.4's costs are permanent |

Two rules of thumb for the top half of the table. **First, the answer to "should this be event-driven?" is per flow, per invariant** — the payments domain's notification fan-out and its ledger posting are different decisions, and a recommendation of "event-driven payments" that does not separate them has not made either decision. **Second, the presence of a broker is not evidence for the style.** Look for the test: *if I delete the producer's knowledge of its consumers, does anything break?* If the answer is yes — if the consumer is named in the producer's config, its schema is in the producer's repository, or its absence would be noticed as a bug rather than as an absence — then no matter what the topic is called, this is a point-to-point integration over a broker.

### 15.3 Then the counter-argument, because it is also true

Having printed the case at length, the case for the architecture is not that the objections are wrong. It is that they are *priced into* a design that the objections' alternatives cannot produce at all.

- **Decoupling is a product, not a by-product.** The test is organisational and it is falsifiable: *can a new consumer be attached to the facts without the producer being modified, redeployed or even notified?* Request/response cannot answer yes to that at any price, because the producer must serve the call. In a bank with a forty-year core and a queue of "can we get this data too?" requests, the ability to answer with a subscription rather than a change request to the core team is the whole return on the investment. That is what the decoupling buys, and it is why the reference architecture for the core's future emissions (see [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) §7.1) puts an event backbone at the centre.
- **Replay is a capability the alternative does not have.** Not "a nice property" — a *capability*: the ability to put a consumer back at yesterday 03:00 and re-run it against real facts, to build a new view from history, to prove a fix against production data, to answer an audit question about a state that existed and no longer does. Request/response retains no facts; it retains the current state and a log of requests, which is a different thing (section 11.5). For the domains where the past is a product — risk, surveillance, dispute resolution, regulatory enquiry — replay is the requirement, and everything else follows from it.
- **The audit trail is a first-class artefact rather than a by-product of logging.** An event-driven design forces the business facts into named, versioned, retained messages, which means the bank's record of what happened is a designed thing with an owner, a schema and a retention, rather than whatever the application log happened to say. The bank's current audit evidence is, in most estates, an application log and a database row; the event ledger is a strict improvement on both.
- **Availability independence is the answer to the outage the bank already has.** With a request/response chain, four dependent services at 99.9% give a 99.6% flow — 172 minutes a month of downtime, illustrative, in which the customer cannot pay because a notification service is slow. With events, the acceptance path depends only on the edge and its own database, and the ledger's outage becomes *lag* rather than *rejection*. The customer's payment is accepted and then posted when the ledger returns, and the outage is a line on a dashboard rather than a queue of failed payments. That is the argument that survives the batch objection for the *customer-facing* flows — and it is the reason section 16's worked example lands where it does.
- **And the objections were priced by someone else.** The 2PC that the sync chain needs is not available across the estate's boundaries either; the compensation that EDA "introduces" is what the sync chain already does in its `catch` block, unnamed and untested; the debugging cost of the sync chain is a stack trace only until the first hop times out after commit. It is worth asking, at the review, whether the alternative is genuinely atomic or merely *less honestly eventual*.

The position this guide takes is therefore not "event-driven where possible". It is: **the bills in 15.1 are real, the capabilities in 15.3 are real, they are paid and bought per flow and per invariant, and the decision is one a named person should make with both columns on the page.** A firm that makes that decision flow by flow will have a mixed estate — a batch close, a synchronous payment acceptance path, an event fan-out behind it, a saga where the money crosses boundaries, a queue where a queue is right — and that mixed estate is the correct answer, not a compromise.

## 16. A Cymbal Bank Worked Example

**All numbers in this section are illustrative.** They are derived here, on 29 December 2026, from the stated assumptions, so that the arithmetic is checkable and the method is reusable. They are not measurements, not benchmarks, not vendor quotes, and not predictions. Cymbal Bank is a fictional Singapore-incorporated bank used across this repository for examples.

### 16.1 The flow and the assumptions

**Flow.** A retail customer initiates a payment from the mobile app. The bank must: (1) accept and validate, (2) reserve the funds, (3) screen for limits and fraud, (4) debit the customer's account, (5) post to the ledger, (6) notify the customer. Steps 2–5 must leave the account consistent; step 6 is a side effect. **Assumptions (all illustrative):**

| Assumption | Value | Derivation |
|---|---|---|
| payments per month | 8,500,000 | assumption |
| peak hour as share of the day | 8% | assumption (evening peak) |
| average in the peak hour | 6.3 payments/s | 8,500,000 / 30 × 8% / 3,600 |
| peak-minute burst factor over the peak hour | 4× | assumption |
| peak-minute rate | 25 payments/s | 6.3 × 4 |
| events per successful payment | 4.4 average (4 happy path, 6–8 on the failure path) | assumption |
| events per month | 37,400,000 | 8,500,000 × 4.4 |
| peak event rate | 110 events/s | 25 × 4.4 |

### 16.2 Design A: the synchronous chain

`app → edge/auth → payments → limits → accounts → ledger → notify`, each hop a call, the whole thing inside one customer-visible request. **Latency budget** (per-hop p50/p99 assumed; the sums are conservative because the p99 of a chain is not the sum of the p99s, but summing is the safe review number):

| Hop | p50 | p99 |
|---|---|---|
| edge + auth | 15 ms | 40 ms |
| payment validation | 20 ms | 60 ms |
| limits/fraud RPC | 25 ms | 90 ms |
| accounts debit RPC | 35 ms | 120 ms |
| ledger post RPC | 35 ms | 120 ms |
| notification | 15 ms | 50 ms |
| **sum** | **145 ms** | **480 ms** |

Add ~5 ms of serialisation and network per hop (five hops, 25 ms): the honest review figure is **p50 ≈ 170 ms, p99 ≈ 505 ms**. The p99 is dominated by the two database hops; the customer's experience of "slow" is the ledger's tail. **What the chain does not solve, and this is the point of the comparison:**

- **Consistency is still not free.** Across `payments`, `accounts` and `ledger` the request is not one database transaction, so the chain needs either a distributed transaction (sections 8.1 — the participants will not all support it) or a compensating call in the `catch` block, which is the saga's compensation written by hand, unnamed, untested, and only triggered if the error is caught in time. **Design A is not atomic; it is eventual with a shorter window and no record of it.**
- **Failure is total.** Four dependent services at 99.9% give `0.999⁴ = 99.6%` availability: **172 minutes a month** of the payment flow being down (illustrative; 86 minutes at 99.95% each). On any of those minutes the customer cannot pay.
- **A timeout is a customer-visible ambiguity.** If the ledger committed and its reply timed out, the customer sees an error and the money moved. Someone has to reconcile that, and the reconciliation is exactly the "timeout after commit" row of section 8.7.
- **The last hop is in the critical path for no reason.** The notification cannot fail the payment, but in the chain it can — so teams wrap it in a try/catch, which is an event notification with one consumer and no broker.

**Costs** (illustrative unit costs, USD, monthly): APM/observability $900; extra database headroom for peak (connection pool, read replicas for callbacks) $3,500; 0.3 FTE of on-call and operations $6,600 → **≈ $11,000/month**. Note what is *not* in this number: the compensation logic in the catch blocks, the manual reconciliation, the incident cost of the 172 minutes.

### 16.3 Design B: the event-driven version

`app → edge/auth → payments` (validate, reserve, write outbox, commit, return 202 with a `payment_id`) → outbox relay → `payments.posted` topic → `accounts` (debit, dedupe), `ledger` (post, dedupe), `notification` (email), plus `fraud-analytics` and `statement-projection` as non-critical subscribers. Payments holds a saga for the debit→post sequence; a process manager with a state machine (section 8.5) and per-step deadlines.

**Key and partitions.** The invariant is "an account's postings are applied in order and its balance never goes negative", so the key is **`account_id`**. The largest account's share of volume is assumed at 0.4%, which puts 0.4 events/s on the hottest key at peak (25 × 0.004 × 4.4) — no skew. At **24 partitions**, the peak 110 events/s is 4.6 events/s per partition (computed on this pass), which leaves headroom for the 10-second 60 TPS burst and for growth; the design review's question is not "is 24 enough?" but "what happens at the next repartition?" (section 7.3). If one account were 30% of volume, the hottest key would carry 33 events/s and the invariant would need re-scoping before the partition count mattered.

**Latency.** The customer-visible path: edge + auth + validation + reservation + outbox insert + commit ≈ **p50 60 ms, p99 150 ms** (illustrative) — the answer is "accepted", not "posted". The business outcome ("posted to the ledger") is **p50 ≈ 300 ms, p99 ≈ 2.5 s** after acceptance (illustrative), and the balance projection is **p95 400 ms, p99 2.8 s** behind (illustrative). The honest product statement is a two-part promise: *accepted now, posted within three seconds; visible in the app within three seconds of posting* — and a "processing" state that the app must be able to show.

**Outbox.** ~110 rows/s at peak; a row is assumed at 1.5 KB (payload + headers + keys). With 24–72 h retention (the "did we publish it?" window of 6.4.3): **24 h retains ≈ 1.25M rows ≈ 1.9 GB** (computed). The SLO is outbox lag p99 < 2 s and no row older than 15 minutes; the alarm is *depth*, because a relay that is alive and publishing slowly shows depth before it shows lag.

**Retry amplification.** With a transient failure rate of 0.6% per attempt, steady-state attempts per message are `1/(1−0.006) = 1.006` — nothing. In a bad hour: a 12-minute consumer outage at peak backs up `110 × 720 = 79,200` events; at 3 attempts each that is **237,600 delivery attempts** (computed). That number is the argument for backoff-with-jitter plus a maximum-attempts budget, and for the consumer pausing the partition rather than spinning (10.1).

**DLQ.** At a 0.05% permanent-failure rate, **18,700 events a month** (~26/hour) land in the DLQ at steady state — trivial to triage. In the bad hour above, the whole 79,200 can go to the DLQ if the retry policy is exhausted during the outage, which is why the DLQ alert must be scaled for the outage case and the redrive path must be idempotent. Note the shape of the trap: at 26/hour nobody looks; at 79,200 in twelve minutes the queue is now the incident.

**Projection rebuild.** A month of events replayed at 20k events/s is **31 minutes** (computed). That is the number to put in the contract next to the projection's SLA, and the reason snapshots exist: with a snapshot from yesterday, the rebuild is seconds. The replay test of section 12.6 must run in under that budget or the rebuild promise is decorative.

**Costs** (illustrative, USD, monthly): managed Kafka across three availability zones $11,000; storage and tiered archive $1,500; schema registry and governance $800; observability for async fan-out (traces, lag, console) $2,400; platform engineering **1.2 FTE ≈ $26,400** → **≈ $42,100/month, ≈ $505,200/year**. Against Design A's $11,000, the delta is **≈ $31,100/month (≈ $373,200/year)**, and roughly two-thirds of the delta is labour (the $19,800 difference in people, 64% of the $31,100), not infrastructure. That ratio is the business case's real subject.

### 16.4 The comparison

| Dimension | Design A (synchronous chain) | Design B (event-driven fan-out) |
|---|---|---|
| customer-visible latency (accept) | p50 ~170 ms, p99 ~505 ms | p50 ~60 ms, p99 ~150 ms |
| time to business outcome | the same as the request | p50 ~300 ms, p99 ~2.5 s after acceptance |
| availability of "customer can pay" | ~99.6% (four hops at 99.9%: 172 min/month) | edge and payments DB only; ledger outage is lag, not rejection |
| consistency model | eventual, hidden, unrecorded | eventual, stated, recorded in the ledger and the catalogue |
| a ledger outage | payments fail | payments accepted; posting delayed; lag SLO breaches; an operator is paged |
| adding a consumer (fraud analytics) | a change request to the payments team | a subscription, with a backfill from the log |
| replay / backfill | none | 31 minutes for a month (illustrative), seconds with a snapshot |
| debugging a stuck payment | stack trace, one chain | correlation id + ledger + console |
| operational surface | monitoring, DB | broker, registry, relay, DLQ, console, rota |
| monthly cost (illustrative) | ~$11,000 | ~$42,100 |

### 16.5 The recommendation, and its reasoning

**Design B for the downstream fan-out; a synchronous acceptance path for the customer's answer — i.e. the hybrid: accept synchronously, publish events, let the ledger and everything after it follow.** Concretely, the landing point this author would take to the payments design authority:

1. **The customer's acceptance is synchronous and local.** Validate, reserve, write the outbox row, commit, return `202` with a `payment_id` — all inside the payments service's own database. The customer gets a straight answer to "did you accept my payment", which is the question the product must answer immediately, and the answer is produced inside one transaction. This is the part of Design A worth keeping: it is *not* a distributed thing, and it does not need a broker to be atomic.
2. **Everything downstream of acceptance is an event.** The debit, the posting, the notification, the fraud analytics, the statement projection. These are the fan-out, they have genuinely different availability needs, and the ledger's outage should produce lag rather than a rejected payment.
3. **The saga stays, but it is small and it is owned.** The debit→post sequence is two steps plus compensations, held by a process manager with a durable state machine (8.5) and deadlines; the alternative is a distributed transaction that the participants will not support. This is the one place where the compensation discipline of section 8 is unavoidable — and note it is unavoidable in Design A too, where it lives in unlogged `catch` blocks.
4. **The key is the account, the invariant is the balance, and the repartition question is answered in the design, not in an incident.**
5. **The DLQ, the lag SLOs, the replay test and the console are part of the delivery**, not a phase two: an event-driven estate without section 10's and section 11's machinery is the distributed monolith of 15.1.

**What would change my mind.** If the fan-out were one consumer (no fraud analytics, no independent statement projection, no other domain subscribing), Design B's cost is not justified and Design A with a queue for the notification is the right answer — section 15.1's "broker nobody needs" would apply in full. If the ledger could not tolerate lag for a product reason (a regulatory deadline on posting, a customer promise of instant balance), then the posting belongs in the synchronous path and the fan-out is notification only. And if the team cannot staff the platform — 1.2 FTE and a rota that understands offsets, lag, replay and DLQ — then the honest choice is Design A, because Design B without operators is 15.1's most likely outcome with a larger bill. **What is *not* in doubt**, on this analysis: the batch close, the regulatory filings and the reconciliation stay exactly where they are. They are the instruments of section 15.2's third row, they are correct, and moving them to a stream would be an architectural fashion decision rather than an engineering one.

## 17. The Claims Audit, What Could Not Be Verified, the Glossary, the Cross-References and the Close

### 17.1 Claims audit

Every claim below was read at source on 29 December 2026 unless a different date is stated. Status: **verified** (read at a primary source this pass), **flagged** (partly verified, or verified only via a secondary index), **judgement** (this author's design opinion, not a sourced fact).

| # | Claim | Status | Source, date read |
|---|---|---|---|
| 1 | A Thoughtworks workshop identified four distinct things called "event-driven": event notification, event-carried state transfer, event sourcing, CQRS | verified | [martinfowler.com/articles/201701-event-driven.html](https://martinfowler.com/articles/201701-event-driven.html), page dated 07 February 2017, read 29 Dec 2026 |
| 2 | "Passive-aggressive command": the source expects an action but styles the message as an event | verified | same page, quoted verbatim |
| 3 | Event notification's trap: the flow is "not explicit in any program text"; "you're losing sight of that larger-scale flow" | verified | same page, quoted |
| 4 | Event Sourcing write-up dated 12 December 2005, described as draft material | verified | martinfowler.com/eaaDev/EventSourcing.html, read 29 Dec 2026 |
| 5 | CQRS bliki dated 14 July 2011; term heard from Greg Young; "for most systems CQRS adds risky complexity" | verified | martinfowler.com/bliki/CQRS.html, read 29 Dec 2026 (date confirmed, not contested, on this run) |
| 6 | Saga: forces "2PC is not an option"; "a reliably coordinated sequence of local transactions"; choreography vs orchestration definitions; drawbacks (no automatic rollback, no isolation) | verified | microservices.io/patterns/data/saga.html, read 29 Dec 2026 |
| 7 | Sagas paper: H. Garcia-Molina & K. Salem, "Sagas", 1987, ACM SIGMOD Conference, DOI 10.1145/38713.38742 | flagged — DOI, authors, title, year and venue via software index; ACM DL page refused automated access; **volume/issue/pages unverified** | Semantic Scholar API `paper/DOI:10.1145/38713.38742`, read 29 Dec 2026 |
| 8 | Transactional outbox: the dual-write problem; 2PC across DB and broker not viable; the T1→E1 before T2→E2 ordering requirement; relay may publish more than once, so consumers must be idempotent | verified | microservices.io/patterns/data/transactional-outbox.html, read 29 Dec 2026 |
| 9 | Idempotent consumer: "the outcome of processing the same message repeatedly must be the same as processing the message once"; `PROCESSED_MESSAGES` table; `(subscriberId, messageID)` primary key | verified | microservices.io/patterns/communication-style/idempotent-consumer.html, read 29 Dec 2026 (the `/patterns/data/` URL of the brief is a 404 — see 17.2) |
| 10 | Azure's definition of EDA (producers, consumers, channels) and its challenge list (delivery, eventual consistency, ordering/once, coordination, error handling, data loss, observability, request-response, event volume, schema evolution) | verified | learn.microsoft.com/…/architecture-styles/event-driven, page says "Last updated on 03/07/2026", read 29 Dec 2026 |
| 11 | Azure's "might not be suitable when" list (simple request-response; strong consistency across services; no experience with async systems) | verified | same page |
| 12 | Command vs event; commands must be delivered at least once and not processed more than once | verified | learn.microsoft.com/…/technology-choices/messaging, page says "Last updated on 02/18/2026", read 29 Dec 2026 |
| 13 | Kafka delivery semantics: at-least-once by default; at-most-once by disabling retries and committing first; idempotent producer since 0.11.0.0 with producer ID + sequence number; transactions; "exactly-once delivery for other destination systems generally requires cooperation with such systems" | verified | kafka.apache.org/documentation (Design → semantics), read 29 Dec 2026 |
| 14 | Kafka's warning that "exactly-once" claims are misleading and must be read in the fine print | verified | same page, quoted |
| 15 | Log compaction retains the last value per key; tombstones; offsets remain valid after compaction; retention is per topic | verified | same page (Log Compaction), quoted |
| 16 | Replication unit is the topic partition; ISR; "Only committed messages are ever given out to the consumer" | verified | same page (Replication) |
| 17 | Schema compatibility modes Backward/Forward/Full/Transitive and the meanings quoted; default is BACKWARD; Avro/Protobuf/JSON Schema are the three supported formats | verified | docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html, read 29 Dec 2026 |
| 18 | W3C Trace Context: W3C Recommendation 23 November 2021; editors Kanzhelev, McLean, Reitbauer, Drutu, Molnar, Shkuro; errata exist; supersedes/updates the 6 February 2020 REC; abstract defines standard HTTP headers and a value format | verified | w3.org/TR/trace-context/, read 29 Dec 2026 |
| 19 | CloudEvents 1.0 released 24 October 2019; 1.0.1 on 10 December 2020; 1.0.2 on 5 February 2022; CNCF graduated 25 January 2024; `main` spec headed "Version 1.0.3-wip"; JSON format MUST be supported; the privacy-and-security wording about context attributes and encryption | verified | cloudevents.io and github.com/cloudevents/spec/blob/main/cloudevents/spec.md, read 29 Dec 2026 |
| 20 | AsyncAPI v3.0.0 and v3.1.0 both published; 3.1.0 is the leading/current line as the site presents it; 2.x is the previous generation with migration guides | flagged — inferred from navigation order; no explicit "latest" badge seen | asyncapi.com/docs/reference and …/specification/v3.1.0 and v3.0.0, read 29 Dec 2026 |
| 21 | EventStorming: "a flexible workshop format for collaborative exploration of complex business domains"; four styles; associated with Alberto Brandolini | verified as the site's own description (one-vendor source) | eventstorming.com, read 29 Dec 2026 |
| 22 | Conway's Law quotation; 1968 article in *Datamation*; "inverse Conway maneuver" coined by LeRoy and Simons, December 2010 | verified via Fowler's bliki dated 20 October 2022 (read 29 Dec 2026); the 1968 article URL itself 404'd — see 17.2 | martinfowler.com/bliki/ConwaysLaw.html |
| 23 | The cost tables in section 4.5; the micro-rule of 7.1; the outbox table design of 6.4.1; the SLI table of 10.5; section 15 in its entirety; section 16 in its entirety | judgement — design opinion and arithmetic derived in this pass, labelled as such | this guide |

### 17.2 What Could Not Be Verified

Honest list, in decreasing order of how much it would change the guide:

1. **The Sagas paper's volume, issue and page numbers.** `dl.acm.org/doi/10.1145/38713.38742` refused automated access on this run (the extractor reported an internal scraping failure), so I could not read the ACM record. I verified DOI, title, authors, year and venue family only, through the Semantic Scholar API. The frequently-quoted "SIGMOD Record, 16(3), 1987" or "Proceedings of the 1987 ACM SIGMOD Conference, pp. 39–48" strings are therefore **not** asserted here. If a citation needs the page range, it must be read from the ACM record by a human.
2. **Which non-HTTP protocol bindings W3C Trace Context registries.** `w3.org/TR/trace-context-protocols-registry/` failed to fetch, so section 11.2's statement is deliberately limited to what the Recommendation itself says (HTTP headers) and to the practical fact that carrying context over a broker requires the implementation to put those values in message headers. I cannot say which broker bindings are formally registered.
3. **Confluent's delivery-guarantees page.** `docs.confluent.io/kafka/design/delivery-guarantees.html` returned only site navigation on extraction (no body text), so no quotation from it appears; the delivery-semantics claims rest on `kafka.apache.org`, which states them at more length anyway.
4. **The `patterns/data/idempotent-consumer.html` URL in the brief is a 404.** The live page is `patterns/communication-style/idempotent-consumer.html`, verified. (Similarly `martinfowler.com/bliki/EventSourcing.html` is a 404; the live Event Sourcing article is `/eaaDev/EventSourcing.html`, dated 12 December 2005.)
5. **`web_search` returned empty on this host throughout this pass.** Every verification above is from direct URL extraction, and I ran no search-based corroboration at all. This is a limitation of the run, not evidence that nothing else exists.
6. **Melvin Conway's original 1968 article did not resolve** (`melconway.com/Home/Committees.html` → 404; the URL Fowler cites is `…/Committees_Paper.html`). The quotation and the 1968 *Datamation* date are taken from Fowler's bliki, which is itself quoting Conway and citing the article. In other words: the law's text is verified at a secondary source, not at the original.
7. **The exact date format of the Azure page's "Last updated on 03/07/2026".** Ambiguous between 3 July and 7 March 2026; I quote the page's string as printed and do not resolve it. The 02/18/2026 string on the messaging-choices page is unambiguous only because 18 cannot be a month.
8. **No vendor "exactly-once" marketing claim was inspected.** Section 6.5's table contrasts the *documented* scopes in Kafka's documentation; I read no vendor marketing material, so the table's rows labelled "vendor marketing" are the shapes those claims take in practice (my experience), not quotations.
9. **Kafka's release version.** The documentation page's last-modified note references a website update for 4.4.0 on 26 October 2026. I have not asserted a Kafka version anywhere, because the semantics text that matters (idempotent producer, transactions, compaction) is not version-pinned to this release in what I read.

### 17.3 Glossary

- **At-least-once** — delivery guarantee in which no message is lost and duplicates are possible; the default and the only honest operating assumption.
- **At-most-once** — delivery guarantee in which no message is duplicated and messages may be lost; what you get by committing the offset before processing.
- **Broker** — the server component that stores and serves the event log.
- **Causation ID** — the identifier of the message that directly caused this one; the edge of the causal graph.
- **Choreography** — coordination with no coordinator: each participant reacts to the previous participant's event.
- **CloudEvents** — a vendor-neutral specification for the envelope of an event (context attributes plus data); 1.0 released 24 October 2019.
- **Command** — a request that a named consumer do something, which can be refused; not an event.
- **Compaction** — retention that keeps the latest record per key instead of deleting by age; a topic becomes a changelog.
- **Consumer group** — the set of consumer instances sharing a topic's partitions, one owner per partition at a time; the unit of scaling.
- **Consumer lag** — head offset minus the group's committed offset, per partition; the queue depth of an event-driven estate.
- **Correlation ID** — the identifier shared by all messages belonging to one business transaction.
- **CQRS** — Command Query Responsibility Segregation; separate models and usually stores for writes and reads, joined by events.
- **Dual-write problem** — the impossibility of atomically writing a database change and publishing a broker message.
- **Exactly-once** — in the plumbing: no loss and no duplicate within one transactional scope (for Kafka, Kafka-to-Kafka); in the system: exactly one business effect, achieved by idempotency, not by delivery.
- **Event** — a past-tense statement that something happened, which a consumer cannot reject.
- **Event-carried state transfer** — a topology in which the event carries the changed data, so consumers need no callback.
- **Event notification** — a topology in which the event is thin and consumers call back for detail.
- **Event sourcing** — a topology in which the immutable event log is the source of truth and state is derived by replay.
- **Event storming** — a workshop format for exploring a domain by mapping its events; associated with Alberto Brandolini (one-vendor source).
- **Idempotency** — the property that processing the same message twice leaves the same outcome as once.
- **Inbox** — a consumer-side table of processed message identifiers, written in the same transaction as the effect.
- **Log** — the append-only, offset-indexed storage structure underneath a stream.
- **Offset** — a record's position in a partition; the consumer's committed offset is its bookmark.
- **Outbox** — a table holding events to be published, written in the same database transaction as the business change.
- **Partition** — a shard of a topic; the unit of ordering, replication and consumer parallelism.
- **Process manager** — a stateful coordinator with a persisted state machine, deadlines and compensation logic.
- **Producer / consumer** — the process that appends to a topic / the process that reads it.
- **Replay** — re-running a consumer against historical events by resetting its offset or re-emitted facts.
- **Saga** — a business transaction spanning services, implemented as a coordinated sequence of local transactions with compensations.
- **Schema registry** — the service that stores event schemas by subject and version and enforces a compatibility rule on each new version.
- **Topic** — a named, durable, append-only collection of events; the unit of subscription and retention.
- **Transactional outbox** — the outbox pattern: durable event write in the business transaction plus a relay.
- **W3C Trace Context** — the W3C Recommendation of 23 November 2021 defining HTTP headers (`traceparent`, `tracestate`) to propagate trace context.

### 17.4 Cross-references

- [event_stream_processing_guide.md](event_stream_processing_guide.md) §8 (lines 900–973) — the ESP-in-EDA view, the request-vs-event table, the four patterns, platform roles, compatibility-mode names, data mesh, enterprise event bus.
- [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §10 — outbox and event sourcing as data-loss remedies; §11 lag monitoring; §6 dedupe stores.
- [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) §7 — event-driven, CQRS, outbox as modernization patterns; §11 for the flagged CQRS date.
- [cqrs_event_sourcing_guide.md](cqrs_event_sourcing_guide.md) — CQRS and event sourcing as subjects in their own right: the event store contract, projections and rebuilds, snapshots, versioning, and the case against.
- [complex_event_processing_guide.md](complex_event_processing_guide.md) — CEP, windows and pattern matching over event streams.
- [kafka_alternatives_guide.md](kafka_alternatives_guide.md), [nats_guide.md](nats_guide.md), [apache_eventmesh_guide.md](apache_eventmesh_guide.md), [kafka_virtualization_guide.md](kafka_virtualization_guide.md) — brokers and runtimes.
- [monolith_to_microservices_guide.md](monolith_to_microservices_guide.md) — decomposition and migration.
- [temporal_workflow_guide.md](temporal_workflow_guide.md) — durable execution for process managers and sagas.
- [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §3.9 — BPM and the saga in the middleware estate.
- [schema_evolution_data_drift_guide.md](schema_evolution_data_drift_guide.md), [change_data_capture_solutions_guide.md](change_data_capture_solutions_guide.md), [late_arriving_data_guide.md](late_arriving_data_guide.md) — schema drift, CDC products, late data.
- [data/data_compliance_frameworks.md](data/data_compliance_frameworks.md), [data_governance_guide.md](data_governance_guide.md) — the data-protection and governance material section 13 leans on.
- [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) — the supervisory material for record-keeping and residency.
- [../banking/posting_engine_core_banking_guide.md](../banking/posting_engine_core_banking_guide.md), [../banking/core_banking_processes_guide.md](../banking/core_banking_processes_guide.md) — the posting engine as a natural event-sourced domain.
- [ddia_study_companion_guide.md](ddia_study_companion_guide.md), [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) — sibling study material.

### 17.5 The close

This guide set out to define event-driven architecture by the direction of its dependency, to price the four topologies, and to argue that the decision belongs per flow and per invariant rather than per organisation. It deliberately declines to name a correct option: the bills in section 15.1 are real, the capabilities in 15.3 are real, and the worked example in section 16 lands on a hybrid because that is where the illustration's own arithmetic led, not because a hybrid is the answer for every bank. The one sentence to carry into a design review: **if you cannot say who owns the event, which key carries its ordering, what the compatibility rule is, and how you would find one business fact six months from now, you do not have an event-driven architecture — you have a broker, and its bill is already accruing.**

> *Written and verified at source on 29 December 2026 by Jack Liu Shurui, Solution Architect. Citations carry the date they were read; where a source could not be reached, section 17.2 says so rather than guessing.*

