# RabbitMQ: The Queue Is the Primitive, and Everything Else Is a Consequence

> **Author:** Jack Liu Shurui — Solution Architect at Cymbal Bank, Singapore  
> **Context:** Messaging — RabbitMQ as a queue broker: exchanges, acknowledgements, redelivery, dead-lettering, quorum queues, streams, the 4.x break with the past, its operations and its honest limits  
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)  
> **Last Updated:** December 2026

---

## Table of Contents

1. [The Overview, the Gap, the Boundary and the Queue](#1-the-overview-the-gap-the-boundary-and-the-queue)
2. [Origins and Ownership, from LShift to Broadcom](#2-origins-and-ownership-from-lshift-to-broadcom)
3. [The Model: Producer, Exchange, Binding, Queue, Consumer](#3-the-model-producer-exchange-binding-queue-consumer)
4. [What the Broker Does with a Message, and What It Does Not Do](#4-what-the-broker-does-with-a-message-and-what-it-does-not-do)
5. [Ordering and Duplicates, and the Question RabbitMQ Does Not Answer](#5-ordering-and-duplicates-and-the-question-rabbitmq-does-not-answer)
6. [Queues in the 4.x Era: Classic, Quorum and the End of Mirroring](#6-queues-in-the-4x-era-classic-quorum-and-the-end-of-mirroring)
7. [Streams: A Log Inside the Same Broker](#7-streams-a-log-inside-the-same-broker)
8. [Clustering and High Availability: What Replicates and What Does Not](#8-clustering-and-high-availability-what-replicates-and-what-does-not)
9. [Multi-tenancy and Security: Vhosts, Permission Triples and the Regex Model](#9-multi-tenancy-and-security-vhosts-permission-triples-and-the-regex-model)
10. [Operations: The Erlang Runtime, the Alarms and the 03:00 Shift](#10-operations-the-erlang-runtime-the-alarms-and-the-0300-shift)
11. [Performance: The Per-queue State Is the Scaling Story](#11-performance-the-per-queue-state-is-the-scaling-story)
12. [When Not to Use It, Honestly](#12-when-not-to-use-it-honestly)
13. [The Case Against the Thesis](#13-the-case-against-the-thesis)
14. [The Cymbal Bank Worked Example: The Settlement Queue and the Redelivered Flag](#14-the-cymbal-bank-worked-example-the-settlement-queue-and-the-redelivered-flag)
15. [The Claims Audit](#15-the-claims-audit)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [The Glossary, the Cross-References and the Close](#17-the-glossary-the-cross-references-and-the-close)

---

## 1. The Overview, the Gap, the Boundary and the Queue

The thesis is one sentence: **RabbitMQ's primitive is the queue — not the topic, not the log — and everything it is good at and everything it is bad at follows from that decision.**

A queue is a place where a message waits for a worker and then stops existing. Exchanges route into it, consumers take from it, and when the acknowledgement arrives the message is gone. Nothing in the broker keeps a record of it afterwards. That single design choice produces the whole feature list: per-message acknowledgement because the broker must know which of the messages it handed out are finished; redelivery because an unacknowledged message is still in the queue; dead-lettering because a message that cannot be processed has to go somewhere other than the bin; per-queue time-to-live, length limits and priorities because the queue is a data structure the broker owns and keeps state for; competing consumers because a queue is a shared work list; fine-grained routing because the routing decision is made once, at the exchange, before the message lands in a queue.

It produces the deficit list too. There is no replay, because the message was deleted. There is no "where did it go after it was acked", because the broker never kept a second copy and was never asked to. Ordering is an intent rather than a contract once more than one consumer exists, because redelivery re-orders. Very large fan-out is expensive, because fan-out means one queue per subscriber and each queue is state. And the broker's memory, disk and process count scale with the number of queues and the size of their backlogs, because the queue — not the node, not the partition — is the unit the broker keeps state for.

There is a corollary worth stating at the top, because it explains the shape of the product better than any feature matrix: **RabbitMQ answered "how do I get this work to a worker" before anyone asked "how do I keep this record".** The AMQP model it implements was designed in 2003–2007 for business integration — routing keys, bindings, exchanges, message acknowledgements — and RabbitMQ implemented that model faithfully ([rabbitmq.com February 2007 launch release](https://www.rabbitmq.com/resources/RabbitMQ_PressRelease_080207.pdf), read 2026-12-26). A log was added to it fourteen years later, in RabbitMQ 3.9.0, as a new *queue type* inside the same broker ([release v3.9.0, 23 July](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v3.9.0), read 2026-12-26). The order of arrival is the fingerprint: the log is addressed as a queue, consumes with acknowledgements, and is declared with the queue argument `x-queue-type` ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26).

The decision this creates is therefore not "RabbitMQ or Kafka" — that comparison is a taxonomy exercise and is owned elsewhere. It is narrower and harder: **is this thing a work item that dies when it is done, or a record that has to exist next Tuesday?** If it is a work item, a queue is the correct primitive and RabbitMQ is the most complete implementation of it in the open-source field. If it is a record, the queue is the wrong primitive, and no amount of stream bolted onto it makes the queue the right one.

### What RabbitMQ is, in one paragraph

RabbitMQ is an open-source (MPL 2.0), Erlang/OTP message broker that implements AMQP 0-9-1 and AMQP 1.0 natively and MQTT and STOMP through plugins: publishers send to *exchanges*, exchanges route by *bindings* to *queues*, and consumers consume from queues with explicit acknowledgements; the broker also ships three queue types — classic (non-replicated, the default), quorum (Raft-replicated, the recommended choice for durable replicated queues) and stream (an append-only log with non-destructive consumer semantics and offset-addressed reads) — plus per-queue TTL, length limits, priorities, dead-letter exchanges, single active consumer, publisher confirms, federation, shovel, a management HTTP API and a built-in Prometheus exporter ([docs/queues](https://www.rabbitmq.com/docs/queues), [docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), [docs/streams](https://www.rabbitmq.com/docs/streams), [docs/exchanges](https://www.rabbitmq.com/docs/exchanges), read 2026-12-26).

### The key facts, dated

| Fact | Value | Source (read 2026-12-26) |
|---|---|---|
| Version this guide describes | **RabbitMQ 4.4.2**; every documentation page is labelled `Version: 4.4` and the docs index says "You are currently viewing the documentation for **RabbitMQ 4.4.2**" | [docs](https://www.rabbitmq.com/docs); [release-information](https://www.rabbitmq.com/release-information) |
| Release date of 4.4.2 | **7 December 2026** on the release-information table; the GitHub release is published **14 December** (discrepancy recorded in §15) | [release-information](https://www.rabbitmq.com/release-information); [v4.4.2](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.2) |
| Release cadence, recent lines | 4.0.0 tagged 18 Sep 2024 · 4.1.0 15 Apr 2025 · 4.2.0 28 Oct 2025 · 4.3.0 23 Apr 2026 · 4.4.0 20 Oct 2026 | [release-information](https://www.rabbitmq.com/release-information); [v4.0.0](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.0.0) |
| Licence | **MPL 2.0** for the server and its tier-1 (core) plugins; "some RabbitMQ server OCF files are licensed under the Apache Software License 2.0" | [LICENSE](https://raw.githubusercontent.com/rabbitmq/rabbitmq-server/main/LICENSE) |
| First public release | **1.0.0 Alpha**, launched February 2007 by LShift and CohesiveFT, "licensed under the open source Mozilla Public License" | [Feb 2007 press release](https://www.rabbitmq.com/resources/RabbitMQ_PressRelease_080207.pdf) |
| Minimum Erlang/OTP for 4.4.x | **27.0** (maximum supported 29.x); "Nodes **will fail to start** on older Erlang releases" | [v4.4.2 notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.2); [docs/which-erlang](https://www.rabbitmq.com/docs/which-erlang) |
| Default queue type | `classic` ("the default is `classic`"), unless a default queue type is configured for the vhost | [docs/streams](https://www.rabbitmq.com/docs/streams); [docs/vhosts](https://www.rabbitmq.com/docs/vhosts) |
| Quorum queue delivery limit | **20** by default since RabbitMQ 4.0; `x-delivery-limit=-1` restores no limit | [docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues) |
| Metadata store | **Khepri** is "the only supported metadata store starting with RabbitMQ 4.3"; it replaced Mnesia | [docs/metadata-store](https://www.rabbitmq.com/docs/metadata-store) |
| Streams | introduced in **3.9.0** (23 July 2021); super streams and single active consumer for streams from **3.11** | [v3.9.0](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v3.9.0); [docs/streams](https://www.rabbitmq.com/docs/streams) |
| Quorum queues | introduced in **3.8.0** (tagged 1 October; the year is not printed on the tag page — see §16) | [v3.8.0](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v3.8.0) |

### The boundary this guide does not cross

Four sibling guides own parts of the surrounding landscape, and this one deliberately does not repeat them:

- **[kafka_alternatives_guide.md](kafka_alternatives_guide.md)** owns the Kafka-alternatives taxonomy. Its §3.3 is the Kafka-versus-RabbitMQ table and its verdict — "different tools that are wrongly treated as competitors" — and this guide does not re-rank RabbitMQ against Redpanda, Pulsar, Kinesis or NATS. What this guide supplies is the mechanism behind that verdict: the queue, the acknowledgement, the redelivery, the delivery limit.
- **[solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md)** owns the Solace-alternatives landscape, and its §7 ("NATS, RabbitMQ and the Lightweight Alternatives") already judges RabbitMQ as a lightweight replacement candidate and records its topic-exchange translation, its licence, its release table and the flagged commercial-floor claim. This guide does not re-argue that judgement.
- **[message_queue_data_loss_guide.md](message_queue_data_loss_guide.md)** owns delivery semantics across brokers; its §9 ("The Broker Guarantees: SQS, RabbitMQ, Pulsar, Kafka") is the cross-broker guarantees table. This guide expands the RabbitMQ row of that table into the mechanics, and cites it rather than restating the comparison.
- **[nats_guide.md](nats_guide.md)** owns NATS and JetStream. Where a NATS row appears here it is a comparison, not a description.

What this guide owns is **RabbitMQ itself**: the model, the semantics, the 4.x changes, the operations, the honest limits. Every version number, default, limit, date, licence and capability below was checked at source during this pass, and every table that carries numbers names the page it came from and is dated `read 2026-12-26`. Where a claim is a vendor claim rather than a documented mechanism, it is labelled. Where a page was gated or unavailable, it is recorded in §16 rather than filled from memory.

**Reading conventions.** ✅ = verified at source this pass (URL in §15). ⚠ = flagged: approximate, vendor-claimed, secondary-source, or an inference from a documented mechanism. A number is never "≈" unless the source itself gives a range or an approximation.

---

## 2. Origins and Ownership, from LShift to Broadcom

RabbitMQ is nineteen years old and has been owned four times. The history matters for one practical reason: a bank's vendor-risk file has to know who holds the trademark, who ships the security patches, and whether the open-source core can be taken away.

### The launch, from the primary artefact

The February 2007 launch release is still served from rabbitmq.com and is the cleanest primary source for the project's origin ([rabbitmq.com/resources/RabbitMQ_PressRelease_080207.pdf](https://www.rabbitmq.com/resources/RabbitMQ_PressRelease_080207.pdf), read 2026-12-26). In its own words:

- "LShift and CohesiveFT have launched RabbitMQ, a complete open source implementation of Advanced Message Queuing Protocol (AMQP)".
- The distribution on offer was "Version 1.0.0 Alpha binary and source distributions ... for Generic Unix, Windows, and Debian GNU/Linux platforms", including "the RabbitMQ server and Java client".
- "Rabbit MQ is licensed under the open source Mozilla Public License." The licence has not changed in nineteen years: the current `LICENSE` file states "RabbitMQ server and its tier 1 (core) plugins source code is licensed under the MPL 2.0" ([LICENSE](https://raw.githubusercontent.com/rabbitmq/rabbitmq-server/main/LICENSE), read 2026-12-26).
- The quoted people are Matthias Radestock, Technical Director at LShift ("Our expertise in concurrent programming for telecommunications made Erlang/OTP our natural choice for the RabbitMQ server"), Patrick Kerpan, CTO of CohesiveFT, and — significantly for the specification's pedigree — John O'Hara, Executive Director at JPMorgan and Chair of the AMQP Working Group, welcoming RabbitMQ "to the family". The press contact is Tony Garnock-Jones.
- The stated rationale is integration, not streaming: "reduction of change and maintenance costs through the separation of integration concerns, removal of silo dependency, and freedom from language and platform lock-in". That is a 2007 description of a work-queue and routing product. It is not a description of a log.

### The ownership path, dated

| Date | Event | Source (read 2026-12-26) |
|---|---|---|
| **February 2007** | RabbitMQ 1.0.0 Alpha launched by LShift and CohesiveFT under the Mozilla Public License | [Feb 2007 press release](https://www.rabbitmq.com/resources/RabbitMQ_PressRelease_080207.pdf) ✅ |
| 2007 | Developed by Rabbit Technologies Ltd, described as a joint venture between LShift and CohesiveFT | [Wikipedia: RabbitMQ](https://en.wikipedia.org/wiki/RabbitMQ) — secondary, flagged ⚠ (the press release confirms the two companies, not the corporate vehicle) |
| **April 2010** | Acquired by **SpringSource**, a division of VMware | Wikipedia, citing the 13 April 2010 acquisition release — secondary ⚠ |
| **May 2013** | Becomes part of **Pivotal Software** | Wikipedia — secondary ⚠ |
| **December 2019** | VMware completes the acquisition of Pivotal | Wikipedia — secondary ⚠ |
| **22 November 2023** | **Broadcom** completes its acquisition of VMware | PR Newswire release dated 22 Nov 2023 (Broadcom's own investor page returned a scrape failure in this pass) — secondary ⚠ |
| 2025–2026 | The commercial edition is marketed as **VMware Tanzu RabbitMQ**: the clustering guide still links "VMware Tanzu RabbitMQ provides an Intra-cluster Compression feature", and long-term support is "available to the users who hold a valid commercial support license" | [docs/clustering](https://www.rabbitmq.com/docs/clustering); [release-information](https://www.rabbitmq.com/release-information) ✅ |

### Who stewards it now

What is verifiable this pass:

- The documentation, release notes and repository are governed by "**Team RabbitMQ**" / the "**RabbitMQ Core team**"; there is no foundation, no CNCF incubation and no independent governance body named on any page read ([docs](https://www.rabbitmq.com/docs), [release-information](https://www.rabbitmq.com/release-information), [v3.8.0](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v3.8.0), read 2026-12-26). ⚠ The inference — that RabbitMQ is a vendor-stewarded project with an MPL-2.0 core rather than a foundation project — is drawn from that absence plus the single-vendor commercial tier; no page read states it in one sentence.
- The source is public at [github.com/rabbitmq/rabbitmq-server](https://github.com/rabbitmq/rabbitmq-server) and the website source at `rabbitmq/rabbitmq-website` (the docs footer invites pull requests against it) ([docs/semantics](https://www.rabbitmq.com/docs/semantics), read 2026-12-26).

The support table is the operationally important one, because a bank running 4.3 in December 2026 is one month from the end of community patches:

| Release series | Latest patch | Release date | End of community support | End of commercial support* |
|---|---|---|---|---|
| **4.4** | 4.4.2 | 7 Dec 2026 | **31 Jul 2027** | 31 Oct 2028 |
| 4.3 | 4.3.9 | 7 Dec 2026 | **31 Jan 2027** | 30 Apr 2028 |
| 4.2 | 4.2.9 | 20 Jul 2026 | 31 Jul 2026 (ended) | 30 Jun 2030 |
| 4.1 | 4.1.8 | 22 Jan 2026 | 31 Jan 2026 (ended) | 30 Apr 2027 |

\* The page marks commercial support dates as indicative and points to the Broadcom support portal for the official lifecycle. Source: [release-information](https://www.rabbitmq.com/release-information), read 2026-12-26.

The 4.2 row deserves a second look: its commercial support runs to 2030 while its community support ended in July 2026. That is a licensing-shaped fact, not a technical one, and it is the sort of thing that should be read alongside the commercial-floor claim that [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) §7 records and flags. This guide does not re-litigate pricing.

### The version this guide describes

**RabbitMQ 4.4.2**, with documentation versioned as 4.4. The 4.4 line arrived on 20 October 2026 (4.4.0), was patched on 16 November (4.4.1) and 7/14 December 2026 (4.4.2), and its minimum Erlang is 27.0 with 29.x supported ([release-information](https://www.rabbitmq.com/release-information); [v4.4.2](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.2), read 2026-12-26). Where a feature is version-specific — Khepri from 4.3, strict quorum-queue priorities from 4.3, the delivery-limit semantics change in 4.3 — the version is stated in the sentence rather than left to the reader.

---

## 3. The Model: Producer, Exchange, Binding, Queue, Consumer

Five nouns, and one of them holds the state.

### The five nouns

1. **Producer (publisher).** An application that publishes to an exchange over a channel (AMQP 0-9-1) or a link (AMQP 1.0). It does not name a queue unless it deliberately publishes to the default exchange ([docs/publishers](https://www.rabbitmq.com/docs/publishers), read 2026-12-26).
2. **Exchange.** A named routing table. The documentation is precise about this: "Exchanges, when declared, are not aware of any queues or streams. An initially declared exchange is an empty named routing table." Exchanges belong to a virtual host, always, including the system exchanges, "which exist only in the default virtual host" ([docs/exchanges](https://www.rabbitmq.com/docs/exchanges), read 2026-12-26).
3. **Binding.** A route from an exchange to a destination. The documented properties are: *source name* (the exchange), *destination name* (queue, stream or another exchange), *destination type* (`queue` for queues and streams, `exchange` for exchange-to-exchange bindings) and an optional argument map "which certain exchange types can use (e.g. the headers exchange)". Bindings can be between exchanges, enabling a routing tree ([docs/exchanges](https://www.rabbitmq.com/docs/exchanges), read 2026-12-26).
4. **Queue.** "An ordered collection of messages. Messages are enqueued and dequeued (delivered to consumers) in a FIFO manner" ([docs/queues](https://www.rabbitmq.com/docs/queues), read 2026-12-26). Names may be up to 255 bytes of UTF-8; names beginning `amq.` are reserved, and an attempt to declare one produces a channel-level exception with reply code 403 (`ACCESS_REFUSED`) (same source). Properties: name, durable (survives broker restart), exclusive (one connection; deleted when it closes), auto-delete (deleted when the last consumer unsubscribes), and an arguments map.
5. **Consumer.** A subscription registered on a queue. "Consumers consume from queues. In order to consume messages there has to be a queue" ([docs/consumers](https://www.rabbitmq.com/docs/consumers), read 2026-12-26). A successful subscription returns a consumer tag; an attempt to consume from a non-existent queue raises a channel-level `404 Not Found`.

The consequences of that ordering are worth stating: an exchange with no bindings discards what it receives (unless `mandatory` is set — §4.5); a queue with no consumers accumulates; and a message routed to three queues exists three times, in three independent queues, with three independent lifetimes. "The death of a message in one queue has no impact on the life of the same message in other queues" ([docs/ttl](https://www.rabbitmq.com/docs/ttl), read 2026-12-26).

### Exchange types you can verify

| Type | What the binding keys on | Verified behaviour | Source (read 2026-12-26) |
|---|---|---|---|
| **Fanout** | nothing | "route a copy of every message published to them to every queue, stream or exchange bound to it. The message's routing key is completely ignored." | [docs/exchanges](https://www.rabbitmq.com/docs/exchanges) |
| **Topic** | the routing key against a dotted pattern | Keys are split on `.`; `*` matches exactly one segment, `#` matches zero or more. `regions.na.cities.*` matches `regions.na.cities.toronto` but **not** `regions.na.cities`; `audit.events.#` matches `audit.events` itself and `audit.events.users.signup`; a binding of `#` makes the exchange act as a fanout | [docs/exchanges](https://www.rabbitmq.com/docs/exchanges) |
| **Direct** | exact equality of the binding's routing key | "a binding (routing) key of `abc` will match `abc` and `abc` only" | [docs/exchanges](https://www.rabbitmq.com/docs/exchanges) |
| **Headers** | message headers, not the routing key | listed as a shipped type; its binding arguments are read by that exchange type | [docs/exchanges](https://www.rabbitmq.com/docs/exchanges); [docs/publishers](https://www.rabbitmq.com/docs/publishers) |
| **Default direct exchange** | the queue name | always exists; its name for AMQP 0-9-1 clients is the empty string `""`; "When a queue is declared, RabbitMQ will automatically bind that queue to the default exchange using its (queue) name as the routing key" | [docs/exchanges](https://www.rabbitmq.com/docs/exchanges) |
| Plugin types | exchange-specific | local random, modulus hash, consistent hashing, random, recent history, JMS topic | [docs/exchanges](https://www.rabbitmq.com/docs/exchanges) |

Two notes on the default exchange that are easy to get wrong. Its name in a permission check is `amq.default` — that name "cannot be used when publishing messages" — and the documentation explicitly warns that it "is not supposed to be used as 'regular' exchange that applications explicitly create bindings for" ([docs/exchanges](https://www.rabbitmq.com/docs/exchanges), read 2026-12-26). Publishing to `""` with a routing key equal to a queue name is convenience, not topology.

**What a binding actually keys on.** Four things and only four: the source exchange, the destination, the destination type, and the argument map. The routing key is not a property of the binding alone — for direct and topic exchanges it *is* the binding key (the docs call it "the routing (binding) key pattern used at binding time"); for fanout it is ignored; for headers it is replaced by the argument map. This is why a binding can be re-routed without touching the publisher, and why a topic exchange is the one RabbitMQ feature with no direct Kafka analogue: the routing decision is a table lookup on a broker object rather than a consumer-side filter or a partition assignment.

### Binding durability, and a warning worth heeding

Bindings "inherit durability from their source and destination", giving three states — fully durable, semi-durable (durable exchange, transient destination), fully transient — and "Support for semi-durable and fully transient bindings will be dropped in the future". The documented failure mode is specific: when a node hosting non-replicated queues is stopped, "all of the transient queues and semi-durable bindings on it will be removed", and on reconnect they may be recreated concurrently with the recovery, "which can result in an inconsistent bindings state and confusing routing behavior". The guidance is to use durable queues (replicated or not) and streams, and to "limit the use of transient queues, for example, to publishing using the default exchange" ([docs/exchanges](https://www.rabbitmq.com/docs/exchanges), read 2026-12-26).

### The line that matters

**The queue is the unit the broker keeps state for.** Everything operational in RabbitMQ is expressed per queue: memory (classic queues "keep up to 2048 messages in memory, depending on the consumer delivery rate"), file handles (classic queue v2 index plus store: "each queue needs up to 6 file descriptors available to properly function, in theory"), replicas (a quorum queue is a Raft group with its own leader and log; a stream has replicas per node), leader placement, TTL, limits, priority sub-queues ("there is some in-memory and on-disk cost per priority level per queue"), and dead-letter targets ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues); [docs/priority](https://www.rabbitmq.com/docs/priority); [docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), read 2026-12-26).

That is the sentence to carry into a design review. A design with ten thousand queues is not a design with ten thousand "topics" — it is ten thousand state machines, and the broker's process count, memory and failover behaviour scale with them. The documentation's own ceiling advice is written in those terms: "There are no hard limitations on the number of quorum queues that a system can sustain. However, if a use case requires more than ~5000 quorum queues it is recommended to review the topology and see if some quorum queues can be replaced with either classic queues or streams" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), read 2026-12-26). No equivalent published limit was found for classic queues in this pass (§16).

---

## 4. What the Broker Does with a Message, and What It Does Not Do

This section is the mechanical core: what happens between "the broker sent it" and "the broker forgot it". Each item is stated as *what it is* and *what it is not*, because most RabbitMQ incidents are a misread "is".

### 4.1 Acknowledgement, and its modes

**What it is.** A consumer decides at subscribe time whether the broker considers a delivery handled immediately ("automatic") or only when a client confirmation arrives ("manual"). Manual acknowledgements use one of three protocol methods ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26):

- `basic.ack` — positive acknowledgement.
- `basic.nack` — negative acknowledgement, "a RabbitMQ extension to AMQP 0-9-1" ([docs/nack](https://www.rabbitmq.com/docs/nack)).
- `basic.reject` — negative acknowledgement. "Unlike `basic.nack`, it cannot reject multiple deliveries at once, but for quorum queues it is the only one of the two that counts towards the delivery limit."

Deliveries are identified by a *delivery tag*: "monotonically growing positive integers", "scoped per channel" — so "deliveries must be acknowledged on the same channel they were received on", and acknowledging on a different channel yields an "unknown delivery tag" protocol exception and closes the channel. The tag is a 64-bit value with a documented maximum of `9223372036854775807` ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26).

**What it is not.** Automatic acknowledgement is not a performance setting. The documentation calls it "fire-and-forget" and says it "**should be considered unsafe**", because "if consumer's TCP connection or channel is closed before successful delivery, the message sent by the server will be lost". It also removes any natural limit on in-flight work: "With automatic acknowledgements, however, there is no such limit by definition", so consumers can be overwhelmed, accumulate a backlog in memory and be killed by the OS. It is "only recommended for consumers that can process deliveries efficiently and at a steady rate" ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26).

**The ack modes, in one table.**

| Mode | Broker treats as handled | Loss window | Prefetch applies? |
|---|---|---|---|
| Automatic (`auto-ack`) | immediately on send | the socket buffer and the consumer's memory | no limit by definition |
| Manual | on `basic.ack` | none from the broker's side after the ack | yes, per consumer (§4.7) |
| Manual + negative | on `basic.reject` / `basic.nack` | requeued or dead-lettered per the `requeue` flag | yes |
| Manual, no ack at all | never — until the channel/connection closes | redelivery on close (see §4.2) | yes |

### 4.2 Requeue, and the redelivered flag

**What it is.** `basic.reject` and `basic.nack` carry a `requeue` field. "When the field is set to `true`, the broker will requeue the delivery ... Alternatively, when this field is set to `false`, the message will be routed to a Dead Letter Exchange" ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26). Requeue position is documented: "When a message is requeued, it will be placed to its original position in its queue, if possible. If not (due to concurrent deliveries and acknowledgements from other consumers when multiple consumers share a queue), the message will be requeued to a position closer to queue head."

A redelivered message carries a boolean property. The consumers guide lists it as a delivery-time property set by RabbitMQ, not by the publisher: "**Redelivered** | Boolean | Set to `true` if this message was previously delivered and requeued" ([docs/consumers](https://www.rabbitmq.com/docs/consumers), read 2026-12-26). The confirms guide adds the sentence that matters most: "Redeliveries will have a special boolean property, `redeliver`, set to `true` by RabbitMQ. For first time deliveries it will be set to `false`. **Note that a consumer can receive a message that was previously delivered to another consumer**." In AMQP 1.0 the equivalent signal is `first-acquirer=false` ([docs/queues](https://www.rabbitmq.com/docs/queues)).

**Requeue happens without being asked.** "When manual acknowledgements are used, any delivery (message) that was not acked is automatically requeued when the channel (or connection) on which the delivery happened is closed. This includes TCP connection loss by clients, consumer application (process) failures, and channel-level protocol exceptions" ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26). The same source states the design consequence plainly: "consumers must be prepared to handle redeliveries and otherwise be implemented with idempotence in mind".

**What it is not.** The flag is not a retry count. It is one bit — "was this delivery previously delivered and requeued" — with no history attached. If a design needs "drop this after five attempts", the flag cannot supply it; that is what the quorum-queue delivery limit and the `x-delivery-count` header are for (§4.9, §6.2). Nor does requeue guarantee order: requeued deliveries may be "immediately ready for redelivery depending on their position in the queue and the prefetch value", so "if all consumers requeue because they cannot process a delivery due to a transient condition, they will create a requeue/redelivery loop", described in the documentation as "costly in terms of network bandwidth and CPU resources" ([docs/confirms](https://www.rabbitmq.com/docs/confirms)).

### 4.3 The dead-letter exchange, and the exact four triggers

**What it is.** A dead-letter exchange (DLX) is "a normal exchange" — it can be any type, declared like any other — that a queue republishes to when one of four events occurs. The list is closed and exact ([docs/dlx](https://www.rabbitmq.com/docs/dlx), read 2026-12-26):

1. "The message is negatively acknowledged by an AMQP 1.0 receiver using the `rejected` outcome or by an AMQP 0.9.1 consumer using `basic.reject` or `basic.nack` with `requeue` parameter set to `false`", or
2. "The message expires due to per-message TTL", or
3. "The message is dropped because its queue exceeded a length limit", or
4. "The message is returned more times to a quorum queue than the delivery-limit".

And an explicit exclusion: "If an entire queue expires, the messages in the queue are **not** dead-lettered."

**Configuration.** `dead-letter-exchange` (plus optional `dead-letter-routing-key`) via policy or via the `x-dead-letter-exchange` / `x-dead-letter-routing-key` queue arguments. The documentation prefers policies: hard-coded x-arguments "cannot be updated without redeploying applications and deleting the queue before it can be redeclared". Where both are set, "the one specified in arguments overrules the one specified in policy". Permissions are checked at declaration time: "in addition to the usual configure permissions on the declared queue, the user must have read permissions on that queue and write permissions on the dead letter exchange" ([docs/dlx](https://www.rabbitmq.com/docs/dlx), read 2026-12-26).

**What arrives at the DLX.** Messages are republished with the DLX routing key if configured, otherwise "with the same routing keys they were originally published with" (including routing keys added by the `CC` header, excluding `BCC`). A set of death annotations is added — `x-first-death-queue`, `x-first-death-reason`, `x-first-death-exchange` are "never modified", while `x-last-death-*` is updated on each subsequent dead-lettering. The documented `reason` values are exactly four: `rejected`, `expired`, `maxlen`, `delivery_limit` ([docs/dlx](https://www.rabbitmq.com/docs/dlx), read 2026-12-26). The original message's TTL is removed on dead-lettering "to prevent it from expiring again in any queues it is routed to".

**What it is not.** A DLX is not a store, not an audit trail and not a transaction. Three sharp edges are documented:

- If the DLX does not exist at the moment of dead-lettering, "the messages are silently dropped" ([docs/dlx](https://www.rabbitmq.com/docs/dlx)).
- Dead-lettering is a republish, so it is at-most-once unless the DLX path is confirmed: the documentation has a dedicated "Re-Publishing with Publisher Confirms" section and a sibling note that quorum queues' native "at least once dead-lettering" exists as an alternative ([docs/dlx](https://www.rabbitmq.com/docs/dlx); [docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)).
- Loops are detected: "RabbitMQ will detect a cycle and drop the message *if there was no rejection in the entire cycle*" ([docs/dlx](https://www.rabbitmq.com/docs/dlx)).

**The retry pattern the docs now redirect.** A classic delayed retry was a dead-letter cycle: reject → DLX → queue with a TTL → TTL expiry → back to the original queue. The 4.4 documentation keeps the pattern and redirects it: "Quorum queues natively support delayed retry, which is the recommended approach for this use case", because compared with a dead-letter cycle it "does not rewrite the message, lowering resource overhead", "does not risk message loss, unlike at-most-once dead-lettering", and "supports linear back-off per queue and explicit per-message delivery times". Dead-lettering "remains the right tool for messages that cannot be processed at all, for example, those that exceed the delivery limit" ([docs/dlx](https://www.rabbitmq.com/docs/dlx), read 2026-12-26).

---

### 4.4 Per-queue TTL, per-message TTL, and queue expiry

**What they are.** Three different clocks, on three different objects ([docs/ttl](https://www.rabbitmq.com/docs/ttl), read 2026-12-26):

| Clock | Set by | Unit | Behaviour |
|---|---|---|---|
| Per-queue message TTL | `message-ttl` argument or policy (or `x-message-ttl` at declaration) | milliseconds, non-negative integer | "a message that has been in the queue for longer than the configured TTL is said to be *expired*" and is discarded |
| Per-message TTL | publisher's `expiration` property, a **string** holding milliseconds | milliseconds | "since the `expiration` field must be a string, the broker will (only) accept the string representation of the number" |
| Queue TTL | `x-expires` argument or `expires` policy | milliseconds, **positive** integer (cannot be 0) | "how long a queue can be unused before it is automatically deleted"; a queue is unused when it has no consumers, has not been recently redeclared, and `basic.get` has not been invoked for the period |

When both a per-queue and a per-message TTL are present, "the lower value between the two will be chosen". Expiry is a guarantee in one direction only: "The server **guarantees** that expired messages will not be delivered using `basic.deliver` ... Further, the server will try to remove messages at or shortly after their TTL-based expiry." Where removal actually happens differs by type: "Quorum queues dead letter expired messages when they reach the head of the queue"; classic queues do so "when the message reaches the head of the queue" or "when the queue is notified of a policy change that affects it" ([docs/ttl](https://www.rabbitmq.com/docs/ttl), read 2026-12-26).

**What they are not.** Message TTL is not a retention policy and it is not a scheduler. Two documented caveats: expired messages in a classic queue can queue up behind non-expired ones — "resources used by such expired messages will not be freed, and they will be counted in queue statistics" — and "when setting per-message TTL expired messages can queue up behind non-expired ones until the latter are consumed or expired", which is why the documentation says to use queue TTL, purging or deletion "when the need to delete messages to free up resources arises". Also: "Streams do not support expiration", and queue TTL "generally only makes sense for transient (non-durable) classic queues" ([docs/ttl](https://www.rabbitmq.com/docs/ttl), read 2026-12-26).

**TTL 0, and the flag it replaces.** "Setting the TTL to 0 causes messages to be expired upon reaching a queue unless they can be delivered to a consumer immediately. Thus this provides an alternative to the `immediate` publishing flag, which the RabbitMQ server does not support. Unlike that flag, no `basic.return`s are issued, and if a dead letter exchange is set then messages will be dead-lettered" ([docs/ttl](https://www.rabbitmq.com/docs/ttl), read 2026-12-26).

That sentence is the whole answer to the `immediate` question: the AMQP 0-9-1 `immediate` flag is **not supported** by RabbitMQ. This guide found no statement of when it was withdrawn or which version removed it (§16). The `mandatory` flag, by contrast, is supported and is the flag most teams actually want — see below.

### 4.5 mandatory, immediate and unroutable messages

**What `mandatory` is.** A per-message property on publish, defaulting to `false`. With `mandatory=false` and no matching binding, "the message is discarded or republished to an alternate exchange, if any". With `mandatory=true`, "the message will be returned to it. The publisher must have a returned message handler set up in order to handle the return (e.g. by logging an error or retrying with a different exchange)" ([docs/publishers](https://www.rabbitmq.com/docs/publishers), read 2026-12-26).

**What it is not.** It is not a delivery guarantee and it does not change routing. It answers exactly one question — "did this message reach at least one queue?" — and it answers it only to a publisher who wants the answer: the default is silent discard. The cross-broker treatment of this as a loss vector is owned by [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §9.2; the RabbitMQ-specific mechanism is: alternate exchanges capture what a `mandatory=false` publish would otherwise drop ([docs/exchanges](https://www.rabbitmq.com/docs/exchanges)), and quorum queues also support the `x-overflow: reject-publish-dlx` behaviour that dead-letters rejected publishes — except that this specific overflow mode is listed as **not** supported by quorum queues in the feature matrix ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)).

### 4.6 Priority queues, and the quorum caveat

**What it is.** Classic queues support priorities in the range `[0, 255]`, set at declaration with `x-max-priority` (a positive integer in `[1, 255]`); messages carry the `priority` field of `basic.properties` and "larger numbers indicate higher priority" ([docs/priority](https://www.rabbitmq.com/docs/priority), read 2026-12-26). The cost is explicit: "RabbitMQ needs to internally maintain a sub-queue for each priority from 1, up to the maximum value configured for a given queue", so the guidance is "Using a single digit number of priorities is highly recommended for classic queues" and "using from 2 to 4 priorities is highly recommended" (the queues guide phrases the same advice as "between 1 and 10"). Priority cannot be set by policy, "because policies are dynamic ... Priority queues can never change the number of priorities they support after queue declaration" ([docs/priority](https://www.rabbitmq.com/docs/priority); [docs/queues](https://www.rabbitmq.com/docs/queues)).

**The quorum caveat, and it changed in 4.3.** "Strict message priority support for quorum queues is available as of RabbitMQ 4.3. ... quorum queues implement strict priority support with 32 priority levels (0-31): higher priority messages are dispatched ahead of lower priority ones, subject to consumer prefetch and to the returned messages exception. Earlier versions mapped priorities onto two internal buckets (normal and high) with a 2:1 dispatch ratio." Three further details: priorities are clamped to 0–31; "Messages without a `priority` property are treated as priority 4 (classic queues default to 0)"; and "Quorum queues always provide the full 0-31 priority range. There is no opt-in argument: `x-max-priority` applies only to classic queues and is ignored by quorum queues" ([docs/priority](https://www.rabbitmq.com/docs/priority), read 2026-12-26).

**What it is not.** Priority is not fair queuing and not ordering. "Delivery order can slightly vary in practice when a priority queue has competing consumers, requeued deliveries, or automatic requeueing", and for quorum queues "When messages are returned to the queue (via `reject`, `nack`, or `modify`), they do not retain their original priority. Instead, they are added to the returns queue and are requeued in the exact order they were returned, regardless of their priority." There is also an interaction with length limits worth knowing: "Queues which have a max-length set drop messages as usual from the head of the queue to enforce the limit. This means that higher priority messages might be dropped to make way for lower priority ones". And the documentation's first advice is not to use priorities at all: "Use multiple queues instead of one. Single Giant Queue™ is one of the most common anti-patterns around queue use" ([docs/priority](https://www.rabbitmq.com/docs/priority), read 2026-12-26).

### 4.7 Prefetch (QoS), and RabbitMQ's deviation from the spec

**What it is.** `basic.qos` sets the maximum number of unacknowledged deliveries. The default is unlimited: "A value of `0` is treated as infinite, allowing any number of unacknowledged messages" ([docs/consumer-prefetch](https://www.rabbitmq.com/docs/consumer-prefetch), read 2026-12-26). RabbitMQ deliberately deviates from AMQP 0-9-1 in the scope of the limit: the spec says `prefetch_count` is "shared across all consumers on the channel"; RabbitMQ applies it "separately to each new consumer on the channel" (same source).

**What it is not.** Prefetch does not throttle the broker, the exchange or the publisher — it bounds one consumer's in-flight window. Two limits on top of it:

- **Global QoS is deprecated.** "Global (per-channel) QoS prefetch is deprecated and disabled by default starting with RabbitMQ 4.3. Use per-consumer prefetch instead" ([docs/consumer-prefetch](https://www.rabbitmq.com/docs/consumer-prefetch); [docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues)).
- **Quorum queues cap it.** "quorum queues cap consumer prefetch maximum to 2,000 to limit a potentially runaway Raft log growth" ([docs/confirms](https://www.rabbitmq.com/docs/confirms)).

The sizing advice is documented rather than folkloric: "Values in the 100 through 300 range usually offer optimal throughput and do not run significant risk of overwhelming consumers. Higher values often run into the law of diminishing returns", while "Prefetch value of 1 is the most conservative. It will significantly reduce throughput, in particular in environments where consumer connection latency is high" ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26). Also: "The QoS prefetch setting has no effect on messages fetched using the `basic.get` (\"pull API\")". And a broker-wide default can be configured: `rabbit.default_consumer_prefetch` in the advanced configuration file ([docs/consumer-prefetch](https://www.rabbitmq.com/docs/consumer-prefetch)).

### 4.8 Publisher confirms

**What it is.** A protocol extension in which the broker acknowledges to the *publisher* that a message has been accepted. `basic.ack` is sent "when a message has been accepted by all the queues. For persistent messages routed to durable queues, this **means persisting to disk**. For quorum queues, this means that a quorum replicas have accepted and confirmed the message to the elected leader". A channel is put in confirm mode with `confirm.select` and cannot be both transactional and in confirm mode: "A transactional channel cannot be put into confirm mode and once a channel is in confirm mode, it cannot be made transactional" ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26).

**What it is not.** It is not end-to-end. The documentation is blunt about the orthogonality: "**Publisher confirms are not aware of consumers**: they only cover publisher's interactions with node it is connected to, and the queue (or stream) leader replica." Nor are confirms totally ordered: "acknowledgements can arrive in a different order compared to their respective messages. Applications should not depend on the order of acknowledgements when possible." Nor are they synchronous by nature: the broker may also send a `basic.nack` to a publisher "when the broker is unable to handle messages successfully", at which point "the client may choose to re-publish the messages" ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26).

**Why they exist, in the project's own numbers.** The confirms guide explains that the only pre-confirm way to guarantee a message was not lost was AMQP 0-9-1 transactions: "In this case, transactions are unnecessarily heavyweight and decrease throughput by a factor of 250. To remedy this, a confirmation mechanism was introduced" ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26). That "factor of 250" is the only performance figure the confirms page prints, and it is a claim about transactions, not about confirms.

**The scenario the docs use to justify confirms.** A persistent message to a durable queue is consumed, the consumer has not confirmed, the node restarts, and the message is gone — "the restart has caused the broker to lose the message. In order to guarantee persistence, a client should use confirms. If the publisher's channel had been in confirm mode, the publisher would **not** have received an ack for the lost message (since the message hadn't been written to disk yet)" ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26). That is the exact shape of the "durable queue + persistent message is enough" belief, and the reason it is wrong.

**Ack latency.** "`basic.ack` for a persistent message routed to a durable queue will be sent after persisting the message to disk. The RabbitMQ message store persists messages to disk in batches after an interval (a few hundred milliseconds) to minimise the number of `fsync(2)` calls, or when a queue is idle" ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26). The 4.4 documentation gives the interval qualitatively — "a few hundred milliseconds" — and not as a configurable number on that page (§16).

### 4.9 The delivery limit: the poison-message path

**What it is.** A quorum-queue property that bounds how many times a message may be returned before the queue gives up on it. "Starting with RabbitMQ 4.0, the delivery limit for quorum queues defaults to 20" and "The 3.13.x era behavior where there was no limit can be restored by setting `x-delivery-limit=-1`"; it can also be set by the `delivery-limit` policy argument. When exceeded, the message "is either dropped or dead-lettered", with dead-letter reason `delivery_limit` ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues); [docs/dlx](https://www.rabbitmq.com/docs/dlx), read 2026-12-26).

**The 4.3 change that breaks existing poison-message handling.** Before 4.3 the limit was evaluated against `acquired-count`. From 4.3 it is evaluated against `delivery-count`: "unlimited explicit message returns (via `nack` or AMQP 1.0 `modify` with `delivery_failed=false`) are now allowed without counting towards the delivery limit", and "the header `x-acquired-count` has been introduced to track the number of times a message was acquired by a consumer, alongside `x-delivery-count` which tracks the actual number of failed deliveries". The documentation then gives an explicit migration warning: "Applications upgrading from RabbitMQ 4.2 or earlier should review their use of `basic.nack`. Before 4.3, a message requeued using `basic.nack` counted towards the delivery limit. Starting with 4.3, it does not", and "Consumers that use `basic.nack` with the `requeue` flag set to `true` and rely on the delivery limit to dead-letter poison messages should switch to `basic.reject`. Otherwise such messages can be redelivered indefinitely" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), read 2026-12-26).

**What it is not.** It is not a retry scheduler, and the documentation says so: "Rather than relying on the delivery limit to catch problematic messages, use delayed retry" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)). It is also not available on classic queues at all: "Classic queues do not support poison message handling" ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues)). And it is not a count of *deliveries* in the intuitive sense — 4.3 narrowed it to count genuine failures: "the delivery count ... will *only* be incremented for genuine failures such as session/channel crashes or when using the modified outcome with `delivery-failed=true` or `basic.reject` in AMQP 0.9.1" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)).

### 4.10 The delivery acknowledgement timeout

**What it is.** A quorum-queue safeguard for consumers that hold a delivery and never ack it. "Starting with RabbitMQ 4.3, delivery acknowledgement timeouts are only supported by quorum queues." "The default timeout is 30 minutes. Increase it for consumers that legitimately need longer to process a message", and the documented equivalent setting is `consumer_timeout = 1800000` (30 minutes in milliseconds) ([docs/consumers](https://www.rabbitmq.com/docs/consumers), read 2026-12-26).

**What it is not.** It is not a processing deadline the application can rely on quietly: a worker that legitimately processes for longer than the timeout will have its message redelivered while it is still working, because the broker cannot distinguish a slow consumer from a dead one — the same conceptual gap that [nats_guide.md](nats_guide.md) §14 describes for `AckWait`, here with a 30-minute default rather than 30 seconds.

---

## 5. Ordering and Duplicates, and the Question RabbitMQ Does Not Answer

### 5.1 What the documentation actually promises about ordering

Three documents, three levels of claim, and they are consistent.

**The specification's floor.** "Section 4.7 of the AMQP 0-9-1 core specification explains the conditions under which ordering is guaranteed: messages published in one channel, passing through one exchange and one queue and one outgoing channel will be received in the same order that they were sent" ([docs/semantics](https://www.rabbitmq.com/docs/semantics), read 2026-12-26).

**RabbitMQ's stronger claim, since 2.7.0.** "Messages can be returned to the queue using AMQP methods that feature a requeue parameter (`basic.recover`, `basic.reject` and `basic.nack`), or due to a channel closing while holding unacknowledged messages. Any of these scenarios caused messages to be requeued at the back of the queue for RabbitMQ releases earlier than 2.7.0. From RabbitMQ release 2.7.0, messages are always held in the queue in publication order, even in the presence of requeueing or channel closure." And then the qualifier that is the whole section: "With release 2.7.0 and later it is still possible for individual consumers to observe messages out of order if the queue has multiple subscribers. This is due to the actions of other subscribers who may requeue messages. **From the perspective of the queue the messages are always held in the publication order**" ([docs/semantics](https://www.rabbitmq.com/docs/semantics), read 2026-12-26).

**The queues guide's current statement.** "A queue is an ordered collection of messages providing FIFO semantics. When publishing on a single channel, messages are enqueued in publishing order in every queue they are routed to. When publishing happens on multiple connections or channels, their sequences of messages will be routed concurrently and interleaved. Delivery from a queue to consumers proceeds in enqueue order (unless below events occur)." The listed events are exactly two ([docs/queues](https://www.rabbitmq.com/docs/queues), read 2026-12-26):

1. **Message priorities** — "higher-priority messages may be delivered before lower-priority messages".
2. **Multiple active consumers on the same queue** — "the broker still dequeues in FIFO, but any redelivery can change order. Redelivery happens when consumers negatively acknowledge with requeue or a channel/session closes with unacked messages. Redelivered messages are flagged (AMQP 1.0: `first-acquirer=false`, AMQP 0-9-1: `redelivered=true`)".

So the promise is about the **queue**, not about what any consumer sees. That distinction is the answer to "does RabbitMQ preserve order?" — the queue does, and your consumer may not, and both statements are documented.

### 5.2 Where redelivery breaks it

Redelivery is the mechanism that makes at-least-once work, and it is the mechanism that makes ordering unobservable. A requeued message returns to "its original position in its queue, if possible" — but "if not (due to concurrent deliveries and acknowledgements from other consumers when multiple consumers share a queue), the message will be requeued to a position closer to queue head" ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26). "Closer to queue head" is the phrase to read twice: a requeued message can arrive *earlier* than messages that were published after it, which is ordering-breaking by design, and it arrives with `redelivered=true`.

The recipe the documentation gives for preserving order is precise, and it is worth printing because it is stricter than most designs ([docs/queues](https://www.rabbitmq.com/docs/queues), read 2026-12-26):

- **Option 1: use a stream.** "A stream is an immutable append-only log. Each message gets its offset assigned at publish-time. This offset never changes. Multiple consumers can process messages from the same stream concurrently without affecting ordering." Stream filtering can split work so "different consumers process disjoint subsets of the stream while preserving order within each subset."
- **Option 2: a queue with a single active consumer.** "Enable Single Active Consumer so only one consumer receives messages at a time. (Alternatively, run one consumer per queue.) If your consumers return messages to the queue, make sure they return those messages in the order they received them. For quorum queues, set a delivery limit. This ensures messages are requeued at the front of the queue. AMQP 0-9-1: don't use `basic.get`. When stopping a consumer, prefer closing the channel over `basic.cancel`." And for per-entity parallelism: "you can use the `x-modulus-hash` exchange to partition messages across multiple queues, each with a single active consumer."

### 5.3 Competing consumers, precisely

RabbitMQ dispatches queue entries to whichever consumer has capacity (bounded by prefetch). Two consequences follow, and they are consequences of the design, not defects:

- **Processing order is not FIFO.** With three consumers and prefetch 10, up to thirty deliveries are in flight; whichever consumer finishes first takes the next one. Message *N+1* can be processed before message *N*. The queue's internal order is intact; the processing order is not.
- **Prefetch multiplies the window.** This is why the documentation's per-consumer prefetch recommendation is 100–300 rather than 1 ([docs/confirms](https://www.rabbitmq.com/docs/confirms)) — throughput and determinism are traded against the same number.

For a bank, the practical rule is: if messages for one account must be processed in order, they must be *addressed* so that only one consumer sees them (a queue per key, a `x-modulus-hash` exchange, or a single active consumer). Queue-level FIFO across competing consumers is not that guarantee.

### 5.4 The at-least-once answer

At-least-once in RabbitMQ is not a setting; it is three settings and a discipline:

1. **Publisher side:** a confirm-mode channel and a publisher that treats "no confirm" as "unknown, retry" — because "a RabbitMQ node can lose persistent messages if it fails before said messages were written to disk" ([docs/confirms](https://www.rabbitmq.com/docs/confirms)).
2. **Durability side:** durable queues and persistent messages (`delivery_mode=2`); "In environments and use cases where durability is important, applications must use durable queues *and* make sure that publishers mark published messages as persisted" ([docs/queues](https://www.rabbitmq.com/docs/queues)).
3. **Consumer side:** manual acknowledgements, so an unacked message is requeued on channel or connection loss ([docs/confirms](https://www.rabbitmq.com/docs/confirms)).

At-most-once is the same system with automatic acknowledgement, and the documentation states the trade honestly: "This mode trades off higher throughput (as long as the consumers can keep up) for reduced safety of delivery and consumer processing" ([docs/confirms](https://www.rabbitmq.com/docs/confirms)).

### 5.5 Is there any exactly-once claim?

**No.** This is the plain answer, and it is documented rather than inferred:

- The AMQP 1.0 limitations section of the AMQP guide lists, among the features "RabbitMQ does not support": `"exactly once" delivery`, `resuming deliveries`, `Transactions`, and link recovery ([docs/amqp](https://www.rabbitmq.com/docs/amqp), read 2026-12-26).
- The transactions guide describes the AMQP `tx` class as "closer to providing a 'batching' feature than ACID capabilities known from the database world": transactions "only apply to publishes and acks"; "no requeuing of consumed messages takes place on rollback"; and "for acknowledgements, the receipt of a `tx.commit-ok` is an indicator that the acknowledgements have been received by the server, *not* that they have been processed, persisted, etc. Consequently it is possible for a subsequent server-side failure to 'resurrect' the acknowledged messages, and for consuming clients to receive them again" ([docs/semantics](https://www.rabbitmq.com/docs/semantics), read 2026-12-26).
- The one "effectively-once" sentence found in the documentation is stream-specific and conditional: a read-process-write loop using the offset of a source stream message as the publishing ID "makes a read-process-write loop effectively-once (what other systems call exactly-once)" — and stream deduplication "is not activated by default in the stream client libraries the RabbitMQ team maintains" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26).

So: **RabbitMQ is at-least-once, or at-most-once if you choose auto-ack. There is no exactly-once claim, in the product or in the documentation, and the documentation says so in two separate places.**

---

## 6. Queues in the 4.x Era: Classic, Quorum and the End of Mirroring

RabbitMQ 4.x did something unusual for a mature product: it removed the replication feature most existing estates were using, and told everyone to move. Understanding what replaced what is the difference between a defensible design and a 3.13-shaped one.

### 6.1 Classic queues: still the default, no longer replicated

**What a classic queue is now.** "A RabbitMQ classic queue (the original queue type) is a versatile queue type suitable for use cases where data safety is not a priority because the data stored in classic queues is not replicated. Classic queues use the **non-replicated** FIFO queue implementation." "Classic queues is a non-replicated queue type starting with RabbitMQ 4.0. Quorum queues and streams provide a better alternative when high availability and data safety is required." Classic queues remain "the default queue type as long as the default queue type is not overridden for the virtual host" ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues), read 2026-12-26).

**The v1/v2 storage question, answered.** "Classic queues use the version 2 storage implementation. **Version 1 is no longer supported.**" The dates and the mechanism: "The index in version 2 only uses segment files and only loads messages from disk when necessary. ... Version 2 does not embed messages in its index, instead a per-queue message store is used. Version 2 was added in **RabbitMQ 3.10.0** and was significantly improved in **RabbitMQ 3.12.0**. Version 1 queues are no longer supported starting with **RabbitMQ 4.0**" ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues), read 2026-12-26). The practical meaning: there is no v1/v2 choice to make on a supported release — there is one implementation, and a pre-4.0 estate migrated to it before it could upgrade.

**Where the bytes go.** An on-disk index plus a per-queue message store; larger messages go to a per-vhost shared message store. "Both persistent and transient messages are always persisted to disk except when: the queue is declared as transient or messages are transient; messages are smaller than the embedding threshold (defaults to 4096 bytes); the queue is short (queues may keep up to 2048 messages in memory at most, depending on the consumer delivery rate)". The memory footprint is bounded by that 2048-message window, and "Classic queues keep up to 2048 messages in memory, depending on the consumer delivery rate. Larger messages are not read into memory until the moment when they have to be sent to consumers" ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues), read 2026-12-26). Version 2 expects a large file-descriptor limit — the index keeps up to 4 handles, the per-queue store 1 plus one while flushing, so "each queue needs up to 6 file descriptors available to properly function, in theory" — and the per-queue store uses "up to 1MB of memory by default (512KB in the write buffer and 512KB in a cache)" ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues)).

**A 4.4 storage detail with an upgrade consequence.** "Starting with RabbitMQ 4.4, new shared-store files use the `.sqs` format. Existing `.rdq` files remain readable and are not rewritten automatically. A node with `.sqs` files cannot be downgraded to RabbitMQ 4.3 or earlier" ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues), read 2026-12-26). That is a one-way door in the 4.4 upgrade, and it belongs in the change record.

**Two deprecations you will meet on 4.3+.** "Global QoS prefetch is deprecated and disabled by default starting with RabbitMQ 4.3" and "Non-durable, non-exclusive classic queues are also deprecated and disabled by default starting with RabbitMQ 4.3. Use durable queues or exclusive queues instead" ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues); [docs/production-checklist](https://www.rabbitmq.com/docs/production-checklist)). The deprecated-features subsystem can tell you whether a cluster uses them: `rabbitmq-diagnostics check_if_any_deprecated_features_are_used` — with the caveat that "it is possible to detect if classic queue mirroring is used. However it is not for global QoS" ([docs/deprecated-features](https://www.rabbitmq.com/docs/deprecated-features), read 2026-12-26).

**What classic queues do that quorum queues do not.** Exclusivity, non-durable queues, per-message persistence, and consumer exclusivity are all classic-only; queues can be transient. Classic queues also support priorities in the `[0, 255]` range with `x-max-priority`, and DLX except at-least-once dead-lettering, but not poison-message handling ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues); [docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues)).

### 6.2 Quorum queues: the replicated default

**What it is, and why it exists.** "The RabbitMQ quorum queue is a modern queue type which implements a durable, replicated queue based on the Raft consensus algorithm and should be considered the default choice when needing a replicated, highly available queue. Quorum queues are designed for data safety as well as reliable and fast leader election properties that ensure high availability even during upgrades or other turbulence" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), read 2026-12-26). A quorum is "an agreement between a majority of members (`(N/2)+1` where `N` is the total number of system participants)"; applied to a queue, "the majority of queue members (leader and followers) agree on the exact state of the queue and its contents" (same source). They arrived in RabbitMQ 3.8.0 along with the `ra` Raft library, feature flags, single active consumer, built-in Prometheus support and the OAuth 2 backend ([v3.8.0](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v3.8.0)).

**When the docs say to use them.** "The intended use of quorum queues is in topologies where queues typically exist for a long time, need high availability and are critical to certain aspects of an application's architecture. Examples of good use cases would be incoming orders in a sales system or votes cast in an electoral system." And the counter-list, which is as useful: "Stock tickers, instant messaging systems and RPC reply queues benefit less or not at all." Also: "For use cases that need replication and repeatable reads (e.g. fan-out notifications), streams may be a better option than quorum queues" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), read 2026-12-26).

**When the docs say not to use them.** Exactly five conditions are listed: "Temporary queues: transient or exclusive queues, high queue churn (declaration and deletion rates)"; "Lowest possible latency: the underlying consensus algorithm has an inherently higher latency due to its data safety features"; "When data safety is not a priority (e.g. applications do not use manual acknowledgements and publisher confirms are not used)"; "Very long queue backlogs (5M+ messages) (streams are likely to be a better fit)"; "Large fanouts: (streams are likely to be a better fit)" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), read 2026-12-26).

**The differences that bite.** From the documented feature matrix and behaviour sections ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), read 2026-12-26):

| Property | Classic | Quorum |
|---|---|---|
| Non-durable queues / exclusivity | yes | **no** |
| Message replication | no | yes |
| Per-message persistence | per message | **always** |
| Membership changes | no | semi-automatic (continuous membership reconciliation) |
| Queue TTL | yes | "partially (lease is not renewed on queue re-declaration)" |
| Queue length limits | yes | yes, "except `x-overflow: reject-publish-dlx`" |
| Keeps messages in memory | up to 2048 messages | "never" |
| Message priority | yes, `[0, 255]` | "yes, strict" (0–31 from 4.3) |
| Single active consumer | yes | yes |
| Consumer exclusivity | yes | **no** ("use Single Active Consumer") |
| Poison-message handling / delivery limit | no | yes (default 20) |
| At-least-once dead-lettering | no | yes |

**The poison-message path, end to end.** A message returns more times than the delivery limit → it is dead-lettered with reason `delivery_limit` if a DLX is configured, or dropped if not → with a DLX, the dead-letter copy carries `x-first-death-reason: delivery_limit` and, if policy sets one, the retry queue holds it for a TTL. The count only increments for genuine failures since 4.3 (channel/session crashes, `basic.reject`, AMQP 1.0 `modified` with `delivery_failed=true`) and not for `basic.nack` with `requeue=true` ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues); [docs/dlx](https://www.rabbitmq.com/docs/dlx)).

**Data safety is not durability against disk loss.** Quorum queues "never keep messages in memory" and rely on the Raft log, but they require durable storage to behave: "Modern RabbitMQ features, such as Khepri, quorum queues and streams, are designed for durable storage only. ... Quorum queue and stream replicas hosted on restarted nodes that use transient storage will have to perform a full sync of the entire data set on the leader replica" ([docs/production-checklist](https://www.rabbitmq.com/docs/production-checklist), read 2026-12-26). A quorum queue on an ephemeral volume is a queue that can empty itself into a full resync.

### 6.3 Mirroring: deprecated in 2021, removed in 2024

**The verified statement, twice.** "Quorum queues and streams are the two replicated data structures available. **Classic queue mirroring was removed starting with RabbitMQ 4.0**" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), read 2026-12-26). And, in the same page's performance section: "classic mirrored queues (deprecated in 2021, removed in 2024 for RabbitMQ 4.0)" (same source).

**What the migration path is.** For a 3.13 estate still on mirrored classic queues, the documentation's route is a blue-green deployment, not an in-place conversion: the 4.x upgrade path table does not include a 3.13-with-mirroring direct hop, the quorum-queues guide carries a "Migrating from RabbitMQ 3.13.x with Mirrored Classic Queues to Quorum Queues Using Blue-Green Deployment" section, and the upgrade guide says "RabbitMQ `3.13.x`, `4.0.x`, and `4.1.x` users must first upgrade to `4.2.x` before performing a rolling upgrade to `4.3.x` or `4.4.x`" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues); [docs/upgrade](https://www.rabbitmq.com/docs/upgrade), read 2026-12-26).

**And a practice to stop repeating.** Any design note that says "declare the queue with `x-ha-policy: all`" is describing a feature that has not existed for two major releases. On 4.4 the equivalent decision is `x-queue-type: quorum` (set at declaration, or as the vhost's default queue type), or `x-queue-type: stream` for fan-out and replay. Because queue type "must be provided by a client at declaration time; it cannot be set or changed using a policy" ([docs/streams](https://www.rabbitmq.com/docs/streams)), and a redeclaration with a different `x-queue-type` raises `406 PRECONDITION_FAILED` unless the property equivalence check is relaxed ([docs/queues](https://www.rabbitmq.com/docs/queues)), this is a change that has to be made in application code — which is exactly why the migration guidance is blue-green.

### 6.4 The recommendation, in one table

| If the requirement is… | Use | Because |
|---|---|---|
| Work that must survive node loss and is critical to correctness | **quorum queue** | Raft-replicated, delivery limit, at-least-once dead-lettering, fast leader election |
| Work where data safety is not a priority, or transient/exclusive/RPC reply queues, or very high queue churn | **classic queue** | non-replicated, cheapest per queue, supports exclusivity and non-durable queues |
| Fan-out to many consumers, replay, a backlog in the millions, or offset-addressed reads | **stream** | non-destructive consumption, offset model, throughput and backlog design goals (§7) |

Source for the conditions: [docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), [docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues), [docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26.

---

## 7. Streams: A Log Inside the Same Broker

### 7.1 What a stream is

"RabbitMQ Streams is a persistent replicated data structure that can complete the same tasks as queues: they buffer messages from producers that are read by consumers. However, streams differ from queues in two important ways: how messages are stored and consumed. Streams model an append-only log of messages that can be repeatedly read until they expire. Streams are always persistent and replicated. A more technical description of this stream behavior is 'non-destructive consumer semantics'." To read, "one or more consumers subscribe to it and read the same messages as many times as they want" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26).

It is declared the way every other queue type is declared — `x-queue-type` set to `stream` — and it "remains an AMQP 0.9.1 queue, so it can be bound to any exchange after its creation". Consumers get at it either through an AMQP 0.9-1 client or "through a dedicated binary protocol plugin and associated client(s)", which the documentation calls "**highly recommended** ... as it provides access to all stream-specific features and offers best possible throughput" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26).

The documentation is explicit that this is an addition, not a replacement: "streams were not introduced to replace queues but to complement them."

### 7.2 Why it was built: the four use cases the docs name

"The streams were developed to initially cover 4 messaging use-cases that existing queue types either can not provide or provide with downsides" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26):

1. **Large fan-outs.** Without streams, "users currently have to bind a dedicated queue for each consumer ... Streams will allow any number of consumers to consume the same messages from the same queue in a non-destructive manner, negating the need to bind multiple queues. Stream consumers will also be able to read from replicas allowing read load to be spread across the cluster."
2. **Replay (time-travelling).** "As all current RabbitMQ queue types have destructive consume behaviour, i.e. messages are deleted from the queue when a consumer is finished with them, it is not possible to re-read messages that have been consumed. Streams will allow consumers to attach at any point in the log and read from there."
3. **Throughput.** "No persistent queue types are able to deliver throughput that can compete with any of the existing log based messaging systems. Streams have been designed with performance as a major goal."
4. **Large backlogs.** "Most RabbitMQ queues are designed to converge towards the empty state and are optimised as such and can perform worse when there are millions of messages on a given queue."

Read that list again as an argument: all four are things a queue cannot do, or does badly, *because it is a queue*. The stream is RabbitMQ's own admission that the primitive has a boundary — and it is the strongest evidence for the "RabbitMQ wants to be Kafka too" objection in §13.

### 7.3 The offset model

**Offsets are assigned at publish time and never change.** "A stream is an immutable append-only log. Each message gets its offset assigned at publish-time. This offset never changes" ([docs/queues](https://www.rabbitmq.com/docs/queues), read 2026-12-26).

**A consumer chooses where to attach** with the `x-stream-offset` consumer argument; if unspecified "the consumer will start reading from the next offset written to the log after the consumer starts". The supported values ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26):

| Value | Meaning |
|---|---|
| `first` | the first available message in the log |
| `last` | the last written "chunk" of messages (a chunk is "a batch of messages made of several to a few thousands of messages, depending on the ingress") |
| `next` | same as not specifying an offset |
| a number | an exact offset; out-of-range offsets "clamp to either the start or end of the log" |
| a timestamp | a point in the stream by message arrival time (not application timestamps); with AMQP 0.9.1 the timestamp is POSIX time with one-second accuracy, and consumers attach at a chunk boundary |
| an interval | a relative time, using the same specification as `x-max-age` |

**Consumption is credit-based.** "consumption requires QoS prefetch to be set. The acks work as a credit mechanism to advance the current offset of the consumer" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26). That is an important mechanical difference from a queue: an ack on a stream does not delete anything; it moves a cursor.

**Offset tracking.** "When using the broker provided offset tracking features (currently only available when using the Stream plugin) offsets are persisted in the stream itself as non-message data. This means that as offset persistence is requested the stream will grow on disk by some small amount per offset persistence request." A management-UI quirk follows from the same design: "offset tracking information is also counted as messages, making the message count artificially larger than it is" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26).

### 7.4 Retention, and the defaults that matter

Streams have no TTL and no queue-length limit in the queue sense; they have **retention** ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26):

- `max-age` (units `Y, M, D, h, m, s`, e.g. `7D`) and `max-length-bytes` (total size in bytes). "These can be combined ... The policy takes precedence over queue arguments." Default for both: **not set** — which the page states as "Default: not set", and the same page notes "the log will grow indefinitely until the disk runs out" unless retention is configured.
- `x-stream-max-segment-size-bytes`: "A stream is divided up into fixed size segment files on disk. This setting controls the size in bytes of these. Default: 500000000 bytes." Retention "is evaluated on per segment basis", and "The stream will always leave at least one segment in place as long as the segment contains at least one message."
- `x-stream-filter-size-bytes`: the size of the Bloom filter used for filtering; "must be between 16 and 255. Default: 16 bytes."

**Inherited from the node, not the stream:** a stream "will create a stream with a replica on each configured RabbitMQ node" unless `x-initial-cluster-size` controls "how many rabbit nodes the initial stream cluster should span"; membership is manual — "Replicas of a stream are explicitly managed by the operator" via `rabbitmq-streams add_replica` / `delete_replica`; and adding a replica "cannot be made entirely safe at the current time" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26).

**The durability caveat, in the docs' own words.** "Streams replicate data across multiple nodes and publisher confirms are only issued once the data has been replicated to a quorum of stream replicas. Streams always store data on disk, however, they do not explicitly flush (fsync) the data from the operating system page cache to the underlying storage medium, instead they rely on the operating system to do as and when required. This means that an uncontrolled shutdown of a server could result in data loss for replicas hosted on that node" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26). A quorum-confirmed stream message is a promise about nodes, not about platters.

### 7.5 Super streams

"Super streams are a way to scale out by partitioning a large stream into smaller streams. They integrate with single active consumer to preserve message order within a partition. Super streams are available starting with RabbitMQ 3.11." The topology "is based on the AMQP 0.9.1 model, that is exchange, queues, and bindings between them", and can be created with `rabbitmq-streams add_super_stream invoices --partitions 3`. The documentation's warning is worth repeating because it is the honest boundary of the feature: "Super streams add complexity compared to individual streams, so they should not be considered the default solution for all use cases involving streams. Consider using super streams only if you are sure you reached the limits of individual streams" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26).

Single active consumer for streams is the other ordering tool: "available in RabbitMQ 3.11 and more. It provides exclusive consumption and consumption continuity on a stream ... Messages are processed in order: there is only one consumer at a time" (same source).

### 7.6 Publish-side deduplication, the one "effectively-once" in the product

"RabbitMQ Stream can detect and filter out duplicated published messages, based on 2 client-side elements: the *producer name* and the *message publishing ID*." The producer name "must be unique for a given stream"; the publishing ID "is a strictly increasing sequence ... it can have gaps in the sequence ... it does not have to start at 0". Mechanically: "The broker keeps track of the highest publishing ID sent for a given named producer on a given stream (the 'limit'). The broker will filter out any outbound message with a publishing ID less than or equal to this limit. It will send a confirmation though, telling the producer the message has been taken into account and should not be sent again." And: "Deduplication is not activated by default in the stream client libraries the RabbitMQ team maintains" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26).

The documented misuse case is the one to internalise: because the broker "keeps only track of the highest publishing ID, not of each individual publishing ID", a producer that publishes ID 10 and then ID 4 will have 4 silently filtered — "Deduplication does not cover this case." This is a publish-side, per-producer high-water mark, not a dedupe store of seen keys.

### 7.7 What a stream is not, and when a bank should still reach for Kafka

Streams do not have: TTL, queue-length limits, message priority, consumer priority, dead-letter exchanges, exclusivity, non-durable operation, or poison-message handling; they do not react to memory alarms ("no (uses minimal RAM)") and they do not support global QoS — an attempt "will return a channel error" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26). They are disk-I/O heavy: "As streams persist all data to disks before doing anything it is recommended to use the fastest disks possible. Due to the disk I/O-heavy nature of streams, their throughput decreases as message sizes increase. Just like quorum queues, streams are also affected by cluster sizes" (same source).

So when should a bank still reach for Kafka? Two honest answers, framed against what this guide verified:

1. **When the record is the product.** A stream is RabbitMQ's log, but its retention is segment-trimmed by age or bytes, its membership is operator-managed, and its identity is a queue inside a broker whose other 90% is destructive. If the platform's contract is "we keep N days of events and any number of teams read them independently", that is the log-native design point, and [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §3.3 already states the division of labour: "RabbitMQ wins for task queues, RPC, work distribution, and flexible routing where messages are consumed and done. Kafka wins for event streaming, replay, multi-consumer logs, and stream processing."
2. **When the ecosystem is the requirement.** Consumer groups, connectors, stream processing, schema registries and compaction are argued in the sibling guide's taxonomy; this guide does not re-litigate them (see [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §3.12–§3.13 for the four-way summary and the "RocketMQ/NATS/Kinesis streams" rows).

Conversely, streams are the right answer when the requirement is local and bounded: a 50-consumer fan-out of the same notification; a three-day replay window for a service that needs to re-read after a bad deploy; a backlog that exceeds the quorum queue's documented 5M-message discomfort zone; and — the case that is unique to RabbitMQ — an existing AMQP estate that wants retention without introducing a second broker into the topology.

---

## 8. Clustering and High Availability: What Replicates and What Does Not

### 8.1 What a cluster is

"A RabbitMQ cluster is a logical grouping of one or more (three, five, seven, or more) nodes, each sharing users, virtual hosts, queues, streams, exchanges, bindings, runtime parameters and other distributed state." Nodes are identified by node names — a prefix (usually `rabbit`) plus hostname, e.g. `rabbit@node1.messaging.svc.local` — and "In a cluster, nodes identify and contact each other using node names", so the hostname part of every node name must resolve. The node name comes from `RABBITMQ_NODENAME`; FQDNs require `RABBITMQ_USE_LONGNAME`. "Why it's important to use an odd number of nodes and **two-cluster nodes are strongly discouraged**" is listed as a topic of the clustering guide itself ([docs/clustering](https://www.rabbitmq.com/docs/clustering), read 2026-12-26).

Ports that must be open for clustering and replication ([docs/clustering](https://www.rabbitmq.com/docs/clustering), read 2026-12-26):

| Port | Purpose |
|---|---|
| 4369 | `epmd`, the helper discovery daemon used by nodes and CLI tools |
| 6000–6500 | RabbitMQ Stream replication |
| 25672 | inter-node and CLI communication (Erlang distribution server port), computed as AMQP port + 20000 by default |

Nodes authenticate to each other with "a pre-shared secret" (the Erlang cookie) "typically installed by deployment automation tools" ([docs/distributed](https://www.rabbitmq.com/docs/distributed), read 2026-12-26). That is the first appearance of a theme reused in §13: the cluster's trust model is an Erlang concept, and the CLI's is the same shared secret.

**What replication means for clients.** "A client connecting to any node in a cluster can use all non-exclusive queues in the cluster, even if they are not located on that node" ([docs/distributed](https://www.rabbitmq.com/docs/distributed), read 2026-12-26). That sentence is the whole client story of clustering, and it is also the reason people assume more replication than exists.

### 8.2 The metadata store, and the Mnesia-to-Khepri change

**The verified statement.** "The metadata store is the database where RabbitMQ records everything except queue and stream messages: users and permissions in the internal authentication backend; virtual hosts; topology: exchanges, queues, streams, bindings; runtime parameters; policies. In a cluster, the metadata store replicates this information across all RabbitMQ nodes." And: "RabbitMQ uses **Khepri**, a metadata store developed by the RabbitMQ team. **Khepri is the only supported metadata store starting with RabbitMQ 4.3.** It replaced Mnesia, the metadata store used by earlier releases. Like quorum queues and streams, Khepri uses the Raft consensus algorithm. A majority of cluster nodes must be available for metadata updates and cluster membership changes" ([docs/metadata-store](https://www.rabbitmq.com/docs/metadata-store), read 2026-12-26).

**So the version answer is: 4.3.** Not 4.0, not 4.2 — "starting with RabbitMQ 4.3". The clustering guide's own banner confirms the guide's focus: "This guide now primarily targets Khepri, the new metadata store in RabbitMQ 4.x" ([docs/clustering](https://www.rabbitmq.com/docs/clustering), read 2026-12-26).

**The migration story, as far as the docs state it.** Two facts are documented and they point in opposite directions from what people assume:

- "RabbitMQ 3.13 included experimental support for Khepri. However, major changes had to be introduced since then, leading to incompatibilities between Khepri support in 3.13 and 4.x. Therefore, RabbitMQ 3.13 with Khepri enabled **cannot** be upgraded to 4.x. Blue-Green Deployment can still be used in this situation, since technically it is not an upgrade, but rather a migration to a fresh cluster" ([docs/upgrade](https://www.rabbitmq.com/docs/upgrade), read 2026-12-26).
- Feature flags gate the rest: "All stable feature flags must be enabled, **before** a rolling upgrade, or the upgrade may fail", and "All feature flags become mandatory (graduate) at some point. For example, RabbitMQ 4.2 requires feature flags introduced in the 3.13 series to be enabled prior to the upgrade, RabbitMQ 4.3 requires all feature flags from 4.2 to be enabled, and so on" ([docs/upgrade](https://www.rabbitmq.com/docs/upgrade); [docs/feature-flags](https://www.rabbitmq.com/docs/feature-flags), read 2026-12-26).

This guide did not read a dedicated Mnesia→Khepri in-place migration procedure, and it will not invent one: the migration chapter that is documented is the cluster-upgrade path (rolling, blue-green or grow-then-shrink), and the 3.13-with-Khepri case is explicitly a blue-green migration. The gap is recorded in §16.

**The metadata store is a second quorum.** That is the practical consequence: a 3-node cluster has, in effect, three Raft groups to keep healthy — the metadata store, each quorum queue, and each stream — and "a majority of cluster nodes must be available for metadata updates and cluster membership changes" ([docs/metadata-store](https://www.rabbitmq.com/docs/metadata-store)). A cluster that has lost quorum cannot even create a vhost.

### 8.3 What happens on node loss

**Quorum queues.** "A quorum queue requires a quorum of the declared nodes to be available to function. When a RabbitMQ node hosting a quorum queue's *leader* fails or is stopped another node hosting one of that quorum queue's *follower* will be elected leader and resume accepting operations. Failed and rejoining followers will automatically resume log replication at the point they left off which means there is no special 'catch-up' process needed and there is no impact on leader availability as was the case with classic mirrored queues" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), read 2026-12-26).

The documented fault-tolerance table is the one to quote to a change board, because it shows that a two-node cluster buys nothing ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), read 2026-12-26):

| Cluster node count | Tolerated node failures | Tolerant to a network partition |
|---|---|---|
| 1 | 0 | not applicable |
| 2 | **0** | no |
| 3 | 1 | yes |
| 4 | 1 | yes if a majority exists on one side |
| 5 | 2 | yes |
| 7 | 3 | yes |
| 9 | 4 | yes |

"RabbitMQ clusters with fewer than three nodes do not benefit fully from the quorum queue guarantees", even-sized clusters "do not benefit from having quorum queue members spread over all nodes", "Performance tails off quite a bit for quorum queue node sizes larger than 5. We do not recommend running quorum queues on more than 7 RabbitMQ nodes", and "The default quorum queue size is 3 and is controllable using the `x-quorum-initial-group-size` queue argument" (same source).

Two further guarantees, stated with their limits: "A message that was successfully confirmed back to the publisher using the publisher confirms feature should not be lost as long as at least a majority of RabbitMQ nodes hosting the quorum queue are not permanently made unavailable. Generally quorum queues favours data consistency over availability." And: quorum queues "cannot provide any safety guarantees for messages that have not been confirmed to the publisher ... Such messages could be lost 'in flight', in an operating system buffer or otherwise fail to reach the target node or the queue leader." If the quorum is lost permanently — "say if 2 out of 3 RabbitMQ nodes are permanently lost" — "the queue is permanently unavailable and will need to be force deleted and recreated" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), read 2026-12-26). On testing: quorum queues "pass a refactored and more demanding version of the original Jepsen test", which "runs continuously to spot possible regressions" (same source).

The operator-facing pre-flight check is `rabbitmq-diagnostics check_if_node_is_quorum_critical`: it "exits with a non-zero code if any of the internal components, quorum queues or stream queues will lose online quorum should the target node be shut down" ([docs/upgrade](https://www.rabbitmq.com/docs/upgrade), read 2026-12-26).

**Classic queues.** "Queues may be located on a single node, or replicate their content for higher availability" — classic queues take the first option, since "the data stored in classic queues is not replicated" ([docs/distributed](https://www.rabbitmq.com/docs/distributed); [docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues), read 2026-12-26). ⚠ The consequence is an inference but a short one: a durable classic queue's contents live on exactly one node, so if that node's storage is lost — not merely stopped, but lost — there is no other node holding a copy to fail over to. Stopping a node also removes its transient queues and semi-durable bindings ([docs/exchanges](https://www.rabbitmq.com/docs/exchanges)). An estate that upgraded from 3.13 to 4.x therefore lost a replication feature it had before: the mirrored classic queue (§6.3). That is the single most consequential change in 4.x and the one most likely to appear in an incident review.

**Streams.** Same quorum arithmetic: "a stream with three replicas can tolerate one node failure without losing availability. A stream with five replicas can tolerate two, and so on" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26).

### 8.4 What "high availability" means here, and how it differs

In a replicated log, HA is a property of a partition: a leader per partition, an ISR, and consumer offsets that outlive any broker. In RabbitMQ, HA is a property of **each individual queue**, expressed as a Raft group whose leader is chosen per queue, plus a separate Raft group for metadata, plus a client that is expected to reconnect to another node. Three differences follow and they are not marketing differences:

1. **HA is per queue, and so is its cost.** A cluster with 5,000 quorum queues has 5,000 leaders to place and 5,000 Raft logs to feed. The documentation's "review the topology" advice at ~5000 ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)) is the operational form of that arithmetic.
2. **A client is not a member of the quorum.** In a log system the consumer group's offsets live in the log; in RabbitMQ the delivery state lives in the queue and the *un*acked state lives in a channel that dies with the connection, which is why "any delivery (message) that was not acked is automatically requeued when the channel ... is closed" ([docs/confirms](https://www.rabbitmq.com/docs/confirms)). HA therefore means "the queue survives and the work is redelivered", not "the in-flight work resumes".
3. **A cluster is a single logical broker, and scale-out beyond it is a different product.** "A cluster forms a single logical broker ... All nodes connect to all other nodes in both directions", and things that must span unreliable networks are federation or shovel instead ([docs/distributed](https://www.rabbitmq.com/docs/distributed), read 2026-12-26).

### 8.5 Disaster recovery realities, without becoming a DR guide

Two mechanisms, one table, and one sentence about what each is for ([docs/distributed](https://www.rabbitmq.com/docs/distributed); [docs/federation](https://www.rabbitmq.com/docs/federation); [docs/shovel](https://www.rabbitmq.com/docs/shovel), read 2026-12-26):

| | Clustering | Federation | Shovel |
|---|---|---|---|
| What it links | nodes into one logical broker | exchanges and/or queues across brokers | a source queue to a destination (exchange, queue) |
| Link requirement | "reasonably reliable LAN links"; all-to-all | "unreliable WAN links"; AMQP 0-9-1 (optionally TLS), "no O(n²) connections" required | client connections; AMQP 0.9.1 and 1.0; "the source and destination do not have to use the same protocol" |
| Emphasises | "Consistency and Partition Tolerance (CP)" | "Availability and Partition Tolerance (AP)" | availability of movement, acknowledgements on both ends |
| Versions | must be compatible | "can run different (and incompatible in certain ways) versions" | "may run on different versions of RabbitMQ" |
| Failure semantics | quorum | federated exchanges forward a message "only once" by default, and "if a message would not be routed to a queue after reaching the federated exchange, it will not be forwarded in the first place"; queue federation moves messages only "if the upstream has no local consumers" | "Moves messages unconditionally"; "Messages rejected by the destination will be requeued in the case of AMQP 0-9-1 and local shovels. For AMQP 1.0, messages rejected by the destination will be dropped" |
| Admin surface | `rabbitmqctl join_cluster`, peer discovery plugins (DNS, AWS, Kubernetes, Consul, etcd), config file | upstreams, upstream sets and policies (HTTP API "does not support management of upstream sets"); plugin must be enabled on both sides and on all nodes of a cluster | dynamic shovels (runtime parameters, the modern default) or static shovels (`advanced.config`, node restart); local shovels added in 4.2 |

The honest DR statement is this: **RabbitMQ replication stops at the cluster boundary.** Federation and shovel move copies at the message level, with their own latency, their own failure semantics and their own configuration, and neither is a synchronous replica of a queue. If the requirement is "the queue must survive the loss of an entire site with zero message loss", that requirement is not satisfied by a three-node cluster in one site, and this guide is not the place to design around it — the pattern is to make the downstream durable (the idempotency key and the database of §14) and treat the broker as transport. The wider failure-domain argument is owned by [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) §3.

---

## 9. Multi-tenancy and Security: Vhosts, Permission Triples and the Regex Model

### 9.1 Virtual hosts as the isolation boundary

"RabbitMQ is a multi-tenant system: connections, exchanges, queues, bindings, user permissions, policies and some other things belong to **virtual hosts**, logical groups of entities." Unlike Apache virtual hosts, "virtual hosts are created and deleted using `rabbitmqctl` or the HTTP API instead" of the configuration file. A connection selects one vhost at authentication time; "Connections to a vhost can only operate on exchanges, queues, bindings, and so on in that vhost", and "Interconnection" of a queue and an exchange in different vhosts "is only possible when an application connects to two vhosts at the same time" — the Shovel plugin being the documented example ([docs/vhosts](https://www.rabbitmq.com/docs/vhosts), read 2026-12-26).

The isolation claim is stated with unusual care, and the care is the point: "Virtual hosts, permissions and limits provide **soft isolation**: tenants are assumed not to be malicious, and isolation protects them from each other's mistakes, not from attacks." And then the explicit list of what is *not* isolated ([docs/vhosts](https://www.rabbitmq.com/docs/vhosts), read 2026-12-26):

- "all virtual hosts in a cluster share the memory, CPU and disk of its nodes, as well as the metadata store";
- limits, resource alarms and flow control "help protect tenants from an application that, for example, publishes faster than consumers can keep up, never acknowledges deliveries or leaks connections. They are not designed to protect against a tenant that maliciously crafts input to exhaust shared resources";
- "For tenants that do not trust each other, hard isolation with a separate cluster for each tenant is recommended. Separate clusters also prevent one tenant's workload from affecting the latency and throughput of another's."

**What a vhost does not isolate**, and the documentation says so in the same paragraph: memory, CPU and disk, and the metadata store, all of which every vhost in the cluster shares; the cluster-wide resource alarms, so one tenant's burst blocks every tenant's publishers ([docs/alarms](https://www.rabbitmq.com/docs/alarms)); and the Erlang VM, node count and upgrade cadence, because a cluster is one logical broker.

Per-vhost controls that *do* exist: per-vhost limits, per-vhost metadata (description, tags) and a per-vhost **default queue type**, which is how an operator makes quorum queues the default for one tenant without touching application code ([docs/vhosts](https://www.rabbitmq.com/docs/vhosts), read 2026-12-26). The failure-domain and noisy-neighbour argument is owned by [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) §3 and §5; this guide does not restate the silo/pool/bridge taxonomy, it applies its vocabulary to a vhost and concludes the same way the RabbitMQ documentation does: soft isolation inside a cluster, hard isolation by cluster.

### 9.2 Users and the permission triple

"RabbitMQ distinguishes between `configure`, `write` and `read` operations on a resource. The `configure` operations create or destroy resources, or alter their behaviour. The `write` operations inject messages into a resource. And the `read` operations retrieve messages from a resource." And the model is a set of regular expressions, per vhost: "Permissions are expressed as a triple of regular expressions — one each for configure, write and read — on a per-vhost basis. The user is granted the respective permission for operations on all resources with names matching the regular expressions" ([docs/access-control](https://www.rabbitmq.com/docs/access-control), read 2026-12-26).

Three consequences that make the model more powerful — and more error-prone — than it looks:

1. **Permissions are per operation, not per object type.** "in order to allow a user to bind a queue named `queueA` to an exchange named `exchangeB` the user will need the `write` permission regex (for the correct virtual host) to match `queueA`, and the `read` permission regex to match `exchangeB`."
2. **The permission check follows the message, not just the client.** When a dead-letter exchange is configured, "in addition to the usual configure permissions on the declared queue, the user must have read permissions on that queue and write permissions on the dead letter exchange. Permissions are verified at the time the queue is declared" ([docs/dlx](https://www.rabbitmq.com/docs/dlx)). A producer granted only `write` on an exchange and `configure` on its queue will fail to declare a queue with a DLX.
3. **The empty pattern is the deny.** "The regular expression `'^$'`, i.e. matching nothing but the empty string, covers all resources and effectively stops the user from performing any operation." The documented monitoring-user recipe uses exactly that idiom: `configure = ^$`, `read = .*`, `write = ^$` ([docs/access-control](https://www.rabbitmq.com/docs/access-control)).

Two refinements from 4.x: "Starting with RabbitMQ `4.3.1`, passive declarations require the user to have **at least one permission** on the target resource (the exchange or the queue). Any of `configure`, `write`, or `read` is sufficient; unlike a non-passive declaration, which specifically require the `configure` permission" ([docs/access-control](https://www.rabbitmq.com/docs/access-control)); and in 4.4.2, when a user's permissions in a vhost "are changed or cleared, their connections in that virtual host are now closed, just like they are closed when a user is deleted" — a behavioural change that shows up as a reconnect storm on a permission rollout ([v4.4.2](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.2), read 2026-12-26).

**Topic authorisation** is the one place where a regex applies to routing rather than naming: "RabbitMQ supports topic authorisation for topic exchanges. The routing key of a message published to a topic exchange is taken into account when publishing authorisation is enforced" — aimed at STOMP and MQTT, and applied in AMQP 0-9-1 to binding routing keys ([docs/access-control](https://www.rabbitmq.com/docs/access-control), read 2026-12-26).

**The defaults.** A blank node creates a vhost named `/` and "a user named `guest` with a default password of `guest`, granted full access to the `/` virtual host". "By default, the `guest` user is prohibited from connecting from remote hosts; it can only connect over a loopback interface (`localhost`)", and the list of such users is `loopback_users`, "It includes one entry by default: the user `guest`". Setting `loopback_users = none` is documented in a configuration block headed "DANGER ZONE". Also default-on and worth disabling: "**ANONYMOUS** | This mechanism is enabled by default allowing anonymous clients to connect without providing any credentials ... **For production environments, remove this mechanism**", with `anonymous_login_user` and `anonymous_login_pass` both set to `guest` by default ([docs/access-control](https://www.rabbitmq.com/docs/access-control), read 2026-12-26).

### 9.3 TLS, and the verification paths

**What is built in.** "RabbitMQ has inbuilt support for TLS. This includes client connections and popular plugins, where applicable, such as Federation links. It is also possible to use TLS to encrypt inter-node connections in clusters." Two approaches for clients: "Configure RabbitMQ to handle TLS connections" or "Use a proxy or load balancer (such as HAproxy) to perform TLS termination of client connections and use plain TCP connections to RabbitMQ nodes", and "Both approaches are valid and have pros and cons" ([docs/ssl](https://www.rabbitmq.com/docs/ssl), read 2026-12-26).

**The runtime dependency.** TLS needs the Erlang `asn1`, `crypto`, `public_key` and `ssl` libraries; on Debian/Ubuntu those are separate packages, and "If Erlang/OTP is compiled from source, it is necessary to ensure that `configure` finds OpenSSL and builds the above libraries." The guide also says that in "the vast majority of cases" TLS connectivity issues "are environment-specific (e.g. certificates are missing from the trusted certificate store) and do not indicate a bug or limitation in Erlang/OTP's TLS implementation" ([docs/ssl](https://www.rabbitmq.com/docs/ssl), read 2026-12-26). TLS 1.3 support, cipher-suite configuration, peer (certificate-chain) verification for mutual TLS, a Trust Store plugin, and certificate/key rotation all have dedicated sections on that page. The standard listener ports are 5671 (AMQP over TLS) and 15671 (HTTP API over HTTPS), alongside 5672 and 15672 ([docs/monitoring](https://www.rabbitmq.com/docs/monitoring) `rabbitmq-diagnostics listeners` output, read 2026-12-26).

**The peer-verification change that broke upgrades.** "Starting with Erlang 26, TLS client peer verification is enabled by default by the TLS implementation. If client TLS certificate and key pair is not configured, TLS-enabled Shovels, Federation links and LDAP server connections will fail. If peer verification is not necessary, it can be disabled" ([docs/which-erlang](https://www.rabbitmq.com/docs/which-erlang), read 2026-12-26). The LDAP guide states the same constraint in the same words and adds `auth_ldap.ssl_options.verify = verify_none` as the escape hatch, with the warning that this "loses one of the key benefits of TLS" ([docs/ldap](https://www.rabbitmq.com/docs/ldap)). This is a security improvement that presents as an outage, and it hits on the Erlang jump, not on the RabbitMQ jump.

### 9.4 Authentication plugins you can verify

| Plugin | What it does | Verified details |
|---|---|---|
| **Internal** (built-in) | users, passwords and permission triples stored in the metadata store; the default backend | "The following example configures RabbitMQ to use the internal backend only (and is the default)" ([docs/access-control](https://www.rabbitmq.com/docs/access-control)) |
| **`rabbitmq_auth_backend_ldap`** | authentication and authorisation deferred to LDAP servers; "Authentication and authorisation operations are translated into LDAP queries using templates configured by the RabbitMQ operator" | "shipped with RabbitMQ"; enabled with `rabbitmq-plugins enable rabbitmq_auth_backend_ldap`; `auth_backends.1 = ldap`; "primarily targets OpenLDAP and Microsoft Active Directory"; `auth_ldap.servers`, `auth_ldap.port` (default 389), `auth_ldap.timeout` (default `infinity`), `auth_ldap.connection_pool_size` (default pool "up to 64 connections"), `auth_ldap.use_ssl` / `use_starttls` (both default `false`, mutually exclusive; StartTLS "**not recommended**"); depends on the `eldap` library, which on Debian/Ubuntu is the separate `erlang-eldap` package; "usually combined with ... `rabbitmq_auth_backend_cache`" ([docs/ldap](https://www.rabbitmq.com/docs/ldap)) |
| **`rabbitmq_auth_backend_oauth2`** | "lets applications (clients) and users authenticate and authorize using JWT-encoded OAuth 2.0 access tokens" | `auth_backends.1 = oauth2`; `auth_oauth2.resource_server_id`; `auth_oauth2.issuer` (an HTTPS URL); audience validation is on by default — "RabbitMQ expects to find its `resource_server_id` in one of the `audience` values. If it is not found, the token is rejected"; scopes are translated to permissions (`rabbitmq.configure:*/*`, `rabbitmq.write:vhost1/*`, `rabbitmq.tag:administrator`); since 4.1 "you can configure a space-separated list of tokens' attributes" for scopes; examples given for UAA, Keycloak, Auth0, Entra ID and Okta ([docs/oauth2](https://www.rabbitmq.com/docs/oauth2)) |
| **`rabbitmq_auth_mechanism_ssl`** | x.509 certificate authentication | "a built-in plugin ... must be enabled and clients must be configured to use the EXTERNAL mechanism. With this mechanism, any client-provided password will be ignored" ([docs/access-control](https://www.rabbitmq.com/docs/access-control)) |
| **`rabbitmq_auth_backend_cache`** | caches LDAP (or other backend) results | recommended alongside LDAP "for improved latency and significantly reducing the load on LDAP servers" ([docs/ldap](https://www.rabbitmq.com/docs/ldap)) |
| **`rabbitmq_auth_backend_ip_range`** | source-IP range authentication | listed on the production checklist as a community plugin at `github.com/gotthardp/rabbitmq-auth-backend-ip-range` ([docs/production-checklist](https://www.rabbitmq.com/docs/production-checklist); [docs/access-control](https://www.rabbitmq.com/docs/access-control)) |

Backends can be combined and ordered, including splitting authentication and authorisation across backends: "`auth_backends.1.authn = ldap`, `auth_backends.1.authz = internal`, `auth_backends.2 = internal`" ([docs/ldap](https://www.rabbitmq.com/docs/ldap), read 2026-12-26). That is the pattern a bank usually wants — directory for who you are, broker-side regex triples for what you may do.

---

## 10. Operations: The Erlang Runtime, the Alarms and the 03:00 Shift

### 10.1 The runtime you are actually operating

RabbitMQ is an Erlang/OTP application, and the version matrix is a hard gate: 4.4.x requires Erlang **27.0** minimum with **29.x** maximum; 4.3.6 caps at 28.x; 4.3.5 and 4.2.9 cap at 27.x, and on those releases "Erlang 28 is **only supported for brand new clusters**: upgrades of clusters running RabbitMQ with Khepri on Erlang 27 to Erlang 28 can run into a known issue that affects mixed-version clusters and thus rolling upgrades". Erlang 26 "has reached end of life and is no longer supported"; 3.13.x was the last series on Erlang 26 ([docs/which-erlang](https://www.rabbitmq.com/docs/which-erlang), read 2026-12-26).

Three cluster-level runtime facts that show up in real incidents:

- "It is **highly recommended** that the same major version of Erlang is used across all cluster nodes ... RabbitMQ will check for internal protocol versions of Erlang and its distributed libraries when a node joins a cluster, refusing to cluster if there's a potentially incompatible combination detected" ([docs/which-erlang](https://www.rabbitmq.com/docs/which-erlang), read 2026-12-26).
- Nodes authenticate to each other and to CLI tools with a "pre-shared secret" — the Erlang cookie — and CLI tools "join the Erlang distribution", which is why "most CLI commands ... has a performance impact" ([docs/distributed](https://www.rabbitmq.com/docs/distributed); [docs/monitoring](https://www.rabbitmq.com/docs/monitoring)).
- The observability tools are Erlang tools: `rabbitmq-diagnostics observer` is "a command-line tool similar to `top`, `htop`, `vmstat`" and "a command line alternative to Erlang's Observer application"; memory is reported in Erlang categories (`other_ets`, `mnesia`, `atom`, `binary`, `msg_index`, `queue_procs`) ([docs/monitoring](https://www.rabbitmq.com/docs/monitoring), read 2026-12-26). Erlang 26.1+ on OpenSSL 3 supports FIPS mode, and Erlang 28.5 "provides support for several Post-Quantum cryptography algorithms" ([docs/which-erlang](https://www.rabbitmq.com/docs/which-erlang)).

### 10.2 Memory and disk alarms: what they do to publishers, and the exact defaults

**The mechanism.** "RabbitMQ has two configurable resource watermarks. When they are reached, RabbitMQ will block connections that publish messages." Mechanism: "Nodes will temporarily *block* publishing connections by suspending reading from client connection. Connections that are only used to *consume* messages will not be blocked. Connection heartbeat monitoring will be deactivated, too." Connections appear in `rabbitmqctl` and the UI as `blocking` (have not attempted to publish) or `blocked` (have published and are paused), and "Compatible clients will be notified when they are blocked" via the `connection.blocked` protocol extension ([docs/alarms](https://www.rabbitmq.com/docs/alarms), read 2026-12-26).

**The defaults, verified.**

| Alarm | Default | Notes |
|---|---|---|
| Memory | **0.6** — "The default value of 0.6 stands for 60% of available (detected) RAM" | "By default, including if the limit hint is not configured, a RabbitMQ node will use about 60% of the available RAM, it raises a memory alarm and will block all connections that are publishing messages." The documentation's warning: "The limit does not prevent RabbitMQ nodes from using more than the computed limit, it is merely the point at which publishers are throttled" ([docs/memory](https://www.rabbitmq.com/docs/memory)) |
| Free disk space | **50 MB** — "When free disk space drops below a configured limit (50 MB by default), an alarm will be triggered and all producers will be blocked" | Checked "at least every 10 seconds"; "as the limit is approached the frequency increases ... as frequently as 10 times per second" ([docs/disk-alarms](https://www.rabbitmq.com/docs/disk-alarms)) |

Configuration: `vm_memory_high_watermark.relative` / `.absolute`, `disk_free_limit.absolute`, or at runtime `rabbitmqctl set_vm_memory_high_watermark <fraction>` and `set_disk_free_limit` (both "will have an effect until the node stops"). "Using an absolute memory threshold is highly recommended in containerized environments such as Kubernetes", and "Using a relative memory threshold is not recommended in containerized environments" ([docs/memory](https://www.rabbitmq.com/docs/memory); [docs/disk-alarms](https://www.rabbitmq.com/docs/disk-alarms), read 2026-12-26). A useful deliberate switch: "When the threshold or absolute limit is set to `0`, it makes the memory alarm go off immediately and thus eventually blocks all publishing connections", i.e. `rabbitmqctl set_vm_memory_high_watermark 0` is the documented way to stop all publishing.

**Cluster behaviour, and the trap.** "When running RabbitMQ in a cluster, the memory and disk alarms are cluster-wide; if one node goes over the limit then all nodes will block connections. The intent here is to stop producers but let consumers continue unaffected. However, since the protocol permits producers and consumers to operate on the same channel, and on different channels of a single connection, this logic is necessarily imperfect ... it is advisable to only use individual connections for either producing or consuming" ([docs/alarms](https://www.rabbitmq.com/docs/alarms), read 2026-12-26). Note what that means for §9: **a vhost does not contain an alarm.** One tenant's backlog can block every tenant's publishers on the cluster.

**Under the alarms.** "When an alarm is in effect, publishing connections will be blocked by TCP back pressure. In practice this means that publish operations will eventually time out or fail outright. Application developers must be prepared to handle such failures and use publisher confirms to keep track of what messages have been successfully handled and processed by RabbitMQ." Separately, "When clients attempt to publish faster than the server can accept their messages, they go into transient flow control", and "When the server is close to using all the file descriptors that the OS has made available to it, it will refuse client connections" ([docs/alarms](https://www.rabbitmq.com/docs/alarms), read 2026-12-26).

### 10.3 The management UI, the HTTP API, and Prometheus done precisely

**Management plugin.** "The RabbitMQ management plugin provides an HTTP-based API for management and monitoring of RabbitMQ nodes and clusters, along with a browser-based UI and a command line tool, rabbitmqadmin." The UI is at `http://<node>:15672/`, and "the UI and HTTP API port — typically 15672 — does not support AMQP 0-9-1, AMQP 1.0, STOMP or MQTT connections". The plugin "periodically collects and aggregates data", and its documented limitations are blunt: it is "for development and in environments where external monitoring is difficult or impossible to introduce", it stores "only recent data (think hours, not days or months)", it has "a basic user interface", and "Its design emphasizes ease of use over best possible availability" ([docs/management](https://www.rabbitmq.com/docs/management), read 2026-12-26).

**The native exporter, verified.** "RabbitMQ ships with built-in Prometheus & Grafana support. Support for Prometheus metric collector ships in the `rabbitmq_prometheus` plugin. The plugin exposes all RabbitMQ metrics on a dedicated TCP port, in Prometheus text format." It is enabled with `rabbitmq-plugins enable rabbitmq_prometheus`, "has low overhead and is highly recommended for production environments", and "On Kubernetes, the Prometheus plugin is automatically enabled by the Kubernetes RabbitMQ Operator". The endpoints documented are `/metrics`, `/metrics/memory-breakdown`, `/metrics/per-object` and `/metrics/detailed`; "Team RabbitMQ provides a prebuilt set of Grafana dashboards ... an overview dashboard, runtime memory allocators, an inter-node communication (Erlang distribution) dashboard, a Raft metric dashboard" ([docs/prometheus](https://www.rabbitmq.com/docs/prometheus); [docs/monitoring](https://www.rabbitmq.com/docs/monitoring), read 2026-12-26). Since 3.8 this is first-class: "RabbitMQ provides first class support for Prometheus and Grafana as of 3.8" ([docs/management](https://www.rabbitmq.com/docs/management)).

**The separate community exporter, also verified, and it is dead.** There is a long-standing third-party plugin, `prometheus_rabbitmq_exporter` (deadtrickster / prometheus-erl), MIT-licensed, ~290 stars, exporting roughly 100 metrics including Erlang VM and Mnesia internals. Its repository was **archived on 25 February 2025** and its README opens with "STOP! This is abandonware! ... This plugin is obsolete and really should not be used. It will not be compatible with the latest versions of RabbitMQ, you will not get any support for the RabbitMQ Core team, and there are no reasons to choose this plugin over the built-in one" ([github.com/prometheus-erl/prometheus_rabbitmq_exporter](https://github.com/prometheus-erl/prometheus_rabbitmq_exporter), read 2026-12-26). A design document or runbook that still installs it is describing a 3.6/3.7-era estate; on 4.x the answer is the built-in `rabbitmq_prometheus`.

### 10.4 The CLI tools

Six tools ship with the server — `rabbitmqctl`, `rabbitmq-diagnostics`, `rabbitmq-plugins`, `rabbitmq-queues`, `rabbitmq-streams` and `rabbitmq-upgrade` — plus optional ones distributed separately, such as `rabbitmqadmin` v2 and `rabbitmq-collect-env` ([docs/cli](https://www.rabbitmq.com/docs/cli), read 2026-12-26):

| Tool | Purpose (as documented) |
|---|---|
| `rabbitmqctl` | "the original CLI tool ... mostly administrative": stopping nodes, node status and effective configuration, vhost management, users and permissions, policies, listing queues/connections/channels/exchanges/consumers, cluster membership |
| `rabbitmq-diagnostics` | "the primary tool for inspecting node state"; "supports both online ... and offline mode" |
| `rabbitmq-plugins` | lists, enables and disables plugins |
| `rabbitmq-queues` | "maintenance tasks on queues, in particular quorum queues" — replica management, Raft state metrics |
| `rabbitmq-streams` | "maintenance tasks on streams" — e.g. `add_replica`, `delete_replica`, `add_super_stream` |
| `rabbitmqadmin` v2 | "optional ... obtained from GitHub" (`rabbitmqadmin-ng` releases); "built on top of the HTTP API ... only requires that the HTTP API port is open for outside connections" |

All the shipped tools "ship with RabbitMQ" under `sbin`, and most commands can be used on remote nodes. `rabbitmqctl` is "usually only available to RabbitMQ administrator given that it provides full control over a node, including ... destructive operations on node's data".

### 10.5 What an on-call engineer actually looks at at 03:00

The commands below are the ones the monitoring guide and the upgrade guide document, in the order that answers "is it the node, the alarm, the queue, or the consumer?" ([docs/monitoring](https://www.rabbitmq.com/docs/monitoring); [docs/upgrade](https://www.rabbitmq.com/docs/upgrade); [docs/deprecated-features](https://www.rabbitmq.com/docs/deprecated-features), read 2026-12-26):

| Step | Command | What it answers |
|---|---|---|
| 1 | `rabbitmq-diagnostics -q ping` | is the node reachable at all; "Ping succeeded if exit code is 0" |
| 2 | `rabbitmq-diagnostics -q alarms` | "lists alarms in effect across the cluster, if any" — the blocked-publisher explanation |
| 3 | `rabbitmq-diagnostics -q check_running` and `check_local_alarms` | combined in the docs as a two-check health command; exit code 0 only when both pass |
| 4 | `rabbitmq-diagnostics status` | node status and effective configuration |
| 5 | `rabbitmq-diagnostics -q memory_breakdown --unit "MB"` | where the memory is: `connection_other`, `allocated_unused`, `queue_procs`, `binary`, `mnesia`, ... |
| 6 | `rabbitmq-diagnostics listeners` | which ports are actually open: 25672 clustering, 5672 AMQP, 5671 AMQP/TLS, 15672 HTTP API, 15671 HTTPS |
| 7 | `rabbitmq-diagnostics check_if_node_is_quorum_critical` | would stopping this node lose quorum for any queue, stream or internal component |

Also documented, and worth knowing so nobody relies on it: "`rabbitmq-diagnostics node_health_check` ... is long deprecated and in modern versions it is a no-op" ([docs/monitoring](https://www.rabbitmq.com/docs/monitoring), read 2026-12-26). The guide on health checks is careful that a single CLI command is not a health check: it "only provide so much insight ... because they are by design focused on one or a handful of metrics, usually check a single node and can only reason about the state of that node at a particular moment in time" (same source).

**What a 03:00 page usually is, ranked by frequency in this guide's mechanics:** a cluster-wide memory or disk alarm (publishers blocked, consumers fine, alarms visible on another node); a quorum queue without quorum (a node is down and the replica count was 3); a message count growing on one queue while a consumer is connected (prefetch or a stuck ack, or a delivery-acknowledgement timeout at 30 minutes); a `406 PRECONDITION_FAILED` deploy failure from a queue-type or argument mismatch; and a client that lost its connection and did not reconnect, because client recovery is the application's job in most libraries (§10.6).

### 10.6 Upgrades and rolling restarts

**Three strategies, three verdicts from the documentation** ([docs/upgrade](https://www.rabbitmq.com/docs/upgrade), read 2026-12-26):

- **Rolling (in-place): "This upgrade strategy is recommended."** Per node: stop, upgrade RabbitMQ and (if applicable) Erlang, start, watch monitoring. Prerequisites: check the upgrade path and Erlang requirement, "verify that all stable feature flags are enabled", "no alarms are in effect", "no ongoing queue or stream replica sync operations", "the system is otherwise under a reasonable load". After all nodes: "enable stable feature flags introduced in the new version".
- **Blue-green: "the safest option ... recommended for environments where a rolling upgrade is not an option for any reason, or extra safety is particularly important"** — at the cost of a temporarily doubled footprint; the documented steps are deploy the new cluster, synchronise metadata, set up federation, switch consumers, drain, switch publishers, decommission.
- **Grow-then-shrink: "highly recommended against for cluster-wide upgrades"** — "changes replica identities, can result in massive unnecessary data transfers between nodes, and is only safe with important precautions"; acceptable "for replacing a single cluster node".

**The path table, which is the part people get wrong.** Supported direct rolling upgrades include 4.3.x→4.4.x, 4.2.x→4.4.x, 4.2.x→4.3.x, 4.1.x→4.2.x, 4.0.x→4.2.x, 3.13.x→4.2.x. "RabbitMQ `3.13.x`, `4.0.x`, and `4.1.x` users must first upgrade to `4.2.x` before performing a rolling upgrade to `4.3.x` or `4.4.x`", and "All stable feature flags must be enabled, **before** a rolling upgrade, or the upgrade may fail" ([docs/upgrade](https://www.rabbitmq.com/docs/upgrade), read 2026-12-26).

**Clients during a restart.** "During a rolling upgrade when a node is stopped, clients connected to this node will be disconnected using a server-sent `connection.close` method and should reconnect to a different node. This can be achieved by using a load balancer or proxy in front of the cluster or by specifying multiple server hosts if client library supports this feature." The documented recovery sequence is: reconnect, re-open channels, "restore channel settings (e.g. the `basic.qos` setting, publisher confirms)", then "re-declare exchanges declared by the application; re-declare queues; recover bindings; recover consumers" — with the note that "automatically recovering connections that use auto-delete and exclusive queues should make sure that these queues are server-named" ([docs/upgrade](https://www.rabbitmq.com/docs/upgrade), read 2026-12-26).

**Upgrade-day items specific to 4.4.** Shared-store files switch to `.sqs` and "a node with `.sqs` files cannot be downgraded to RabbitMQ 4.3 or earlier" ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues)); permission changes now close affected connections ([v4.4.2](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.2)); and, on 4.4.2, "at boot, a failed import with `skip_if_unchanged` enabled now stops the node, which is the same behavior as without `skip_if_unchanged`" (same source). Also from the upgrade guide: after upgrading, "it is highly recommended to clear browser cache, local storage, session storage and cookies for the domain(s) used to access the management UI. Otherwise, you may experience JavaScript errors."

---

## 11. Performance: The Per-queue State Is the Scaling Story

### 11.1 What is claimed, by whom, and under what conditions

This guide prints no benchmark numbers it did not read, and it did not read an independent benchmark (§16). What follows is the project's own published material, with the conditions it published.

**The 4.1 performance post** ([rabbitmq.com/blog/2025/04/08/4.1-performance-improvements](https://www.rabbitmq.com/blog/2025/04/08/4.1-performance-improvements), read 2026-12-26) contains two experiments with stated conditions:

| Experiment | Conditions as published | Result as published |
|---|---|---|
| Quorum-queue memory, 4.0 vs 4.1 | "10 quorum queues; all messages were 1kb in size; each queue received 500 messages per second from a single publisher (so 5000 messages per second total for all queues); each queue had a single consumer (a vast majority of messages was consumed within 10 milliseconds since being published); the queues were effectively empty" | "Quorum queues in RabbitMQ 4.1 should use less memory in many situations" — the 4.0 sawtooth buffering pattern is replaced by more frequent deletion of entries; the post explicitly warns "such a low and stable memory usage cannot be expected in all conditions" and that quorum queues "keep metadata about messages in the queue in memory", so a backlog costs memory |
| Consumer influx with a backlog, 4.0 vs 4.1 | "Both clusters receive ~6000 messages per second, each message is 20kb. Initially, there are no consumers ... In each environment, there are now 10 consumers, each with a 300 message prefetch buffer" | "4.0 environment is overwhelmed - the publishing rate drops to just ~100 messages per second. Meanwhile, 4.1 environment continues serving the publishers with no noticeable impact. Additionally, the consumption rate is almost double in the 4.1 environment. Once the backlog of messages is consumed, both environments can handle ~7000 messages per second in and out" |

Read those numbers as the vendor's own, with the vendor's own workload description, and note what they are really about: **the second experiment is a backlog of 20 KB messages held in ten quorum queues, and the bottleneck in 4.0 was the queue having to read from disk to serve catching-up consumers.** That is a per-queue state problem, not a network or protocol problem.

**The two other performance statements the documentation makes, in its own words:**

- Streams exist partly because of queue throughput: "No persistent queue types are able to deliver throughput that can compete with any of the existing log based messaging systems" ([docs/streams](https://www.rabbitmq.com/docs/streams), read 2026-12-26).
- AMQP 0-9-1 transactions "decrease throughput by a factor of 250" relative to the confirms they were replaced by ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26) — a claim about transactions, and the only ratio the confirms page prints.

**What the documentation says about limits, which is the more useful material** (all read 2026-12-26):

| Limit or cost | Documented statement |
|---|---|
| Quorum queues per broker | "There are no hard limitations on the number of quorum queues that a system can sustain. However, if a use case requires more than ~5000 quorum queues it is recommended to review the topology" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)) |
| Quorum queue cluster size | "Performance tails off quite a bit for quorum queue node sizes larger than 5. We do not recommend running quorum queues on more than 7 RabbitMQ nodes"; default group size is 3 ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)) |
| Classic queue memory per queue | "Classic queues keep up to 2048 messages in memory, depending on the consumer delivery rate"; messages larger than the "embedding threshold (by default, 4096 bytes)" are not read into memory until delivery; the per-queue store buffers "up to 1MB of memory by default (512KB in the write buffer and 512KB in a cache)" ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues)) |
| Classic queue file handles | "each queue needs up to 6 file descriptors available to properly function, in theory. In practice only busy queues will need that many; other queues will function just fine with 3 or 4 file handles" ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues)) |
| Backlog size that suggests streams | quorum queues are listed as a poor fit for "Very long queue backlogs (5M+ messages)" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)) |

### 11.2 The architectural point: per-queue state is the scaling story

Every number in that table is a per-queue number. That is the whole argument.

A classic queue owns an index, a per-queue message store and up to 1 MB of buffer, and it holds up to 2,048 messages in memory; a quorum queue owns a Raft group with its own log, its own leader, and metadata for every message in the queue; a stream owns segment files and replicas, one per configured node. Add a queue and you add all of that. Add a priority level and you add "a sub-queue for each priority" plus, in the documentation's own accounting, "Erlang processes". Add a backlog and you add per-message metadata in memory for quorum queues and disk for both.

So throughput does not scale the way a log's does, and it is not supposed to. A log scales by adding partitions and brokers and keeping the per-partition cost nearly flat. A queue broker scales by **not having too many queues** — which is why the documentation's performance advice is repeatedly *topological*: do not create one giant queue, do not fan out by binding a queue per subscriber, do not use priorities when three queues would do, and review the topology above ~5,000 quorum queues. The performance ceiling of a RabbitMQ design is usually a topology decision made in a design review months earlier, not a tuning parameter available at 03:00.

---

## 12. When Not to Use It, Honestly

Seven cases where the answer is no, drawn from the documented limits rather than from taste.

| If the requirement is… | Then RabbitMQ is the wrong primitive because… | What the documentation says |
|---|---|---|
| **Replay: re-read a message after it was consumed** | a queue deletes on acknowledgement; "all current RabbitMQ queue types have destructive consume behaviour" | the remedy is streams, i.e. a different type — and if retention is the product, a log ([docs/streams](https://www.rabbitmq.com/docs/streams); [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §3.3) |
| **Fan-out to a large number of readers** | each subscriber needs its own queue; "if the number of consumers is large this becomes potentially inefficient, especially when wanting persistence and/or replication" | streams were built for this case specifically ([docs/streams](https://www.rabbitmq.com/docs/streams)) |
| **A backlog in the millions** | "Very long queue backlogs (5M+ messages)" is on the quorum-queue "when not to use" list, and queues "can perform worse when there are millions of messages on a given queue" | streams ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues); [docs/streams](https://www.rabbitmq.com/docs/streams)) |
| **Exactly-once processing** | no exactly-once delivery, no transactional exactly-once, no queue-level dedupe | AMQP 1.0 limitations list `"exactly once" delivery` as unsupported ([docs/amqp](https://www.rabbitmq.com/docs/amqp)); §5.5 above |
| **Ultra-low latency** | quorum queues have "inherently higher latency due to ... data safety features"; streams "persist all data to disks before doing anything" | both are documented as latency costs ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues); [docs/streams](https://www.rabbitmq.com/docs/streams)) |
| **A very high rate of queue creation and deletion** | "high queue churn (declaration and deletion rates)" is on the quorum-queue "when not to use" list, and vhost creation itself "involves a blocking cluster-wide transaction" | the topology cost is documented; transient classic queues are themselves restricted from 4.3 ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues); [docs/vhosts](https://www.rabbitmq.com/docs/vhosts); [docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues)) |
| **An estate already on Kafka, adding one more queue** | you would be adding a second broker, a second retention model and a second offset model to solve one problem | [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §3.3 and §4.3 own the "both-and" pattern and its cost |

Two "don'ts" that are design advice rather than product limits, both from the documentation's own words: "Use multiple queues instead of one. **Single Giant Queue™ is one of the most common anti-patterns around queue use**" ([docs/priority](https://www.rabbitmq.com/docs/priority), read 2026-12-26); and do not treat the broker as the record — "a durable message is a decision you make about whether it was ever meant to be stored" ([nats_guide.md](nats_guide.md) §17), which is the same sentence this guide's thesis implies for a queue.

---

## 13. The Case Against the Thesis

The thesis says the queue is the primitive and that this explains both the strengths and the limits. The strongest available case against it, printed as strongly as the evidence allows — with no verdict at the end, because the verdict is the reader's.

### Objection 1: "The queue model is a liability at scale."

**The evidence.** State is per queue: an index, a store, up to 6 file descriptors and up to 1 MB of buffer per classic queue; a Raft group, a log and per-message metadata per quorum queue; a segment store and a replica set per stream. The project's own reviewers advise an architecture review at ~5,000 quorum queues ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)), and its own features guide notes that "Most RabbitMQ queues are designed to converge towards the empty state and are optimised as such and can perform worse when there are millions of messages on a given queue" ([docs/streams](https://www.rabbitmq.com/docs/streams)). Quorum-queue performance "tails off quite a bit" beyond five members per queue and is not recommended beyond seven nodes ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)). Memory and disk alarms are cluster-wide, "if one node goes over the limit then all nodes will block connections" ([docs/alarms](https://www.rabbitmq.com/docs/alarms)), so a single backlog can throttle the whole broker. Add the fact that the 4.0 release removed the replicated classic queue that many estates had built on, and the objection becomes: **the primitive forces you into hundreds of independent state machines, each of which must be replicated, monitored, placed and upgraded, and the broker's failure modes are shared across all of them.**

**The counter.** Every one of those costs is quoted from a document that also says the number is fine for most workloads: "There are no hard limitations on the number of quorum queues that a system can sustain", 5,000 is where to *review*, and the topology recommendation is to use fewer, better-shaped queues. The objection bites on estates that chose queue-per-tenant, queue-per-customer or queue-per-request topologies — which the documentation calls the "Single Giant Queue" anti-pattern in its single-queue form and which its binding and routing design arguably encourages in its multi-queue form. On a 4.3 cluster with 10 nodes awaiting an upgrade, the per-queue Raft group is also a per-queue thing to lose quorum on, six hundred times.

### Objection 2: "Streams mean RabbitMQ wants to be Kafka too."

**The evidence.** Read the four stream use cases ([docs/streams](https://www.rabbitmq.com/docs/streams)): large fan-out, replay, throughput, large backlogs. Those are the four sentences of a log's sales pitch. Then read the implementation: a separate binary protocol ("**highly recommended** ... offers best possible throughput"), a dedicated CLI (`rabbitmq-streams`), super streams that partition a logical stream into partitions with single active consumer to preserve per-partition order — partition keys, in AMQP clothing — and a publish-side dedupe by producer name and strictly increasing publishing ID, which is the same shape as an idempotent-producer sequence number. The project also says out loud that no queue type can compete with log-based systems on throughput ([docs/streams](https://www.rabbitmq.com/docs/streams)), which is an admission that the log is where throughput lives. The objection: **RabbitMQ has grown a second, incompatible consumption model inside the same broker, and a bank that adopts it now has two products to learn, two to model capacity for, and a queue API that is not the log API.**

**The counter.** The two models coexist by design and the boundary is documented: streams have no TTL, no length limits, no priorities, no dead-letter exchanges, no poison-message handling, no exclusivity, and no memory-alarm reaction ([docs/streams](https://www.rabbitmq.com/docs/streams)) — they are not a drop-in general broker primitive, and "streams were not introduced to replace queues but to complement them". Membership is manual, "adding a replica cannot be made entirely safe at the current time" (same source), and the ecosystem argument — connectors, stream processing, a schema registry — is asserted by the sibling guide to belong to Kafka ([kafka_alternatives_guide.md](kafka_alternatives_guide.md) §3.13, §4.4). On this reading, streams are RabbitMQ's answer to *its own* backlog and replay limits, not a bid to replace a log.

### Objection 3: "Erlang is a skills tax you may not be able to staff."

**The evidence, from the operations surface itself.** The runtime version is a hard gate: 4.4.x needs Erlang 27.0–29.x and "Nodes **will fail to start** on older Erlang releases" ([v4.4.2](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.2)); Erlang 28 on 4.2/4.3 is "**only supported for brand new clusters**" because of a Khepri-related mixed-version issue ([docs/which-erlang](https://www.rabbitmq.com/docs/which-erlang)). Clusters must run the same major Erlang version and "RabbitMQ will check for internal protocol versions of Erlang and its distributed libraries when a node joins a cluster, refusing to cluster" (same source). Nodes authenticate to each other and to the CLI with an Erlang shared secret; CLI tools "join the Erlang distribution" and "most CLI commands ... has a performance impact" ([docs/distributed](https://www.rabbitmq.com/docs/distributed); [docs/monitoring](https://www.rabbitmq.com/docs/monitoring)). The diagnostic tools are Erlang tools — an observer "similar to `top`", memory broken down into `other_ets`, `mnesia`, `atom`, `queue_procs` ([docs/monitoring](https://www.rabbitmq.com/docs/monitoring)) — and the storage engine, the metadata store and the stream store are `khepri`, `ra` and `osiris`, all OTP-native. The objection: **the on-call engineer's mental model has to include the BEAM and its distribution, not just a wire protocol.**

**The counter.** The day-to-day surface is protocol and HTTP: AMQP clients, `rabbitmqctl`, a management API, a Prometheus endpoint, an "interactive command line-based observer tool" documented as the alternative to Erlang's Observer — the project has clearly been building the Erlang-free path for years ([docs/monitoring](https://www.rabbitmq.com/docs/monitoring)). The Kubernetes operators automate provisioning, TLS and monitoring, and the 4.4 docs recommend the operator on Kubernetes ([docs/memory](https://www.rabbitmq.com/docs/memory)). No certification count or operator-population figure that would settle the staffing question was found this pass (§16); [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) §7 flags the same gap for the lightweight alternatives generally.

### Objection 4: "You will end up operating two brokers anyway."

**The evidence.** The documentation itself now recommends two protocol families: "AMQP 1.0 is the recommended protocol for new applications" while "RabbitMQ natively supports both AMQP 1.0 and AMQP 0.9.1" ([docs](https://www.rabbitmq.com/docs); [docs/amqp](https://www.rabbitmq.com/docs/amqp)). Streams want a different client and protocol from queues ([docs/streams](https://www.rabbitmq.com/docs/streams)). Replication stops at the cluster boundary, so a second-site story needs federation or shovel, which are further moving parts, each with its own configuration surface, credentials and failure semantics ([docs/federation](https://www.rabbitmq.com/docs/federation); [docs/shovel](https://www.rabbitmq.com/docs/shovel)). And the sibling guide's "both-and" pattern is described as "the most common production pattern (in banks)": "Kafka/Pulsar for the event log, RabbitMQ/SQS for commands and tasks" ([kafka_alternatives_guide.md](kafka_alternatives_guide.md) §4.3). The objection: **the realistic end state is a queue broker for tasks, a log for events, and a bridge between them — so "RabbitMQ or Kafka" was the wrong question, and RabbitMQ is the component that ends up as the half nobody wanted to own.**

**The counter.** The both-and pattern is a statement about traffic classes, not about RabbitMQ's failure; on it, the queue broker is a first-class citizen with a specific job, and the alternative — forcing task work through a log — is what produced dead-letter queues and consumer-group hacks in Kafka estates in the first place (the "why not use a log for everything" argument, made in the sibling guide's "Simplicity dominates" paragraph, [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §4.3). A stream inside RabbitMQ is one broker with two protocols, not two brokers; the two-site argument is a DR design decision that a log does not avoid either.

### Objection 5: the counter-case — "work queues are so common that the primitive is right"

**The evidence.** Stated as a list, because it is the case for the thesis and the case for the product at the same time:

- The four things a queue cannot do — large fan-out, replay, log-scale throughput, multi-million backlogs — are the *exceptions* the project names as stream use cases ([docs/streams](https://www.rabbitmq.com/docs/streams)). Work that must be done once, by one of N workers, is not on the list.
- The project's investment in the 4.x era is in queues: strict priorities for quorum queues in 4.3, Khepri in 4.3, lower quorum-queue memory and disk-read offload in 4.1, at-least-once dead-lettering, delayed retry, consumer timeouts ([docs/priority](https://www.rabbitmq.com/docs/priority); [docs/metadata-store](https://www.rabbitmq.com/docs/metadata-store); [4.1 performance post](https://www.rabbitmq.com/blog/2025/04/08/4.1-performance-improvements); [docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)).
- The AMQP model is *designed* for the routing and work-distribution shapes that a log does badly: exchanges and bindings as a first-class routing table, per-queue TTL and limits, per-queue dead-lettering, per-queue priorities, single active consumer, competing consumers, per-message acknowledgement with a redelivered flag ([docs/exchanges](https://www.rabbitmq.com/docs/exchanges); [docs/queues](https://www.rabbitmq.com/docs/queues)).

**Whatever the reader concludes.** Both readings are supported by the same documents. The queue-first reading is supported by the 2007 launch, by AMQP's design, by the 4.x investment plan and by the fact that four of the five objections above are about *scale and staffing*, not about whether the primitive fits the work. The log-first reading is supported by the project's own statement that no queue type can match a log's throughput, by the four stream use cases it wrote down, by the arrival of partitions (super streams) and producer-id dedupe, and by the queue's own 5M-message discomfort line. This guide does not declare a winner; it declares that the question "is this a work item or a record?" has to be answered before the product is chosen, and that both answers have a RabbitMQ shape.

---

## 14. The Cymbal Bank Worked Example: The Settlement Queue and the Redelivered Flag

**The scenario.** Cymbal Bank's securities operations team has one job that a queue is exactly right for: a settlement instruction arrives from the custody gateway, has to be applied to the ledger by exactly one of three worker processes, and is finished forever when the ledger posting commits. There is no requirement to replay it. There is no second reader. It is a work item, and it dies when it is done.

**The topology.**

```
 custody gateway ──publish (confirms, mandatory=true)──► exchange settlement.instructions (direct)
      │  routing key settlement.instruction.create
      ├──► settlement.instructions.q      (quorum; x-delivery-limit 20 by default)
      │        ▲    ▲    ▲
      │        │    │    └─ worker 3   prefetch 20, manual ack
      │        │    └────── worker 2   prefetch 20, manual ack
      │        └─────────── worker 1   prefetch 20, manual ack
      └──(dead-letter)──► settlement.dlx (direct) ──► settlement.instructions.dlq (quorum)
```

Everything in that picture is a verified feature: a direct exchange and bindings ([docs/exchanges](https://www.rabbitmq.com/docs/exchanges)), a quorum queue with a delivery limit ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)), three competing consumers on one queue with per-consumer prefetch ([docs/consumer-prefetch](https://www.rabbitmq.com/docs/consumer-prefetch)), a dead-letter exchange configured by policy ([docs/dlx](https://www.rabbitmq.com/docs/dlx)), and publisher confirms with `mandatory=true` so that a publish that matched no queue is returned rather than dropped ([docs/confirms](https://www.rabbitmq.com/docs/confirms); [docs/publishers](https://www.rabbitmq.com/docs/publishers)). Read 2026-12-26.

### 14.1 One message, three workers, one nack

Instruction `SI-88231` — a sale of SGD 1,240,000 against USD 918,400, value date T+2 — is published at 09:14:02 by the custody gateway, confirmed by the broker once a quorum of the queue's replicas accepted it ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)).

| Time | Event | Where it is recorded |
|---|---|---|
| 09:14:02 | Gateway publishes to `settlement.instructions` with routing key `settlement.instruction.create`, `delivery_mode=2`, confirm mode on the channel | gateway log |
| 09:14:02 | Broker routes to `settlement.instructions.q`; the queue's leader replicates; `basic.ack` to publisher | publisher confirm |
| 09:14:02 | Worker 2 holds the delivery: `delivery_tag=7`, `redelivered=false` | worker 2 log |
| 09:14:02 | Worker 2 calls the ledger service; the ledger service is in a lock timeout and returns `DEADLOCK` | worker 2 log |
| 09:14:03 | Worker 2 calls **`basic.nack(delivery_tag=7, requeue=true)`** | broker |
| 09:14:03 | Message returns to the queue; because other consumers are active, "the message will be requeued to a position closer to queue head" ([docs/confirms](https://www.rabbitmq.com/docs/confirms)) | broker |
| 09:14:03 | Worker 3 receives the *same* message with `redelivered=true` | worker 3 log |
| 09:14:04 | Worker 3 posts to the ledger; the posting transaction inserts `SI-88231` into `settlement_posting` under a unique key | ledger DB |
| 09:14:04 | Worker 3 calls `basic.ack(delivery_tag=19)` | broker deletes the message |

Four things are worth extracting, in the order they matter to a bank:

1. **The `redelivered` flag means "previously delivered and requeued", not "you failed before".** Worker 3 is seeing this message for the first time, and it arrives with `redelivered=true`, because the flag is a property of the delivery and of the message's history, not of the consumer. The documentation says so directly: "Note that a consumer can receive a message that was previously delivered to another consumer" ([docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26). A worker that treats `redelivered=true` as "this is my retry, apply my back-off" is reading a bit that does not carry that meaning.
2. **The nack was a routing decision, not a retry counter.** `requeue=true` said "give this to somebody else"; it put the message back and let the broker choose. That is the intended, documented use of requeue: "Sometimes a consumer cannot process a delivery immediately but other instances might be able to" ([docs/confirms](https://www.rabbitmq.com/docs/confirms)).
3. **Ordering was broken and nobody cared.** `SI-88231` was overtaken by whatever arrived between 09:14:02 and its requeue. That is documented behaviour ("any redelivery can change order", [docs/queues](https://www.rabbitmq.com/docs/queues)), and it is acceptable here because the ledger does not care which instruction posts first — only that each posts once. Had the requirement been "instructions for the same account in order", the design would need a single active consumer per account or an `x-modulus-hash` exchange keyed on the account ([docs/queues](https://www.rabbitmq.com/docs/queues)).
4. **Concurrency did the work.** Three workers with prefetch 20 means up to 60 deliveries in flight. When worker 2 nacked, the broker did not wait for a timer: worker 3 had capacity and took the message within the same second. That is the whole point of competing consumers, and it is why the prefetch value, not the worker count, sets the in-flight window.

### 14.2 The trap: `basic.nack(requeue=true)` and the delivery limit after 4.3

Now suppose the failure is not transient. Instruction `SI-88232` has a malformed amount field, and every worker that touches it throws. The workers do what §14.1's design does: `basic.nack(requeue=true)`. What happens next depends on the RabbitMQ version, and this is the single most important thing in this section.

| Version | Does `basic.nack` with `requeue=true` count towards the quorum queue's delivery limit? | Outcome |
|---|---|---|
| 4.2 and earlier | **Yes** — "Before 4.3, a message requeued using `basic.nack` counted towards the delivery limit" | After 20 returns the message is dead-lettered with reason `delivery_limit` |
| **4.3 and later** | **No** — "Starting with 4.3, it does not"; the count is now based on `delivery-count` and "unlimited explicit message returns (via `nack` ...) are now allowed without counting towards the delivery limit" | **The message is redelivered forever.** The documentation's own warning: "Consumers that use `basic.nack` with the `requeue` flag set to `true` and rely on the delivery limit to dead-letter poison messages should switch to `basic.reject`. Otherwise such messages can be redelivered indefinitely" |

Source for both rows: [docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues), [docs/confirms](https://www.rabbitmq.com/docs/confirms), read 2026-12-26.

So a Cymbal Bank estate upgraded from 4.2 to 4.3 with `nack`-based retry code has silently lost its poison-message protection: `SI-88232` will circulate between the three workers forever, burning ledger calls and CPU, and every dashboard will show "three healthy consumers, queue empty". The fix is one method call:

```
// poison path: give up on this delivery and dead-letter it
channel.basicReject(deliveryTag, false);   // requeue = false → DLX, counts towards delivery-count

// transient path: hand it to another worker (does NOT count from 4.3)
channel.basicNack(deliveryTag, false, true);
```

That asymmetry — `reject` counts, `nack` does not — is documented in three places this pass ([docs/confirms](https://www.rabbitmq.com/docs/confirms), [docs/nack](https://www.rabbitmq.com/docs/nack), [docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)) and it is worth writing into the settlement service's code review checklist.

### 14.3 What a delivery limit does to a poison message, end to end

Assume the workers are fixed to use `basic.reject(requeue=false)` for genuine failures. `SI-88232` now does this:

1. **Deliveries 1–20.** The message is delivered, the worker rejects without requeue; the queue increments `x-delivery-count` each time and requeues. (If the worker instead dies mid-processing, the channel closes, the message is requeued automatically, and — per the 4.3 change — a session/channel crash *does* increment the delivery count: "the delivery count ... will *only* be incremented for genuine failures such as session/channel crashes or when using the modified outcome with `delivery-failed=true` or `basic.reject`" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues))).
2. **The 21st return.** The delivery limit (default **20** since 4.0) is exceeded. The message is "either dropped or dead-lettered" ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)); Cymbal Bank has configured a DLX by policy, so it is dead-lettered.
3. **At the DLX.** The message is republished to `settlement.dlx` with the DLX routing key (or its original routing key if none is set), and carries death annotations: `x-first-death-queue: settlement.instructions.q`, `x-first-death-reason: delivery_limit`, `x-first-death-exchange: settlement.instructions`, plus the `x-last-death-*` trio ([docs/dlx](https://www.rabbitmq.com/docs/dlx)).
4. **In the DLQ.** `settlement.instructions.dlq` holds the instruction with its reason attached. The settlement operations runbook says: a DLQ message is a failed settlement, not a metric. It is worked daily before the settlement cut-off, by a person, with the reason header as the first triage field.
5. **The broker's job ends here.** It is a *store* of the dead-lettered message only in the sense that a queue is a store: `settlement.instructions.dlq` is a queue, so the moment an operator's repair tool acknowledges a message from it, that message is gone from the broker again. If the bank needs a record of the failed instruction, it is in the ledger's exception table — written by the repair tool — not in RabbitMQ.

And the DLQ is not a filing cabinet: an alert on `settlement.instructions.dlq` depth is the control, and the documentation's reason values (`rejected`, `expired`, `maxlen`, `delivery_limit`) are the three-or-four-way triage tree ([docs/dlx](https://www.rabbitmq.com/docs/dlx)).

### 14.4 The concurrency mechanics: prefetch, competing consumers, one slow message

Three workers, each with `basic.qos(20)` (per-consumer in RabbitMQ, not per-channel — "RabbitMQ slightly deviates from the AMQP 0-9-1 spec ... applied separately to each new consumer on the channel", [docs/consumer-prefetch](https://www.rabbitmq.com/docs/consumer-prefetch)). At 09:30 the queue holds 600 instructions and the workers are keeping up at roughly 40/s.

Now one slow message. Worker 1 picks up `SI-88240`, whose ledger post blocks on a row lock held by the overnight batch. It will take 40 seconds.

| What happens | Why |
|---|---|
| Worker 1 holds `SI-88240` plus the other 19 deliveries already in its prefetch window; it is "full" and receives nothing new until it acks | per-consumer prefetch; "When the number reaches the configured count, RabbitMQ will stop delivering more messages on the channel until at least one of the outstanding ones is acknowledged" ([docs/confirms](https://www.rabbitmq.com/docs/confirms)) |
| Workers 2 and 3 continue at full rate — the queue does not stall | "Multiple consumers can process messages from the same queue concurrently"; the queue dispatches to whichever consumer has capacity |
| The 19 other messages in worker 1's window are *delayed*, not lost, and they are *out of processing order* relative to the queue | the queue keeps its FIFO; the consumers do not observe it (§5.3) |
| If worker 1's process crashes at second 30, all 20 unacked messages are requeued automatically and arrive at workers 2 and 3 with `redelivered=true` | "any delivery (message) that was not acked is automatically requeued when the channel (or connection) on which the delivery happened is closed" ([docs/confirms](https://www.rabbitmq.com/docs/confirms)) |
| If worker 1 does **not** crash but hangs for **more than 30 minutes**, the broker redelivers `SI-88240` to another worker while worker 1 is still working on it | the quorum-queue delivery acknowledgement timeout: default **30 minutes**, `consumer_timeout = 1800000` ([docs/consumers](https://www.rabbitmq.com/docs/consumers)) |
| Worker 1 eventually wakes, finishes the ledger post, and calls `basic.ack` on a delivery tag the broker has already requeued | the ack now refers to a delivery that no longer exists — a client error path, and a duplicate ledger post unless the idempotency key of §14.5 stops it |

That last row is the reason the design has a prefetch of 20 rather than 200: a larger window widens the blast radius of exactly this failure (20 messages requeued, not 200), and the documentation's own advice is that values above 300 "usually run into the law of diminishing returns" ([docs/confirms](https://www.rabbitmq.com/docs/confirms)).

There is also a known, documented client-side error to avoid: "Because delivery tags are scoped per channel, deliveries must be acknowledged on the same channel they were received on. Acknowledging on a different channel will result in an 'unknown delivery tag' protocol exception and close the channel" ([docs/confirms](https://www.rabbitmq.com/docs/confirms)). A worker pool that hands a delivery to a thread pool and acks from a different channel fails here, and it fails as a closed channel rather than as a lost message.

### 14.5 Where the duplicate is actually prevented: the ledger's unique key, not the broker

The customer-facing fact is this: `SI-88231` can be delivered twice (§14.1), `SI-88240` can be processed twice (§14.4, the 30-minute timeout), and the gateway can publish the same instruction twice if it retried after a missing confirm. RabbitMQ does not prevent any of those, and by design: "at-least-once" means the duplicate is the application's problem ([docs/confirms](https://www.rabbitmq.com/docs/confirms); §5.5 above).

The posting is therefore gated by the ledger, keyed on the instruction:

```
BEGIN;
  INSERT INTO settlement_posting (instruction_key, account, amount, ccy, value_date)
      VALUES ('SI-88231', 'ACCT-4471', 1240000.00, 'SGD', '2026-12-28')
      ON CONFLICT (instruction_key) DO NOTHING;      -- the idempotency gate
  -- only if that insert took effect: the double-entry legs
  INSERT INTO ledger_leg (instruction_key, account, dr_cr, amount, ccy) ...;
COMMIT;
```

Consequences, stated as the broker's behaviour mapped onto the database's behaviour:

- The first successful attempt inserts `SI-88231` and posts SGD 1,240,000. A redelivery — from a nack, from a crash, from the 30-minute timeout, from a duplicate publish — fails the "took effect" test and returns the stored result.
- The **`redelivered` flag is a hint, not a control**. A message can arrive with `redelivered=true` and be new to this worker (§14.1); it can arrive with `redelivered=false` and already have been applied by another worker whose ack was lost. Neither case is decidable from the flag.
- The **delivery limit** is a liveness control, not a correctness control: it stops a poison message from looping forever; it does not stop a valid message from being processed twice.
- **Retention is a database question**, not a broker question. After the ack, the message is gone; the settlement instruction exists because the ledger stored it. That is the thesis of this guide expressed as a table schema: **the broker decides delivery; the ledger decides effect.**

The general treatment of idempotency keys, dedupe stores, the DLQ pattern and the transactional outbox is owned by [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §6, §7 and §10; this example adds the RabbitMQ-specific twist that the broker gives you three *signals* — the redelivered bit, the `x-delivery-count` header, and the delivery limit — and none of them is an idempotency mechanism. [nats_guide.md](nats_guide.md) §14 makes the same point from the request-reply side; the settlement queue is its at-least-once counterpart.

### 14.6 What Cymbal Bank would change in the design

1. **Use `basic.reject` for poison, `basic.nack(requeue=true)` for "not me".** Because of 4.3's `delivery-count` change, mixing them up is the difference between a dead-lettered instruction and one that loops forever (§14.2).
2. **Set the delivery limit deliberately, by policy, not by default.** The default is 20 ([docs/quorum-queues](https://www.rabbitmq.com/docs/quorum-queues)); for a settlement queue where any retry is suspicious, a limit of 3 is a business choice expressed as a policy argument rather than a code change.
3. **Never let the `redelivered` bit gate a financial decision.** Log it, alert on its rate, and let the unique key decide.

---

## 15. The Claims Audit

✅ verified at source this pass. ⚠ flagged: approximate, vendor claim, secondary source, or inference. ❌ rejected. Every row was read on **2026-12-26** unless noted.

| # | Claim | Status | Source |
|---|---|---|---|
| 1 | Documentation is labelled `Version: 4.4`; the index says "You are currently viewing the documentation for **RabbitMQ 4.4.2**" | ✅ | rabbitmq.com/docs |
| 2 | Latest release is 4.4.2: release-information dates it **7 Dec 2026**, the GitHub release shows **14 Dec**, Wikipedia lists 14 December 2026 | ⚠ internal inconsistency, §16 | release-information; github.com/rabbitmq/rabbitmq-server/releases; en.wikipedia.org/wiki/RabbitMQ |
| 3 | Release dates: 4.0.0 tagged 18 Sep 2024; 4.1.0 15 Apr 2025; 4.2.0 28 Oct 2025; 4.3.0 23 Apr 2026; 4.3.9 and 4.4.2 both 7 Dec 2026; 4.4.0 20 Oct 2026; 4.4.1 16 Nov 2026 | ✅ | release-information; v4.0.0 tag page |
| 4 | Community support ends: 4.4 → 31 Jul 2027; 4.3 → 31 Jan 2027; 4.2 → 31 Jul 2026; 4.1 → 31 Jan 2026. Commercial dates are "indicative" and require "a valid commercial support license" | ✅ | release-information |
| 5 | Licence is MPL 2.0 for the server and tier-1 plugins; "some RabbitMQ server OCF files are licensed under the Apache Software License 2.0"; the file's licensing contact is still `rabbitmq-core@groups.vmware.com` | ✅ | raw.githubusercontent.com/rabbitmq/rabbitmq-server/main/LICENSE |
| 6 | Launched February 2007 by LShift and CohesiveFT; version 1.0.0 Alpha; "licensed under the open source Mozilla Public License"; Radestock (LShift), Kerpan (CohesiveFT), O'Hara (JPMorgan, Chair of the AMQP Working Group), press contact Tony Garnock-Jones | ✅ | rabbitmq.com/resources/RabbitMQ_PressRelease_080207.pdf |
| 7 | Developed by Rabbit Technologies Ltd (JV of LShift and CohesiveFT); acquired April 2010 by SpringSource, a division of VMware; part of Pivotal May 2013; VMware acquired Pivotal December 2019; Broadcom completed its acquisition of VMware 22 Nov 2023 | ⚠ secondary sources except the 2007 release | Wikipedia; PR Newswire 22 Nov 2023 (search result; Broadcom's investor page failed to scrape) |
| 8 | Current docs refer to the commercial edition as VMware Tanzu RabbitMQ; no foundation governance found on any page read | ✅ absence / ⚠ inference | docs/clustering; release-information; v3.8.0 notes |
| 9 | Default exchange: name `""` for publishing, `amq.default` in permission contexts; every declared queue is auto-bound with its own name as routing key; not to be used as a regular exchange | ✅ | docs/exchanges |
| 10 | Queue names up to 255 bytes; `amq.` reserved (403 `ACCESS_REFUSED`); redeclaration with different properties → 406 `PRECONDITION_FAILED` | ✅ | docs/queues |
| 11 | Acknowledgement methods `basic.ack`, `basic.nack` (RabbitMQ extension), `basic.reject`; `nack` can reject multiple, `reject` cannot, and only `reject` counts towards the quorum delivery limit | ✅ | docs/confirms; docs/nack |
| 12 | Requeue places a message at its original position "if possible", otherwise "closer to queue head"; redelivery flagged `redeliver=true` / AMQP 1.0 `first-acquirer=false`; "a consumer can receive a message that was previously delivered to another consumer"; unacked messages requeue on channel/connection close | ✅ | docs/confirms; docs/consumers; docs/queues |
| 13 | Dead-letter triggers are exactly four: reject/nack without requeue, per-message TTL expiry, max-length overflow, quorum delivery limit; queue expiry does **not** dead-letter; reasons are exactly `rejected`, `expired`, `maxlen`, `delivery_limit`; `x-first-death-*` immutable, `x-last-death-*` updated | ✅ | docs/dlx |
| 14 | Per-queue and per-message TTL, lower value wins; TTL 0 is the alternative to the `immediate` flag "which the RabbitMQ server does not support"; streams do not support expiration | ✅ | docs/ttl |
| 15 | Priority: classic `x-max-priority` in `[1, 255]`, message priority `[0, 255]`, docs recommend 2–4 (priority guide) and 1–10 (queues guide); cannot be set by policy; returned messages lose priority and requeue in return order | ✅ | docs/priority; docs/queues |
| 16 | Prefetch: `0` = infinite; applied per consumer (deviation from AMQP 0-9-1); global QoS deprecated and disabled by default from 4.3; quorum queues cap it at 2,000; docs recommend 100–300; `rabbit.default_consumer_prefetch` exists | ✅ | docs/consumer-prefetch; docs/confirms |
| 17 | Publisher confirms are unaware of consumer acks; acks may arrive out of order; persistent-to-durable acks follow persistence; the store persists "in batches after an interval (a few hundred milliseconds)"; AMQP transactions "decrease throughput by a factor of 250" | ✅ | docs/confirms |
| 18 | Quorum delivery limit defaults to 20 since 4.0; `x-delivery-limit=-1` disables; `delivery-limit` policy supported; classic queues have no poison-message handling; since 4.3 the limit is based on `delivery-count`, `nack(requeue=true)` no longer counts, `basic.reject` does, `x-acquired-count` added | ✅ | docs/quorum-queues; docs/classic-queues; docs/confirms |
| 19 | AMQP 1.0 limitations include `"exactly once" delivery`, resuming deliveries, link recovery, the `aborted` field and transactions | ✅ | docs/amqp |
| 20 | AMQP `tx` is closer to "batching" than ACID; only publishes and acks are transactional; acks can be "resurrected"; no atomicity guarantee even for a single queue | ✅ | docs/semantics |
| 21 | Streams introduced in 3.9.0 (tag page shows 23 July; linked announcement dated 2021); quorum queues, Prometheus, feature flags, single active consumer and OAuth 2 appear in 3.8.0 (tag page shows 01 Oct, no year) | ✅ features / ⚠ years not printed | v3.9.0; v3.8.0 |
| 22 | Classic queue mirroring "removed starting with RabbitMQ 4.0" and "deprecated in 2021, removed in 2024"; classic queues non-replicated from 4.0; storage v2 only (v1 unsupported from 4.0; v2 added 3.10.0, improved 3.12.0) | ✅ | docs/quorum-queues; docs/classic-queues |
| 23 | Classic queue costs: up to 2048 messages in memory; 4096-byte embedding threshold; ~6 file descriptors per queue; 1 MB per-queue store buffer; 4.4 shared-store files use `.sqs`, and a node with `.sqs` files cannot be downgraded to 4.3 or earlier | ✅ | docs/classic-queues |
| 24 | Non-durable, non-exclusive classic queues and global QoS are deprecated and disabled by default from 4.3 | ✅ | docs/classic-queues; docs/production-checklist |
| 25 | Quorum queues: Raft-based; "default choice when needing a replicated, highly available queue"; review topology above ~5000; not more than 7 nodes, performance tails off above 5; default group size 3; fault-tolerance table 2→0, 3→1, 5→2, 7→3; data safety only for publisher-confirmed messages; pass "a refactored and more demanding version of the original Jepsen test" | ✅ (Jepsen as the project's claim) | docs/quorum-queues |
| 26 | Quorum-queue "when not to use": transient/exclusive/high churn, lowest latency, no manual acks/confirms, 5M+ backlogs, large fanouts | ✅ | docs/quorum-queues |
| 27 | Streams: append-only log, non-destructive consumption, always persistent and replicated; `x-queue-type=stream`; dedicated binary protocol "highly recommended"; `max-age` and `max-length-bytes` both default to "not set"; segment default 500,000,000 bytes; filter size default 16 (range 16–255); `x-stream-offset` values `first`/`last`/`next`/numeric/timestamp/interval | ✅ | docs/streams |
| 28 | Stream offset tracking is broker-side only with the stream plugin, persisted "in the stream itself as non-message data"; UI counts offsets as messages; publish dedupe uses producer name plus strictly increasing publishing ID, tracks only the highest ID, and is off by default in the maintained clients | ✅ | docs/streams |
| 29 | Streams have no TTL, length limits, priorities, DLX, exclusivity, poison handling, memory-alarm reaction or global QoS; super streams from 3.11 and "should not be considered the default solution"; confirms follow quorum replication but streams "do not explicitly flush (fsync)" | ✅ | docs/streams |
| 30 | Khepri "is the only supported metadata store starting with RabbitMQ 4.3"; it replaced Mnesia; uses Raft; a majority of nodes is needed for metadata updates; 3.13 with Khepri enabled **cannot** be upgraded to 4.x | ✅ | docs/metadata-store; docs/upgrade |
| 31 | Cluster: "three, five, seven, or more" nodes; two-node clusters strongly discouraged; ports 4369, 6000–6500, 25672, 35672–35682 | ✅ | docs/clustering |
| 32 | Clustering is CP, federation/shovel AP; federation needs no O(n²) links; shovel moves messages unconditionally; queue federation only when the upstream has no local consumers; local shovels from 4.2 | ✅ | docs/distributed; docs/federation; docs/shovel |
| 33 | Vhosts provide "soft isolation"; all vhosts share memory, CPU, disk and the metadata store; separate clusters are recommended for tenants that do not trust each other | ✅ | docs/vhosts |
| 34 | Resource alarms are cluster-wide: one node over the limit blocks connections on all nodes | ✅ | docs/alarms |
| 35 | Permission triples of regexes per vhost (`configure`/`write`/`read`); `^$` denies; DLX configuration requires read on the queue and write on the DLX; passive declarations need at least one permission from 4.3.1 | ✅ | docs/access-control; docs/dlx |
| 36 | `guest`/`guest` created on a blank node and restricted to loopback by `loopback_users`; the `ANONYMOUS` SASL mechanism is enabled by default and should be removed in production | ✅ | docs/access-control; docs/production-checklist |
| 37 | Erlang 26 enables TLS client peer verification by default, breaking TLS-enabled shovels, federation links and LDAP connections that have no client certificate | ✅ | docs/which-erlang; docs/ldap |
| 38 | Auth plugins verified: `rabbitmq_auth_backend_ldap` (usually with `rabbitmq_auth_backend_cache`), `rabbitmq_auth_backend_oauth2`, `rabbitmq_auth_mechanism_ssl` (EXTERNAL mechanism), internal; community `rabbitmq_auth_backend_ip_range` | ✅ | docs/ldap; docs/oauth2; docs/access-control; docs/production-checklist |
| 39 | Erlang matrix: 4.4.2 → 27.0 min, 29.x max; 4.3.6 → 28.x max; 4.3.5/4.2.9 → 27.x; Erlang 26 EOL; "Nodes will fail to start on older Erlang releases"; a mismatch of internal Erlang protocol versions refuses clustering | ✅ | docs/which-erlang; v4.4.2 notes |
| 40 | Memory high watermark default 0.6; disk free limit default 50 MB checked at least every 10 s and up to 10 times/s near the limit; absolute limits recommended in containers; alarms block publishers, not consumers, and deactivate heartbeat monitoring | ✅ | docs/memory; docs/disk-alarms; docs/alarms |
| 41 | `rabbitmq_prometheus` is a built-in plugin exposing all RabbitMQ metrics in Prometheus text format, with `/metrics`, `/metrics/memory-breakdown`, `/metrics/per-object`, `/metrics/detailed`; first-class support "as of 3.8" | ✅ | docs/prometheus; docs/monitoring; docs/management |
| 42 | The community exporter `prometheus_rabbitmq_exporter` is MIT-licensed, archived 25 Feb 2025, and its README calls it "abandonware" that "should not be used" | ✅ | github.com/prometheus-erl/prometheus_rabbitmq_exporter |
| 43 | CLI toolset: `rabbitmqctl`, `rabbitmq-diagnostics`, `rabbitmq-plugins`, `rabbitmq-queues`, `rabbitmq-streams`, `rabbitmq-upgrade`, plus `rabbitmqadmin` v2 and `rabbitmq-collect-env`; CLI authenticates by shared secret and joins the Erlang distribution | ✅ | docs/cli; docs/monitoring |
| 44 | Health-check commands verified: `ping`, `status`, `alarms`, `check_running`, `check_local_alarms`, `check_if_node_is_quorum_critical`, `check_port_connectivity`, `check_virtual_hosts`, `memory_breakdown`, `listeners`, `observer`, `list_deprecated_features`, `check_if_any_deprecated_features_are_used`; `node_health_check` is a deprecated no-op | ✅ | docs/monitoring; docs/upgrade; docs/deprecated-features |
| 45 | Management UI/HTTP API on 15672; stores "hours, not days or months" of data; "emphasizes ease of use over best possible availability" | ✅ | docs/management |
| 46 | Upgrade paths: 4.3.x→4.4.x, 4.2.x→4.4.x, 4.2.x→4.3.x, 4.1.x→4.2.x, 4.0.x→4.2.x, 3.13.x→4.2.x; 3.13/4.0/4.1 must reach 4.2.x first; stable feature flags must be enabled first; rolling "recommended", blue-green "safest", grow-then-shrink "highly recommended against" cluster-wide | ✅ | docs/upgrade |
| 47 | 4.1 performance post: 10 quorum queues, 1 KB messages, 500 msg/s each (5,000 total); and a ~6,000 msg/s × 20 KB backlog scenario where 4.0's publish rate fell to ~100 msg/s while 4.1 was unaffected, both reaching ~7,000 msg/s in and out after drain | ✅ as a vendor post with stated conditions / ⚠ not independent | rabbitmq.com/blog/2025/04/08/4.1-performance-improvements |
| 48 | "No persistent queue types are able to deliver throughput that can compete with any of the existing log based messaging systems" | ✅ as the project's statement | docs/streams |
| 49 | Minimum production node: 4 CPU cores, 4 GiB RAM, no colocation, not single-core | ✅ | docs/production-checklist |
| 50 | 4.4.2 changes: permission changes close affected connections; idle classic queues release cached messages on hibernation | ✅ | v4.4.2 release notes |
| 51 | "RabbitMQ supports at most N queues or N connections per node" | ❌ | no such limit found this pass; only the ~5000 quorum-queue review point and the file-descriptor arithmetic (§11) |
| 52 | "RabbitMQ guarantees exactly-once delivery" | ❌ | docs/amqp limitations; docs/semantics; §5.5 |
| 53 | "Mirrored classic queues are the HA answer on 4.x" | ❌ | removed in 4.0 (§6.3) |
| 54 | "`immediate` still works" | ❌ | docs/ttl: "the `immediate` publishing flag, which the RabbitMQ server does not support" |
| 55 | Sibling-guide discrepancies: 4.2.0 dated "27 October 2025" (solace_platform_alternatives_guide.md §7) against 28 Oct 2025 here; quorum queues dated 2020 (kafka_alternatives_guide.md §2; message_queue_data_loss_guide.md §9.2) against the 3.8.0 tag's "01 Oct" with no year printed | ⚠ recorded, not corrected silently | those guides; release-information; v3.8.0 |

Two rejects are worth restating, because each is a sentence a reader may bring in from elsewhere: **there is no exactly-once mode in RabbitMQ**, and **mirrored classic queues do not exist on 4.x** — an HA design for 4.x is a quorum-queue design, and any runbook still describing `x-ha-policy` is a 3.x runbook.

---

## 16. What Could Not Be Verified

Honest gaps, with what was tried. None of these was filled from memory.

1. **Independent performance benchmarks.** No independent benchmark of RabbitMQ 4.4 was read in this pass. Everything in §11 that carries a number is the project's own material: the 4.1 blog post (with its own stated conditions), the docs' per-queue cost figures, and the "factor of 250" for transactions. PerfTest is referenced by the documentation as the benchmarking tool ([docs/classic-queues](https://www.rabbitmq.com/docs/classic-queues)) but no results page was read.
2. **The 4.4.2 release date.** The rabbitmq.com release-information table says **7 Dec 2026**; the GitHub release page shows "released this 14 Dec"; Wikipedia lists 14 December 2026 citing the GitHub release. Both dates are recorded in §2 and §15 rather than reconciled. Which is the "release date" and which the "publication date" is not stated on any page read.
3. **The year of RabbitMQ 3.8.0.** The tag page shows "released this 01 Oct" without a year in the two retrievals attempted. The 3.9.0 page (23 Jul, linked to a 2021 announcement) is consistent with 2019 for 3.8.0, and two sibling guides in this repository date quorum queues to 2020. The guide therefore cites the 3.8.0 tag for the feature set and marks the year ⚠.
4. **When the `immediate` flag was withdrawn.** The TTL guide states the server "does not support" it; no page read says when that became true or which release removed it. The `mandatory` flag is documented and the TTL-0 workaround is documented; the history is not.
5. **An in-place Mnesia→Khepri migration procedure.** Khepri is "the only supported metadata store starting with RabbitMQ 4.3", and 3.13's experimental Khepri cannot be upgraded to 4.x (blue-green instead). What 4.0–4.2 supported and what the recommended in-place change is for a 4.2 cluster with Mnesia was not found in the pages read. Operators upgrading 4.2→4.4 should treat this as an open question rather than rely on this guide.
6. **A published maximum for classic queues per broker, connections per node, or channels.** The docs give the ~5000 quorum-queue review point, per-queue file-descriptor arithmetic, the `max_connections`-style settings (not read this pass in detail), and generic advice. No hard numbers were found for the classic queue count; §11 says "not found", not "does not exist".
7. **Broadcom's own acquisition announcement.** The investor-relations URL for "Broadcom Completes Acquisition of VMware" failed to scrape (internal error / 404 on the product-releases URL attempted), so the 22 November 2023 date rests on the PR Newswire release returned in search results and on Wikipedia. Similarly, the "72-core commercial minimum" claim that [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) §7 flags from a consultancy blog was not re-verified here; it is a secondary claim about pricing, owned by that guide.
8. **Any staffing or skills data.** No certification count, operator population or survey figure for Erlang/RabbitMQ skills was found, so §13's third objection is stated as a mechanism (what the operator has to know) rather than as a market claim.
9. **The complete list of pages.** The documentation was read through targeted page retrievals (roughly forty pages) plus the searchable full text of each retrieved page. A claim that "the docs never say X" in this guide means "not found on the pages read", and the pages most likely to hide such a statement — the AMQP 0-9-1 method reference, the `rabbitmqctl`/`rabbitmq-diagnostics` man pages, the Kubernetes operator docs, and the 4.0–4.2 release notes — were **not** read in full.
10. **4.0–4.2 documentation.** Every page read was the current 4.4 documentation. Statements about earlier behaviour come from the current pages' own retrospectives ("before 4.3 ...", "starting with 4.3 ...") rather than from the 4.2 or 4.0 documentation sets; a bank still on 4.1 or 4.2 should read the versioned docs for the defaults that changed (§4.9, §4.6, §6.1 in particular).

---

## 17. The Glossary, the Cross-References and the Close

### Glossary

**Acknowledgement (ack)** — the consumer's confirmation that a delivery was processed; in AMQP 0-9-1 `basic.ack` (positive), `basic.nack` (negative, multiple allowed, a RabbitMQ extension) and `basic.reject` (negative, single). On a quorum queue `basic.reject` counts towards the delivery limit and `basic.nack` does not.

**Classic queue** — the original and default queue type; non-replicated since 4.0; supports exclusivity, non-durable queues and per-message persistence; keeps up to 2048 messages in memory.

**Dead-letter exchange (DLX)** — a normal exchange that a queue republishes to on exactly four events: reject/nack without requeue, per-message TTL expiry, max-length overflow, or quorum delivery-limit exhaustion. Failure reason values: `rejected`, `expired`, `maxlen`, `delivery_limit`.

**Delivery limit** — quorum-queue ceiling on returned deliveries; default **20** since 4.0; `x-delivery-limit=-1` disables; based on `delivery-count` since 4.3 (so `basic.nack` does not count).

**Khepri** — the Raft-based metadata store developed by the RabbitMQ team; the only supported metadata store from 4.3; replaced Mnesia.

**Prefetch (QoS)** — maximum unacknowledged deliveries; default is unlimited (`0`); applied per consumer by RabbitMQ, deviating from AMQP 0-9-1; capped at 2,000 for quorum queues.

**Publisher confirm** — broker-to-publisher acknowledgement that a message was accepted; for persistent messages this means persisted, for quorum queues a quorum of replicas accepted. Unaware of consumers.

**Quorum queue** — Raft-replicated durable queue; the documented default choice for a replicated, highly available queue; three members by default; no exclusivity, no non-durable operation, and no in-memory message storage.

**Stream** — a replicated append-only log inside the broker, addressed as a queue (`x-queue-type=stream`), with non-destructive consumption, an offset per message, retention by age or bytes, and no TTL, priorities, DLX or poison handling.

**Vhost (virtual host)** — the tenancy boundary for connections, exchanges, queues, bindings, permissions and policies; soft isolation only — memory, CPU, disk and the metadata store are shared.

**`x-delivery-count` / `x-acquired-count`** — quorum-queue message headers tracking genuine failed deliveries and times acquired; used for the delivery limit from 4.3.

### Cross-references

- [kafka_alternatives_guide.md](kafka_alternatives_guide.md) — the Kafka-alternatives taxonomy this guide does not repeat; §3.3 is the Kafka-versus-RabbitMQ table and verdict, §3.13 the four-way summary, §4.3 the "both-and" pattern and the "simplicity dominates" argument that §13's fourth objection rests on.
- [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) — delivery semantics across brokers; §9.2 is the RabbitMQ guarantee row this guide expands; §6 (idempotency keys), §7 (the DLQ) and §10 (transactional outbox) are the general treatment behind §14.
- [nats_guide.md](nats_guide.md) — NATS and JetStream: the other queue-adjacent design point, with `AckWait` (30 s default) as the counterpart to RabbitMQ's delivery-acknowledgement timeout (30 min) and a request-reply worked example that §14 answers for queues.
- [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) — the Solace-alternatives landscape; §7 already judges RabbitMQ as a lightweight candidate and records its topic-exchange translation, MPL 2.0 licence, release table and the flagged commercial-floor claim.
- [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) — failure domains, the silo/pool/bridge isolation postures and the noisy-neighbour argument; §9 here applies that vocabulary to vhosts and concludes what the RabbitMQ docs conclude: soft isolation in a cluster, hard isolation by cluster.
- [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md) and [../banking/financial_infrastructure_guide.md](../banking/financial_infrastructure_guide.md) — the ledger and settlement context that §14's idempotency key sits in.
- [../banking/fix_protocol_guide.md](../banking/fix_protocol_guide.md) — the trading-protocol guide; the counterpart to a work queue on the order path (not a message broker).

### The Close

The argument, in order.

RabbitMQ's primitive is the queue. Exchanges route, bindings decide, queues hold, consumers acknowledge, and the message is gone. Everything the product is good at springs from that: per-message acknowledgement, requeue with a redelivered flag, dead-lettering with four exact triggers and four exact reasons, per-queue TTL and length limits, priorities (0–255 on classic queues, strict 0–31 on quorum queues from 4.3), competing consumers, a delivery limit that ends a poison loop after 20 returns, publisher confirms that mean "persisted" or "quorum accepted" — and a routing model (exchanges, bindings, wildcards, default exchange) that no log expresses. Everything it is bad at springs from the same decision: no replay, no record after ack, no exactly-once delivery (documented as a non-feature in the AMQP 1.0 limitations), ordering that holds in the queue and not in the consumer, and state that is per queue — an index, a store, a handful of file handles, a Raft group, a leader — so that scale is a topology question, not a tuning question.

The 4.x era is where that history became explicit. Mirroring was deprecated in 2021 and removed in 4.0; quorum queues became the replicated default with a fault-tolerance table that says a two-node cluster buys nothing; the metadata store moved to Khepri in 4.3; classic queue v1 storage disappeared in 4.0; and the delivery limit's counting rules changed in 4.3 in a way that silently disables a `nack`-based poison-message design. Meanwhile streams — 3.9.0, 23 July 2021 — put a log inside the same broker, addressed as a queue, with offsets, retention by age or bytes, super streams from 3.11, and a publish-side dedupe that is the product's only "effectively-once" sentence. The log arrived fourteen years after the queue, and it arrived as a queue type.

The case against the thesis was printed as strongly as the evidence allows, and it is not a weak case: per-queue state is a real scaling liability at five thousand queues; streams are a second consumption model with partitions and sequence numbers; Erlang is a runtime, a cookie, a distribution port and an observer away from any estate that only knows wire protocols; and the realistic end state for a bank running both a log and a queue is two brokers. The counter-case is equally documented: the four things a queue cannot do are the exceptions the project itself named, the 4.x investment went into quorum queues and Khepri rather than into streams, and the AMQP model is designed for exactly the routing and work-distribution shapes a bank's internal traffic is made of. This guide does not declare a winner. It declares that the question "is this a work item or a record?" has to be answered first, and it observes that the second answer has a better track record at 03:00 when the record lives in a database and the queue is allowed to be a queue.

The worked example is where this guide takes its own stand. Cymbal Bank's settlement queue has three workers, prefetch 20, manual acks, and one nack that sends `SI-88231` back to the queue to a second worker with `redelivered=true` — a flag that means "previously delivered and requeued", not "you failed before", and that is a hint rather than a control. A poison instruction is dead-lettered after the delivery limit with `x-first-death-reason: delivery_limit` — provided the worker calls `basic.reject` and not `basic.nack`, because from 4.3 the latter no longer counts. And the duplicate is prevented in exactly one place: a unique key on the ledger's settlement posting, not in the broker. **The broker decides delivery; the ledger decides effect.** A settlement queue that forgets an instruction after it is posted is not a defect. It is the primitive working. The defect would be asking that queue where the instruction went.

**a queue is not a record, an ack is not a ledger posting, and "where did the message go after it was acked" is the question that tells you the primitive was wrong.**

---

*Related guides: [kafka_alternatives_guide.md](kafka_alternatives_guide.md) (the Kafka-alternatives taxonomy and §3.3's Kafka-versus-RabbitMQ verdict) · [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) (delivery semantics, idempotency keys, the DLQ, the outbox) · [nats_guide.md](nats_guide.md) (the subject-as-primitive counterpart and its request-reply worked example) · [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) (the Solace-alternatives landscape and §7's lightweight candidates) · [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) (failure domains, isolation postures, the noisy neighbour) · [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md) · [../banking/financial_infrastructure_guide.md](../banking/financial_infrastructure_guide.md)*

*— Jack Liu Shurui, Solution Architect, Cymbal Bank*
