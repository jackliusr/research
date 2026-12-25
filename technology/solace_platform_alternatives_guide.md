# Solace Alternatives: What Replaces Solace, and What It Costs to Leave

> **Author:** Jack Liu Shurui — Solution Architect at Cymbal Bank, Singapore  
> **Context:** Messaging and Event Streaming — Alternatives to the Solace Platform, Migration Mechanics, Licence Economics  
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)  
> **Last Updated:** December 2026

---

## Table of Contents

1. [The Overview, the Gap, the Boundary and the Three Jobs](#1-the-overview-the-gap-the-boundary-and-the-three-jobs)
2. [Which Solace Are You Replacing](#2-which-solace-are-you-replacing)
3. [The Candidate Families](#3-the-candidate-families)
4. [Compare by Job, Not by Product](#4-compare-by-job-not-by-product)
5. [Kafka as the Alternative: The Strongest Case and the Honest Gap](#5-kafka-as-the-alternative-the-strongest-case-and-the-honest-gap)
6. [IBM MQ and TIBCO EMS: The Conservative Case](#6-ibm-mq-and-tibco-ems-the-conservative-case)
7. [NATS, RabbitMQ and the Lightweight Alternatives](#7-nats-rabbitmq-and-the-lightweight-alternatives)
8. [MQTT and the Device Edge](#8-mqtt-and-the-device-edge)
9. [Cloud-Native Pub/Sub: The Strongest Argument for Leaving](#9-cloud-native-pubsub-the-strongest-argument-for-leaving)
10. [The Event Mesh Without Solace](#10-the-event-mesh-without-solace)
11. [Migration Mechanics: What Does Not Survive](#11-migration-mechanics-what-does-not-survive)
12. [The Decision Framework](#12-the-decision-framework)
13. [Cost: The Licence, the Three-Product Arithmetic and the Hidden Lines](#13-cost-the-licence-the-three-product-arithmetic-and-the-hidden-lines)
14. [The Case Against the Thesis](#14-the-case-against-the-thesis)
15. [The Cymbal Bank Worked Example](#15-the-cymbal-bank-worked-example)
16. [The Claims Audit](#16-the-claims-audit)
17. [What Could Not Be Verified, the Glossary, the Cross-References and the Close](#17-what-could-not-be-verified-the-glossary-the-cross-references-and-the-close)

---

## 1. The Overview, the Gap, the Boundary and the Three Jobs

The thesis is one sentence: **Solace has no single competitor because it does three jobs at once, and each job has a different best alternative.**

The three jobs are the ultra-low-latency distributor, the multi-protocol translation hub, and the wide-area event mesh. They were assembled into one product over twenty years - an appliance in the rack (2005), a protocol translation layer around the SMF hub, and a subscription-propagating mesh (November 2018) - and they are sold today as one platform, under one connection-based licence, with one brand name that stopped saying "PubSub+" in May 2025. That packaging is the whole problem of this guide. The question an architect is asked is "what replaces Solace", and the question that can actually be answered is "**which of Solace's three jobs am I replacing**" - because the latency job ends in a transport library, the translation job ends in a transactional broker or a log, and the mesh job ends in a routed or mirrored topology, and no single product in this guide is first-class at all three.

The corollary needs stating plainly, because it is the sentence that decides most cases: **an estate that leaves Solace to save a licence usually ends up running three products instead of one, and the decision is not whether the licence was worth it - it is whether the estate was paying for a broker or for the convergence.** The broker is replaceable line by line. The convergence - one topic tree, one subscription model, one routing table, one on-call surface, one upgrade calendar - is the thing that has no drop-in substitute, and it is the thing whose cost is invisible in a licence renewal.

### The three jobs, stated before any candidate

This table comes before the products on purpose. The candidates in Section 3 are organised by job, and the matrix in Section 4 is scored by job, because a product comparison that starts with products will answer the wrong question well.

| # | The job | What the estate experiences | What does it in Solace (cross-reference, not re-derived) | The property that must be first-class |
|---|---|---|---|---|
| **A** | **The ultra-low-latency distributor** | One market tick or risk signal must reach tens or hundreds of in-memory consumers in the same data centre, in microseconds, with best-effort delivery acceptable | Direct messaging and the hardware appliance; the vendor datasheet claims ~20 µs Direct, ~75 µs Guaranteed at 140K msg/s ([solace_platform_guide.md](solace_platform_guide.md) §11, claim 38 - vendor figures, no test conditions published) | Latency, and fan-out that does not copy the message once per subscriber |
| **B** | **The multi-protocol translation hub** | One publish must be consumable by a JMS application, an AMQP client, a REST caller, an MQTT device, and a mainframe queue, without the producer knowing which | SMF as the hub format, with documented translation loss on the open protocols; JMS 1.1, AMQP 1.0, MQTT 3.1.1/5.0, REST, WebSocket; Kafka bridging in the broker; Micro-Integrations to IBM MQ, TIBCO EMS, Oracle AQ ([solace_platform_guide.md](solace_platform_guide.md) §5, §3) | Protocol interop and a delivery guarantee, decided by the broker |
| **C** | **The wide-area event mesh** | Brokers in two or three sites and clouds; a subscriber in Tokyo should receive what a publisher in Singapore sends without either side knowing the topology | DMR: subscription propagation and summarisation, forwarding by subscription, a routing table that is a live network-wide object ([solace_platform_guide.md](solace_platform_guide.md) §6) | A routing table the network computes, not one the administrator configures |

The record-versus-message distinction that decides between Solace and a log is the sibling guide's argument, not this guide's, and it is not re-argued here: see [solace_platform_guide.md](solace_platform_guide.md) §11 ("The Comparison: Solace Against Kafka and Against IBM MQ") for the axis tables, the record-versus-message framing, and the finding that the 903-line Kafka alternatives guide mentions Solace zero times. This guide starts where that one stops: **granted that the three jobs are bundled, what replaces each, what does not survive the split, and what the split costs.**

### The gap this guide fills, measured during this pass

Two measurements, both run on 2026-12-25 in this pass, both reproducible:

- `grep -ci solace technology/kafka_alternatives_guide.md` returns **0** across 903 lines. The repository's Kafka-alternatives guide covers Redpanda, Pulsar, RabbitMQ, Kinesis, NATS, RocketMQ, Redis Streams and Google Pub/Sub and never mentions the one vendor that sells against Kafka in the same accounts in the same regulatory conversations. Its taxonomy is a storage taxonomy; Solace does not fit any of its boxes, which is probably why it fell out.
- `grep -c 'Solace' technology/enterprise_middleware_integration_platform_guide.md` returns **2**, of which one is the category row at line 431: "**Event mesh** | The event plane only: moving events across brokers, clouds, and geographies | Topic routing, bridging (MQ↔Kafka, Kafka↔MQ), global discovery | **Solace-class brokers**, Kafka MirrorMaker / Confluent Cluster Linking, AMQP bridges". "Solace-class" is a category, and the row is right; it is also one line long.

So the repository now has a Solace guide that compares Solace to Kafka and to IBM MQ, and a Kafka-alternatives guide that compares eight other platforms, and **no guide that answers "what replaces Solace, and what does leaving cost"**. That document is this one.

### The boundary, declared by name

| Guide | Lines | Lines of ownership - and what this guide does not do |
|---|---|---|
| [solace_platform_guide.md](solace_platform_guide.md) | 858 | Owns Solace: the company and its dated history (§2), the product family (§3), topics/queues/Message VPNs (§4), protocols (§5), DMR (§6), HA and DR (§7), tenancy (§8), operations (§9), cost and licensing as far as it is public (§12), and the Solace-versus-Kafka and Solace-versus-IBM-MQ comparisons (§11). **This guide does not re-describe Solace's architecture, products or messaging model**; it cites the sections by number and reuses the verified dates rather than re-verifying them |
| [kafka_alternatives_guide.md](kafka_alternatives_guide.md) | 903 | Owns the Kafka-alternatives taxonomy and the ranking of Redpanda, Pulsar, RabbitMQ, Kinesis, NATS, RocketMQ, Redis Streams and Google Pub/Sub, plus the selection framework and migration themes for that decision. **This guide does not re-rank those products** and does not repeat its taxonomy; where a product appears here it is named as a candidate family, dated at source, and judged only against Solace's three jobs |
| [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) | 749 | Owns integration architecture - ESB, integration mesh, iPaaS, API gateway, the event plane as a pattern. **This guide does not re-teach integration architecture**; where an event mesh sits in an estate, that guide is the reference and its line 431 is the category row this guide expands |
| [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) | 1,298 | Owns queue-manager and channel recovery, log and backup mechanics. **This guide does not re-derive MQ recovery**; Section 6 covers what IBM MQ 10.0 *now offers* at the topology level (Native HA, cross-region replication) and defers the recovery mechanics to that guide |

The boundary in one line, because a boundary that runs to a table is not a boundary: **this guide owns the alternatives, the fit, the migration and the cost of leaving. Solace's own design is the sibling's, the Kafka-alternative ranking is the Kafka guide's, integration architecture is the integration guide's, and MQ recovery is the MQ guide's.**

### What a reader should take from this section

That the word "Solace" in a cost-reduction business case is hiding three products, and that the saving is real only to the extent the estate can name which of the three it is using. Section 2 is the inventory that names it; Section 3 is the catalogue; Section 4 is the honest comparison; Sections 5 to 10 are the families in depth; Section 11 is what breaks; Section 12 is the decision; Section 13 is the money; Section 14 prints the case against all of it; Section 15 does the arithmetic on a bank.

---

## 2. Which Solace Are You Replacing

A licence renewal arrives as one number and one line item. It does not say "you are paying for a router", and it does not say "you are paying for a protocol bridge". This section turns the three jobs of Section 1 into questions an estate can answer from its own inventory - and says what evidence answers them.

### The three jobs in the estate's own terms

**Job A, the sub-millisecond fan-out to in-memory consumers.** The estate's symptom is a market-data or risk distribution problem: one publisher, many subscribers in one data centre, a latency budget measured in microseconds or low milliseconds, and a tolerance for loss on the fast path. In Solace terms it is Direct messaging on an appliance, and the verified latency figures are appliance figures - roughly 20 µs Direct and 75 µs Guaranteed at 140,000 msg/s, from the vendor datasheet with no test conditions published ([solace_platform_guide.md](solace_platform_guide.md) §11, claim 38). If the deployment is software on Kubernetes, those figures do not apply to it, and no software figure has been published (same guide, claim 39). The job, stripped of vendor claims, is: **a transport that publishes one message and lets the network fan it out fast.**

**Job B, the protocol bridge to a mainframe and to JMS.** The estate's symptom is heterogeneity that the producer cannot see: a Java service publishing once, a JMS listener and an AMQP consumer both receiving it, a REST dashboard reading the same event, and an IBM MQ queue on z/OS receiving a copy because the mainframe speaks MQ. In Solace terms this is SMF as the hub format with JMS 1.1, AMQP 1.0, MQTT 3.1.1/5.0, REST and WebSocket heads, plus Micro-Integrations for IBM MQ, TIBCO EMS, Oracle AQ, SQS, SNS, Azure Service Bus, Google Pub/Sub, SFTP and MQTT ([solace_platform_guide.md](solace_platform_guide.md) §3, §5). The job, stripped of vendor claims, is: **one publish, many protocols, with a named delivery guarantee per consumer.**

**Job C, the multi-site routing.** The estate's symptom is topology: brokers in Singapore, Tokyo and a managed cloud, subscriptions that appear and disappear as teams deploy, and no desire to configure a link per pair of applications. In Solace terms this is DMR - subscription propagation with summarisation, forwarding by subscription, gateway nodes for inter-cluster links, a documented 15-service ceiling in the cloud product, and a failure mode of silence rather than error ([solace_platform_guide.md](solace_platform_guide.md) §6). The job, stripped of vendor claims, is: **a routing table that the network computes from subscriptions, across sites, without a per-connection configuration.**

### How to find out which one your licence pays for

Four questions, in this order. Each is answerable from the estate or from the broker's own management surface - Broker Manager exposes queues, clients, subscriptions, VPN settings and monitoring per broker, and Mission Control is the fleet view ([solace_platform_guide.md](solace_platform_guide.md) §3, §9). Do not ask the vendor; ask the inventory.

| Question | Where the evidence lives | What the answer tells you |
|---|---|---|
| **How many subscriptions exist, and where are they addressed?** | Subscription counts per Message VPN, per broker, and the topic patterns; the replication of subscriptions across the mesh | A large, deep, wildcard-heavy subscription set on an Event Mesh is Job C. A small set of exact queue subscriptions is Job B. A flat, high-count, `>`-heavy fan-out to in-memory consumers is Job A |
| **How many client connections, by client type and protocol?** | Connection counts per VPN, broken down by protocol (SMF, JMS, AMQP, MQTT, REST) and by client library | The licence metric is **connections** ([solace_platform_guide.md](solace_platform_guide.md) §12), so connection counts are both the cost driver and the job indicator. AMQP/JMS/REST clients with SMF clients behind them = Job B. Thousands of MQTT connections = a device edge you may not have known you owned |
| **How much traffic crosses a site link, and in which direction?** | DMR link utilisation, replication link throughput, message rates per VPN per site | Cross-site volume that is one-to-many is Job C and is expensive to reproduce. Cross-site volume that is one-to-one queue transfer is a mirroring problem, which is cheaper |
| **What else is plugged into the broker?** | The Micro-Integration inventory (MQ, TIBCO EMS, JMS, Oracle AQ, SQS, SNS, Azure Service Bus, Google Pub/Sub, Snowflake, PostgreSQL, MySQL CDC, SQL Server CDC, SFTP, MQTT - the catalog is in [solace_platform_guide.md](solace_platform_guide.md) §3) | Connectors are Job B made concrete. Every connector is a piece of code that does not survive a broker change and must be rebuilt or re-bought |

Two cautions that matter more than the questions.

**The licence metric does not tell you which job you are buying.** Solace prices by connections (and, in the cloud, by service class sized by connection count, plus Platform Capacity Units - [solace_platform_guide.md](solace_platform_guide.md) §12). A pure Job A estate with 400 subscribers pays for 400 connections; a pure Job B estate with 20 JMS listeners pays for 20. The bill is fan-out-shaped even when the requirement is not, and the platform's own plumbing - DMR, Config-Sync, replication, VPN bridges - draws from the same licensed limits (same guide, §12). So the renewal number is evidence about the *estate's connection count*, not evidence about *which of the three jobs* the estate needs.

**An estate can be using one job and paying for three.** The three capabilities are not separately priced in any public document - there is no published price at all, and no published decomposition ([solace_platform_guide.md](solace_platform_guide.md) §12). If a bank wants to know what the mesh costs relative to the broker, the only source is a written quote that itemises them. Nobody in this pass found one published anywhere. That is a finding, not a gap in the research.

### The question to put to the steering committee

Not "what replaces Solace". Two: **which of the three jobs would stop the bank if it stopped working tomorrow**, and **which of the three is this business case actually removing**. If the answer to the second is "Job C", the estate is buying a mirroring design and should read Sections 5 and 10 before it reads a product brochure. If it is "Job A", the estate is buying a transport and should read Sections 3.5 and 8. If it is "Job B", it is buying a broker and the conservative answer (Section 6) may well be the correct one.

---

## 3. The Candidate Families

Seven families, each named at source and dated during this pass (2026-12-25). The versions and dates are here to prove the products exist and are maintained; nothing in this section is a recommendation, and none of it re-ranks the eight platforms owned by [kafka_alternatives_guide.md](kafka_alternatives_guide.md).

### 3.1 The log

| Product | Latest verified, and the dates that matter | Role against Solace's three jobs |
|---|---|---|
| **Apache Kafka** | 4.4.0 released 22 October 2026; 4.3.0 on 22 May 2026; 4.2.0 on 17 February 2026; 4.1.0 on 2 September 2025; 4.0.0 on 18 March 2025 (ZooKeeper removed, per [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §1). Source: kafka.apache.org/community/downloads, read 2026-12-25. **KIP-932 "Queues for Kafka"** shipped as preview in 4.1 and is stated to be **production-ready in 4.2** - share groups with per-record acknowledgement and delivery-attempt counting (kafka.apache.org/42 upgrade notes, read 2026-12-25) | Storage and durability for Job B where events are records; a mirroring decision for Job C; no broker-side protocol translation |
| **Apache Pulsar** | 5.0 LTS released 5 October 2026 (5.0.2 on 22 December 2026); 4.1 on 9 September 2025; 4.0 LTS on 21 October 2024. Source: pulsar.apache.org/download, read 2026-12-25 | Log with built-in geo-replication at namespace level (see §10) and multi-tenant topics; broker-side protocol heads via Pulsar proxies are a separate component, not the broker's own |
| **Redpanda** | Redpanda Streaming 26.3, with 26.3.2 released 9 December 2026; the 26.1 release is described as introducing the R1 engine. Source: docs.redpanda.com release notes and redpanda.com/press, read 2026-12-25 | Kafka-API-compatible log; single binary without a separate coordination service, per the sibling guide's taxonomy |
| **Amazon Kinesis** and the cloud logs | Covered by [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §2; managed Kafka exists as Amazon MSK, Azure Event Hubs (Kafka endpoint) and Google Cloud Managed Kafka, per the same guide | Cloud-managed log; the "you already pay for it" argument of Section 9 applies to the managed log too |

### 3.2 The traditional broker

| Product | Latest verified, and the dates that matter | Role against Solace's three jobs |
|---|---|---|
| **IBM MQ** | **10.0** announced 21 April 2026, generally available **16 June 2026** for Multiplatforms and **19 June 2026** for z/OS; LTS supported for a minimum of five years from June 2026. New in 10.0: **Native HA and a Cross-Region Replication Add-On**; MQ Agents for AI-assisted diagnostics; post-quantum TLS; Kafka Connect framework included with MQ. Source: IBM announcement AD26-0278, read 2026-12-25 | Transactional queue and JMS broker with mainframe affinity; hierarchy in topics since MQ 7; topology is configured, not learned (§6) |
| **TIBCO Enterprise Message Service (EMS)** | 10.5.1 released September 2026; 10.5.0 in February 2026; 10.4.0 in February 2025; 8.7.0 (July 2023) went out of support on 30 September 2025. Source: docs.tibco.com release notes and support.tibco.com, read 2026-12-25 | JMS broker for legacy Java estates; sibling to TIBCO FTL for the latency job |
| **Apache Artemis** (renamed from ActiveMQ Artemis) | 2.57.0 released 9 September 2026; the rename to Apache Artemis arrived at 2.50.0 on 23 January 2026, per the project's own activemq.org guide (page checked 6 December 2026) | Open-source JMS/AMQP broker with a queue-centric model; no mesh |
| **ActiveMQ Classic** | 6.4.0 released 27 October 2026 (6.3.x and 5.19.x also maintained), same project source | The older JMS broker line; still maintained, still queue-centric |
| **RabbitMQ** | 4.4 in October 2026 (commercial support to 31 October 2028); 4.3 in April 2026; 4.2 on 27 October 2025. Sources: rabbitmq.com/commercial-features and the 4.2.0 GitHub release, read 2026-12-25 | Queue-first broker with AMQP 0-9-1 and 1.0, MQTT and STOMP heads, quorum queues and Streams; commercial edition is Broadcom's VMware Tanzu RabbitMQ (Broadcom completed the VMware acquisition on 22 November 2023) |

### 3.3 The lightweight broker

| Product | Latest verified, and the dates that matter | Role against Solace's three jobs |
|---|---|---|
| **NATS** (with JetStream) | 2.12.14 released 30 July 2026; 2.12.0 introduced atomic batch publish, counter streams and delayed message scheduling. **Graduated from the CNCF** - announced 10 November 2026 at KubeCon North America (cncf.io announcement; the CNCF project page records the move to Graduated on 2 November 2026). Source: docs.nats.io, github.com/nats-io/nats-server, cncf.io, read 2026-12-25 | Subject-addressed messaging with a first-class request-reply and JetStream for retention; no protocol translation hub, no VPN tenancy; superclusters and leaf nodes provide a topology (§10) |
| **RabbitMQ** (open source) | MPL 2.0; see §3.2 for versions | Lightweight in footprint, not in model; a queue broker |

### 3.4 The MQTT brokers

| Product | Latest verified, and the dates that matter | Role against Solace's three jobs |
|---|---|---|
| **EMQX** | EMQX Enterprise 6.0 launched 30 September 2025 (release notes dated 2025-09-29; 6.0.5 on 4 December 2026). 6.0 adds message queuing (including Last Value Queues) and multi-tenancy. **Licence**: from **5.9** EMQX is under the Business Source License 1.1, announced 7 May 2025; versions through 5.8 remain Apache 2.0; the BSL additional use grant permits single-node production, so clustered production needs a commercial licence. Sources: emqx.com changelogs, EMQ press release 2025-09-30, emqx.com licence FAQ | Device-edge broker (Jobs A and B at the edge); no JMS, no mainframe affinity, no cross-site fabric of its own |
| **HiveMQ** | HiveMQ 4.58 released 8 December 2026; 4.55 LTS on 1 September 2026; 4.28.33 maintenance on 8 December 2026; HiveMQ Community Edition 2026.6 on 17 December 2026. Source: hivemq.com/changelog, read 2026-12-25 | Enterprise MQTT broker with clustering; the company also launched "HiveMQ Platform" for industrial data on 9 September 2026 (hivemq.com/news) |

### 3.5 The latency transports

| Product | Latest verified, and the dates that matter | Role against Solace's three jobs |
|---|---|---|
| **Aeron** | 1.54.4 released 9 December 2026; 1.54.3 on 25 November 2026 - a cadence measured in weeks. Aeron Transport provides UDP unicast, multicast and IPC; Aeron Cluster provides Raft-replicated state machines. Source: github.com/aeron-io/aeron releases; real-logic.org, read 2026-12-25 | Job A: the transport itself. Not a broker: no queues, no tenancy, no routing to unknown subscribers |
| **Chronicle Queue** | 2026.10 released 21 December 2026 (2026.9 on 27 November 2026). Source: github.com/OpenHFT/Chronicle-Queue releases, read 2026-12-25 | Job A and part of Job B, embedded: a persisted, memory-mapped queue inside the application, with replication in the enterprise edition |
| **ZeroMQ** | libzmq 4.3.5 released 9 October 2023; relicensed to MPL 2.0 in that release. Source: github.com/zeromq/libzmq releases, read 2026-12-25 | Job A as a socket library: no broker, no persistence, no ops surface - and no release in the repository since 2023, which is a maintenance-risk fact rather than a verdict |
| **TIBCO FTL** | Named in the TIBCO EMS 10.5.1 release notes (September 2026) as the compatible low-latency messaging product, version 7.1.2 or later, alongside TIBCO Rendezvous 8.8.1 or later. Source: docs.tibco.com EMS 10.5.1 release notes, read 2026-12-25 | Job A within the TIBCO suite |
| **DDS** | Owned by [dds_guide.md](dds_guide.md); the data-centric pub/sub model with no broker in the data path | Job A in the trading-floor sense; not re-derived here |

### 3.6 The cloud-native pub/sub

| Product | Latest verified, and the dates that matter | Role against Solace's three jobs |
|---|---|---|
| **Amazon EventBridge** | Generally available 11 July 2019 ("Introducing Amazon EventBridge", aws.amazon.com, posted 11 July 2019). Content-based event patterns; rules route to targets | Job B inside one cloud; no hierarchical topic tree; no cross-site routing fabric across clouds |
| **Amazon SNS / SQS** | SNS topics with attribute-based filter policies (exact match, prefix, anything-but, and wildcard patterns on *attribute values*, with a documented complexity budget of 100 points and at most 3 wildcards per pattern - docs.aws.amazon.com SNS filter-policy constraints, read 2026-12-25); SQS queues | Job B inside one cloud, by attribute not by topic hierarchy |
| **Azure Event Grid** | Generally available 30 January 2018 (azure.microsoft.com "Announcing the general availability of Azure Event Grid"; week-of-29-January-2018 round-up) | Event routing inside Azure, HTTP/MQTT delivery in the namespaces generation |
| **Azure Service Bus** | Subscriptions carry **SQL filters, correlation filters or boolean filters** evaluated against system and application properties - `LIKE` patterns over property values, not wildcards over topic names (learn.microsoft.com topic-filters and filter examples, read 2026-12-25). Geo-Replication is a **Premium-tier** feature, primary-secondary, one secondary, and "you can't read or write on the secondary regions" (learn.microsoft.com service-bus-geo-replication, read 2026-12-25) | Jobs B and C inside Azure, with a configured active-passive geo-pair rather than a mesh |
| **Google Cloud Pub/Sub** | Generally available 12 August 2015 (Google Cloud blog, "Announcing General Availability of Google Cloud Dataflow and Cloud Pub/Sub"). A subscription attaches to one topic and may carry a filter on **attributes only, not message data**; a filter cannot be changed or removed once applied (docs.cloud.google.com pubsub subscription properties and filtering, read 2026-12-25) | Job B in GCP, attribute-filtered, one topic per subscription |

### 3.7 In-transaction and embedded options

| Option | What is verified | Role against Solace's three jobs |
|---|---|---|
| **Oracle Transactional Event Queues (TxEventQ)** | Database-integrated queuing: "because they are implemented in database tables ... enqueues and dequeues can be incorporated in database transactions without requiring distributed transactions"; supported by Oracle Data Guard; the 23ai documentation describes refined Kafka Java API compatibility so Kafka producer/consumer code can use TxEventQ instead of a Kafka broker. Source: docs.oracle.com AQ/TxEventQ guides (23ai, 26), read 2026-12-25 | Job B when the producer's transaction and the queue are the same transaction - which for a payment instruction to a core banking system is often exactly the requirement |
| **The outbox table** | The transactional outbox pattern - write the event to a table in the same transaction, and a worker publishes it - is named in [solace_platform_guide.md](solace_platform_guide.md) §13 as a correct answer for a large class of banking integration problems | Removes the need for a broker entirely on the internal hop; no fan-out, no routing, no replay |
| **IBM MQ on z/OS** | Co-resident with CICS and IMS, with JMS via MQ classes and the mainframe as a native platform ([solace_platform_guide.md](solace_platform_guide.md) §11) | Job B where the consumer is the mainframe |
| **Chronicle Queue / Aeron in-process** | See §3.5 | Job A embedded in the application |

Two facts about this family deserve emphasis, because they are the facts a tired architect forgets. First, the in-transaction options are not "messaging platforms" and will not replace a mesh, a wildcard router or a client library ecosystem; they replace the *internal* hop, which is often the hop that pays for a broker licence. Second, the strongest version of "we do not need a broker" is not a lighter broker - it is a database transaction and an outbox, and it is available to every JDBC application the bank already runs.

---

## 4. Compare by Job, Not by Product

A matrix of families against jobs, with the cells honest rather than promotional. The legend is deliberately blunt: **F** first-class (the family was designed for this), **W** workable with design or a second component, **X** not this family's job.

| Axis | Log (Kafka, Pulsar, Redpanda, Kinesis) | Traditional broker (IBM MQ, TIBCO EMS, Artemis, RabbitMQ) | Lightweight (NATS, RabbitMQ) | MQTT broker (EMQX, HiveMQ) | Latency transport (Aeron, Chronicle, ZeroMQ) | Cloud pub/sub (EventBridge, Service Bus, Pub/Sub) | In-transaction (TxEventQ, outbox) |
|---|---|---|---|---|---|---|---|
| **Job A - latency fan-out** | X - batched, disk-first; not a microsecond distributor | X - reliability workhorse, not the design centre | W - NATS core is fast and fan-out-shaped; no numbers verified here | W - for devices, not for trading floors | **F** - the transport's reason to exist; no broker-side fan-out to unknown subscribers | X - network hop and managed service | X |
| **Job B - protocol bridge** | W - via Connect connectors, one per protocol; broker itself speaks Kafka | **F** - JMS, AMQP, MQTT, REST heads; MQ-native mainframe; hierarchy in the topic tree | W - NATS has an MQTT/AMQP gateway in preview from Synadia; RabbitMQ has multi-protocol heads | W - MQTT in, bridge out; no JMS/mainframe affinity | X | W - within one cloud's identity and filter model, by attribute | **F** - for the single internal hop; not for fan-out |
| **Job C - multi-site mesh** | W - mirroring is a configured choice (MM2, Cluster Linking); no learned routing table | W - clusters, channels, MQ 10.0 cross-region replication; topology is configured | W - NATS superclusters and leaf nodes; interest-based across gateways | X - bridges, per pair | X | W - geo-replication is active-passive (Service Bus); nothing cross-cloud | X |
| **Protocol interop** | W - client libraries everywhere; wire protocols need connectors | **F** - the widest set of native heads in one product | W - core NATS is its own protocol; MQTT/AMQP via gateway or plugin | W - MQTT only | X - one API, one language family per client | W - HTTP/AMQP/MQTT endpoints, cloud-specific | X |
| **Multi-tenancy** | W - topics and ACLs, quotas; tenancy is a convention | W - queue managers, channels, authorities; heavy but expressible | W - NATS accounts; RabbitMQ vhosts | W - EMQX 6.0 adds tenant isolation; session-oriented | X - single application | W - namespaces and IAM; tenancy is the cloud account | W - database schemas and users |

Read the matrix by column and the shape of the thesis appears: **no column has an F in more than two rows, and the two Fs are never the same two.** The traditional broker has two Fs (Job B, protocol interop) and no F for latency or the mesh. The transport has one F. The log has none of the three as first-class, which is not a criticism of the log - it is a statement that the log was designed for a different axis, retention, which is the sibling guide's territory.

What each family is first-class at, and where it is weak:

| Family | First-class at | Weak at |
|---|---|---|
| **The log** | Retention, replay, partition order, throughput, ecosystem and hiring market; KIP-932 now gives production-ready per-record acknowledgement in 4.2 | Routing by topic hierarchy to non-Kafka consumers; a broker-side protocol bridge; anything measured in microseconds |
| **The traditional broker** | Transactional queues, JMS, mainframe affinity, a 30-year operational skill base, and - since June 2026 - a first-party cross-region replication option (MQ 10.0) | Elastic fan-out economics; cloud-native packaging; a routing table that learns; the licence is sized per processor or per value unit rather than per message, which is a different kind of floor |
| **The lightweight broker** | Footprint, request-reply, a single binary, subject wildcards that look like a topic tree (NATS), edge reach via leaf nodes | Transactions with an external database, protocol translation breadth, tenancy depth, and a governance history worth reading (§7) |
| **The MQTT broker** | Device connections at scale, QoS semantics over unreliable links, retained and last-value state | Everything a bank means by "messaging": JMS, mainframe protocols, transactional enqueue with the core, cross-site routing |
| **The latency transport** | Deterministic latency, multicast fan-out, and (Aeron Cluster) replicated state machines | Being a broker at all: queues, tenancy, routing to subscribers it has not met, protocol translation, operations |
| **Cloud-native pub/sub** | Zero fleet, zero upgrade calendar, elastic capacity, identity already integrated, filtering already paid for | Hierarchical topics, cross-cloud federation, active-active multi-region (Service Bus geo-replication is active-passive), and a portability story |
| **In-transaction** | Atomicity with the business transaction, no new failure domain, no new licence | Fan-out beyond the database, cross-site routing, protocol variety, capacity beyond the database tier |

---

## 5. Kafka as the Alternative: The Strongest Case and the Honest Gap

Kafka is the strongest single candidate, and the honest case for it is stronger in December 2026 than it was in December 2025. This section states the case at its best and then states the gap that remains, claim by claim, each verified at source during this pass.

### The case: what Kafka covers, and now covers better

**It covers the record and the durability outright.** Kafka's retention is the product: a partitioned commit log with retention by time or size, replay by resetting a consumer's offsets, replication as part of the same mechanism, and tiered storage to object storage since 3.6 ([kafka_alternatives_guide.md](kafka_alternatives_guide.md) §1, §2; [solace_platform_guide.md](solace_platform_guide.md) §11). Against Solace's retention - a spool plus a replay log that is evicted oldest-first when full, scoped to a Message VPN, and not replicated to the DR site - Kafka is not merely better, it is a different kind of thing. The sibling guide's retention row ends "Kafka, decisively. Solace's retention is a delivery aid; Kafka's is the product" ([solace_platform_guide.md](solace_platform_guide.md) §11).

**It covers the queue case now, and this is new.** Queues for Kafka (KIP-932) introduces **share groups**: consumers cooperatively consume from a topic without each partition being owned by one consumer, with **per-record acknowledgement and a count of delivery attempts**. Kafka 4.1.0 (2 September 2025) shipped it as **preview**; the Kafka 4.2 upgrade notes (4.2.0 released 17 February 2026) state that "Queues for Kafka (KIP-932) is **production-ready in Apache Kafka 4.2**" (kafka.apache.org/42/getting-started/upgrade, read 2026-12-25). For an estate that left Solace because it wanted per-message acknowledgement, redelivery and competing consumers, this removes the most-cited reason not to use Kafka. It does not remove the routing or protocol gaps below.

**It has the ecosystem and the hiring market.** Connect, Streams, ksqlDB, Schema Registry, MirrorMaker 2, client libraries in every language, and managed offerings from every major cloud ([kafka_alternatives_guide.md](kafka_alternatives_guide.md) §1). Solace's population of trained operators is smaller and vendor-trained ([solace_platform_guide.md](solace_platform_guide.md) §11, §13). A bank that is leaving Solace is moving toward a larger labour market, and that is a real argument.

**Its cross-site story is a mirroring decision, not a routing table.** MirrorMaker 2 replicates between clusters; Confluent's Cluster Linking connects clusters directly, in Confluent Platform and Confluent Cloud, with Confluent Platform 7.0.x or later and Kafka 3.0.x or later supported as sources, and Confluent Platform 8.0 released 11 June 2025 built on Kafka 4.0 (docs.confluent.io cluster-linking and versions-interoperability, read 2026-12-25). Confluent's own documentation frames Cluster Linking as "easy to build multi-datacenter, multi-region, and hybrid cloud deployments" - a link, configured per pair, rather than a subscription-propagating mesh. For a two-site bank (Singapore and Tokyo) that is usually the right shape. For six sites and two clouds it is six or more links and a topology document.

### The gap: four things Kafka does not do, each verified

**1. It does not route by topic hierarchy to things that are not Kafka consumers.** Kafka topic names are flat strings. A consumer group subscribes to topic names or to a **regex over topic names**, with the resolution moving server-side under KIP-848 ([solace_platform_guide.md](solace_platform_guide.md) §11 and its claim 29, verified against the Kafka KIP and the `subscribe(Pattern)` javadoc). There are no level-aware wildcards and no wildcard in the middle of a name. More importantly, "routing" in Kafka ends at a Kafka consumer: there is no broker-side notion of a destination that is a JMS queue, an MQ queue on z/OS, or an MQTT device. Solace's routing table answers "who is interested in this topic, anywhere in the network, in any protocol"; Kafka's answers "which partitions of this topic does this group read".

**2. The protocol bridge is a connector problem, not a broker feature.** The Kafka broker has native Kafka protocol and client libraries; it has no native AMQP, MQTT or REST heads ([solace_platform_guide.md](solace_platform_guide.md) §11). Bridging to IBM MQ is Kafka Connect with the MQ source and sink connectors - and, since IBM MQ 10.0, the Kafka Connect framework is **included with MQ**, together with simplification of the MQ-Kafka connector configuration using the Kafka XML converter (IBM announcement AD26-0278, 21 April 2026). So the bridge is real, supported and often free of a Solace connector licence. What it is not is a publish: every external protocol becomes a connector deployment, a connector runtime to operate, a schema mapping to maintain, and a second place where delivery guarantees are configured. A connector is a different thing from a protocol head on the broker, and the difference shows up in the on-call rota before it shows up in a benchmark.

**3. Order is per partition, structurally.** Order in Kafka is a property of the log, not a consumer's configuration; Solace can be configured into total order (exclusive queue), per-key order (partitioned queue) or deliberate disorder (non-exclusive queue) ([solace_platform_guide.md](solace_platform_guide.md) §11). An estate that relied on the middle setting - order per account, or per trade ID, with parallel consumers - gets it in Kafka by keying messages to partitions and accepting that the key space has to be designed. That is a design task with a cost, not a configuration flag, and it is the task most often under-estimated in a Solace-to-Kafka migration.

**4. Cross-site is a topology you configure and pay for twice.** Mirroring replicates data; it does not propagate interest. A new consumer in Tokyo does not make a subscription appear in Singapore - it reads a replicated topic, and the replication must already exist. The licence arithmetic is different too: Kafka has no licence floor, but a mirror cluster is another cluster to run, monitor and upgrade, and Kafka's release cadence is three releases a year (kafka.apache.org/community/downloads: "The project goal is to have 3 releases a year, which means a release every 4 months").

### The honest summary of the Kafka case

For **Job B where the events are records**, Kafka plus Connect is a credible replacement and in many banks a strictly better one, because the durability and replay are better than Solace's and the queue case is now served. For **Job A**, Kafka is the wrong instrument and the estate should not read its latency claims into a Kafka deployment. For **Job C**, Kafka gives you a mirror when you wanted a mesh - which is a real answer if the estate has two sites and a known set of consumers, and a poor one if it has an unbounded set of consumers who deploy without telling anyone.

---

## 6. IBM MQ and TIBCO EMS: The Conservative Case

The conservative candidate is the one the bank already knows: IBM MQ for the transactional and mainframe estate, TIBCO EMS for the JMS estate that was built around TIBCO. This section states what these products own, what has changed in 2026, and what the ownership situation of TIBCO actually is - verified, not remembered.

### What IBM MQ owns, and the 2026 change

The architectural differences from Solace are already stated axis by axis in [solace_platform_guide.md](solace_platform_guide.md) §11, and are not repeated: MQ's primary object is the queue; its hierarchy in topics has existed since MQ 7 with `/` separators, `+` for one level and `#` for zero or more levels; routing across queue managers is a configured topology of clusters and channels rather than a learned subscription table; and the mainframe is native rather than bridged as a small add-on, with MQ for z/OS, CICS and IMS co-residency and JMS via MQ classes (IBM Docs, topic-based wildcard scheme, MQ 9.4.x, read 2026-12-25).

What has changed, and matters to the mesh question, is **IBM MQ 10.0**:

| Fact | Verified detail | Source (read 2026-12-25) |
|---|---|---|
| Availability | Announced 21 April 2026; Multiplatforms generally available **16 June 2026**; MQ for z/OS **19 June 2026**; LTS supported for a minimum of five years from availability | IBM announcement AD26-0278; IBM community blog by Ian Harwood, 11 June 2026 |
| High availability | **Native HA** replicates a queue manager's log to three instances, one active at a time, and since 9.4.4 is available on Linux and preferred over RDQM in most circumstances | IBM Docs, IBM MQ 10.0.x "Configuring high availability and disaster recovery" |
| Cross-region replication | **Cross-region Replication (CRR) in Native HA**: a queue manager is replicated **asynchronously across regions**; unplanned failover and planned switchover, "with the latter providing a recovery point objective of zero" | IBM announcement AD26-0278 |
| Packaging of that capability | "IBM MQ Native HA and Cross-Region Replication **Add-On**" is a separately listed program, with a non-production variant | Same announcement, availability table |
| Kafka bridge | Kafka Connect framework **included with MQ**; MQ source and sink connectors; Kafka XML converter packaged | Same announcement |
| Operations | MQ Agents for AI-assisted diagnosis (message build-up, channel issues, dead-letter queue problems) | Same announcement |

Put plainly: **as of June 2026 the conservative broker has a first-party answer to two of Solace's three jobs** - the mesh (CRR, an asynchronous cross-region pair, with RPO zero on planned switchover) and the protocol bridge (its own protocol heads plus Kafka Connect for Kafka). The answer is sold as an add-on to the base product, which is the part a business case must capture. It is also point-to-point: CRR replicates a *queue manager* across regions; it is not a subscription-propagating mesh, and nothing in the announcement says otherwise.

The cost shape is different from Solace's and should be read carefully. IBM's ordering information for MQ 10.0 lists **Virtual Processor Core** and **Per Processor Value Unit** licences for MQ Advanced (part numbers revised in the announcement, "IBM MQ Advanced with AI Agents Virtual Processor Core License" and "…Per Processor Value Unit License"). That is a processor-based metric, not a connection-based one: the floor is cores in the estate, not subscribers. No list price was read in this pass, which is itself worth stating - the vendor publishes part numbers, not prices, and any comparison requires both parties' written quotes.

One further correction to the usual framing: "MQ is legacy" is wrong in 2026. MQ 10.0's announcement leads with resiliency, post-quantum TLS, MQ Agents and Kafka connectivity, and updates its Java, JMS and Jakarta client classes for Java run times 8 through 25. A bank deciding between MQ and something newer is not deciding between maintained and unmaintained; it is deciding between two maintained products with different metrics.

### What TIBCO EMS owns - and who owns TIBCO

TIBCO Enterprise Message Service is the JMS broker of the TIBCO estate: destinations, queues and topics, JMS 2.0 (`javax.jms`) and Jakarta Messaging 3.0 (`jakarta.jms`) in two sets of jar files, with clients for Java, .NET, C and COBOL (docs.tibco.com, EMS 8.7.0 release notes, July 2023; EMS 10.5.1 release notes, September 2026). It is genuinely still developed: 10.4.0 in February 2025, 10.5.0 in February 2026, 10.5.1 in September 2026, with 8.7.0 out of support since 30 September 2025 (support.tibco.com). The low-latency sibling in the same suite is TIBCO FTL, named as a compatibility dependency in the EMS 10.5.1 release notes (FTL 7.1.2 or later; TIBCO Rendezvous 8.8.1 or later).

The ownership history is the part that is usually stated from memory and should not be:

| Date | Event | Source (read 2026-12-25) |
|---|---|---|
| December 2014 | Vista Equity Partners acquires TIBCO Software for $4.2 billion; taken private | Wikipedia "TIBCO Software" (secondary; the $4.2 billion figure is also cited in Cloud Software Group coverage) |
| 31 January 2022 | Vista and Evergreen Coast Capital agree to acquire Citrix for $16.5 billion; Citrix to be merged with Vista's TIBCO portfolio | Wikipedia "Cloud Software Group"; cloud.com press release referenced from TIBCO's own blog |
| September 2022 | Take-private closes; **Cloud Software Group** formed with Citrix and TIBCO combined; TIBCO operates as a business unit of CSG | TIBCO blog, "Introducing Cloud Software Group", 20 October 2022; cloud.com/news; Wikipedia |
| 2025 | CSG acquires Arctera from The Carlyle Group (August 2025) - recorded because it shows the parent is still buying, not selling | Wikipedia "Cloud Software Group" |
| **June 2026** | **CSG splits Citrix and TIBCO into separate legal entities**; sources say the reorganisation is permitted under the credit agreement and that CSG is "exploring running them as independent units" | 9fin, "Cloud Software Group splits Citrix and TIBCO into separate entities", June 2026; Bloomberg Law, "Cloud Software Repays $880M Bridge Loan", 3 September 2026 ("has since moved those businesses into separate legal entities while exploring running them as independent units") |
| November 2026 | CSG markets $2 billion of senior secured notes to refinance debt due 2029 | Bloomberg, 2 November 2026 (paywalled; headline and summary retrieved) |

So the correct answer in December 2026 is: **TIBCO is not owned by Citrix, and has not been since the 2022 combination; it is a business unit of Cloud Software Group, which is owned by Vista Equity Partners and Evergreen Coast Capital (Elliott), and in 2026 CSG has separated Citrix and TIBCO into distinct legal entities while exploring running them independently.** Two cautions. The 2026 separation was reported by trade and financial press; **no primary Cloud Software Group statement on it was located in this pass**, so it is marked flagged in the audit rather than verified. And a private-equity owner that has been through a take-private, a merger, a separation and a bond refinancing in four years is a fact about vendor stability that an architect should write down rather than discover during a renewal.

There is a practical consequence for the alternatives question: an EMS replacement decision in a bank is bundled with FTL, Rendezvous, BusinessEvents, ActiveMatrix and the rest of the TIBCO stack. The licence is rarely for EMS alone, and the "alternative" is rarely one product.

### What the conservative case does not cover

Neither MQ nor EMS is a cloud-native elastic pub/sub, neither prices like the cloud, and neither gives the bank the thing the cloud gives it free: nothing to install. A bank that consolidates *onto* MQ moves its licence from a connection metric to a processor metric, which may be cheaper or much more expensive depending on the estate's core count - and the estate will not know which until it models both. That is the honest conservative case: it is defensible, it is now more capable than its reputation, and it is not automatically cheaper.

---

## 7. NATS, RabbitMQ and the Lightweight Alternatives

### NATS: the closest thing to a topic tree without a broker licence

NATS is the most interesting of the lightweight candidates for a Solace replacement because its addressing model looks like Solace's. Subjects are dot-separated tokens; the **single-token wildcard `*`** matches exactly one token; the **multi-token wildcard `>`** matches one or more tokens and must be the last token; **wildcards are subscriber-only** - a publisher always names a full subject (docs.nats.io "Subjects & wildcards", read 2026-12-25). That is close to Solace's `/` hierarchy with `*` and `>` (and Solace also forbids wildcards in publish topics - [solace_platform_guide.md](solace_platform_guide.md) §4, claim 13). Two differences a migration will hit: NATS `foo.>` does **not** match `foo` (the docs are explicit), while MQ's `#` and RabbitMQ's `#` do match zero segments; and NATS has no `!` subscription-exception operator.

Everything else NATS has is real and verified:

- **Request-reply** as a first-class pattern, with a reserved `_INBOX` subject and a per-connection wildcard subscription (docs.nats.io request-reply). A bank's request-reply pairs - balance enquiry, risk check - are things Solace does awkwardly and NATS does natively.
- **JetStream** for durability: streams with limits, consumers with acknowledgement policies, stream mirroring and sourcing (docs.nats.io upgrade-to-2.12; the 2.12.0 release added atomic batch publish, counter streams and delayed message scheduling). This is retention, but it is not a partitioned commit log, and the sibling guide's taxonomy treats it as its own category.
- **Superclusters and leaf nodes** for the topology job: gateways join clusters and forward only where there is interest on the other side, with geo-affinity keeping queue-group traffic local; leaf nodes dial out from edge sites and bridge subject interest (docs.nats.io super-clusters, leaf-nodes; see §10).
- **Governance**: NATS was accepted into the CNCF at the incubating level in March 2018 and **graduated**, announced 10 November 2026 (cncf.io announcement; the CNCF project page records the Graduated date as 2 November 2026). That matters because of what happened in 2025: Synadia, the company behind NATS, announced an intent to withdraw the server from the CNCF and move it to a Business Source License; after several days the CNCF and Synadia announced an agreement on 1 May 2025 under which Synadia transferred the NATS trademark registrations to the Linux Foundation without forking the project, while the CNCF retained control of the project's infrastructure and assets (InfoQ, 26 May 2025; CNCF blog, 1 May 2025). **A lightweight alternative has governance risk too** - the argument that open source is inherently safer than a private vendor does not survive contact with that week. The graduation in 2026 is the reassuring postscript, not a rebuttal.
- **Protocol reach**: Synadia's MQ Gateway is in public preview, described as letting MQTT and AMQP clients point at a gateway so that "every message becomes a NATS message", with no extra broker to run (Synadia newsletter, November 2026). That is a bridge, not a hub, and it is a preview.
- **Versions**: 2.12.14 released 30 July 2026; CNCF announcement names NATS Server 2.16 as targeted for March 2027 (cncf.io, 10 November 2026).

### RabbitMQ: the broker whose topic exchange is closer to Solace than Kafka's

RabbitMQ's topic exchange is the other addressing model worth knowing before a migration: routing keys are dot-separated segments, `*` matches **exactly one** segment, and `#` matches **zero or more** segments - so `audit.events.#` matches `audit.events` itself, and `regions.na.cities.*` does not match `regions.na.cities` (rabbitmq.com/docs/4.3/exchanges, read 2026-12-25). If a Solace estate's topic tree is the thing being preserved, RabbitMQ's binding model is a shorter translation than Kafka's regex-over-flat-names, or NATS's subjects - at the cost of moving from a routing table that propagates across a mesh to bindings on one exchange in one broker.

RabbitMQ is MPL 2.0 and free to run; the commercial edition is Broadcom's Tanzu RabbitMQ, following Broadcom's acquisition of VMware (completed 22 November 2023), with the release table showing 4.0 in September 2024, 4.1 in April 2025, 4.2 in October 2025, 4.3 in April 2026 and 4.4 in October 2026, and commercial support for 4.4 to 31 October 2028 (rabbitmq.com/commercial-features, read 2026-12-25). RabbitMQ 4.2.0 (27 October 2025) changed the default for the AMQP 1.0 `durable` field to `false` to comply with the specification, and added SQL filter expressions for consuming from streams - server-side filtering by an AMQP 1.0 client (github.com/rabbitmq/rabbitmq-server release v4.2.0). One flagged cost data point: a third-party consultancy report states that from 10 April 2025 Broadcom requires a minimum order of 72 cores for every Tanzu product, including Tanzu RabbitMQ, raised from a 16-core minimum (acemq.com blog). That is a secondary source and is marked flagged in the audit, but a bank should check it before assuming the commercial floor is small - a 72-core minimum is not a lightweight commitment.

### The durable-streaming question

Both lightweight options answer "can it retain?" with a qualified yes. NATS JetStream retains and replays with streams and consumers, and mirrors and sources across a leaf link; RabbitMQ has Streams and quorum queues. What neither answers is the *record* question: neither is a partition-ordered, offset-addressed log with the ecosystem of consumers, connectors and stream-processing libraries that a record store implies. If the events being moved are records, the lightweight answer is the wrong shape; if the events are messages with a retention window, JetStream and Streams are defensible.

### Why "it is lighter" is not a business case by itself

Four reasons, each of which shows up in a real migration.

1. **"Lighter" prices the wrong thing.** Footprint is not the cost line. The cost lines are the licence (if any), the brokers (however light), the upgrades (every product has a cadence), the on-call surface (every product has a 03:00), and the migration (which is a function of what does not survive - Section 11). A single-binary broker with a three-node quorum, a certificate rotation and a version cadence is still a fleet, even if it fits in 20 MB.
2. **Light usually means the guarantee you need is missing, so you add components.** If the estate needs transactional enqueue with the core banking database, per-protocol heads and cross-site routing, a lightweight broker needs three companions to get there, and the sum is no longer light - it is Solace's territory, assembled by the bank, with the bank owning the integration.
3. **Light usually means a thinner operator population.** Solace's criticism in its own guide is that its trained population is thin ([solace_platform_guide.md](solace_platform_guide.md) §13). NATS's and RabbitMQ's operator populations are larger in absolute terms and thinner in banking-specific depth; neither vendor publishes a certification count that would settle it. The question is not whether a product is easy to run, but whether the people who can run it at 03:00 are in the building.
4. **The competitor to "lighter" is not Solace - it is "less".** If the estate's messaging volume is small and its topology simple, the correct answer is the one [solace_platform_guide.md](solace_platform_guide.md) §13 gives: a table in the database, an outbox, a polling worker, and no broker. A lightweight broker chosen to replace a heavyweight one sometimes just relocates the problem; deleting the requirement deletes the problem.

---

## 8. MQTT and the Device Edge

An MQTT broker is the right replacement for exactly one slice of a Solace estate - the device edge - and the wrong replacement for the other two. This section says where the line is, using the protocol's own specification rather than the marketing of its brokers.

### What the protocol guarantees, per the specification

MQTT 5.0 is an OASIS Standard dated **7 March 2019** (docs.oasis-open.org/mqtt/mqtt/v5.0, read 2026-12-25). It defines three qualities of service: at most once (QoS 0), at least once (QoS 1), and **exactly once (QoS 2)** - section 4.3.3, "QoS 2: Exactly once delivery". Three properties of that guarantee matter to a bank, and all three are in the specification rather than in any vendor's opinion:

1. **It is a hop guarantee.** QoS 2 is a four-packet exchange (PUBLISH, PUBREC, PUBREL, PUBCOMP) between a sender and a receiver, after which both sides may forget the packet identifier. The specification's own example notes that a message published at QoS 2 and delivered to a subscriber granted QoS 1 is delivered at QoS 1, "so that Client might receive duplicate copies of the Message". Exactly-once is a property of a link, not of a business transaction.
2. **It does not reach the application's database.** The specification defines delivery between client and server and between server and client. It defines no transaction manager, no two-phase commit and no enlistment of an application's database - so the gap between "the broker considers the message delivered" and "the payment instruction is committed" remains the application's to close, with sequence numbers, idempotency or a database transaction.
3. **A premium broker may downgrade it, and the specification allows it.** Solace's own MQTT 3.1.1 conformance documentation states: "QoS 2 messages from clients are accepted but are treated as QoS 1 messages. QoS 2 subscriptions from clients are accepted but are downgraded to QoS 1. Both of these behaviors are allowed by the specification" (docs.solace.com, MQTT 3.1.1 conformance specification, §4.3.3, read 2026-12-25). The vendor that sells the protocol bridge is telling the reader that an MQTT QoS 2 stripe is not an end-to-end exactly-once contract. An estate migrating a Solace MQTT endpoint to another MQTT broker should not treat that migration as a guarantee upgrade, or even a guarantee change.

### Where an MQTT broker genuinely wins

- **Device fan-in at scale.** Millions of connections over unreliable links, small payloads, intermittent connectivity - ATMs, branch sensors, building systems, delivery handhelds, merchant terminals. That is what QoS 1 and retained messages were designed for.
- **Last-value semantics.** "What is the latest state of this device" is a native MQTT pattern (retained messages), and EMQX 6.0 added Last Value Queues to the broker itself, "retain only the most recent update per key" (EMQ press release, 30 September 2025).
- **A source-of-truth tax on the payload size.** MQTT's small-payload heritage makes it a poor fit for large banking payloads, but a good fit for the telemetry *about* them.
- **A protocol the device ecosystem already speaks.** The alternative to an MQTT broker is not "another broker"; it is a gateway you write.

The candidates are well maintained and dated in §3.4: **EMQX** Enterprise 6.0 launched 30 September 2025 (6.0.5 on 4 December 2026) and, since version 5.9 in May 2025, is under BSL 1.1 with clustered production requiring a commercial licence; **HiveMQ** at 4.58 (8 December 2026) with 4.55 as its LTS (1 September 2026) and a Community Edition, the company being privately held and venture-backed - the third-party summaries reviewed in this pass describe two disclosed equity rounds (a €9.3m seed in 2021 and a €40m Series A in 2022, €49.3m in total) and no acquisition (flagged: secondary sources only; HiveMQ's own funding page was not read). HiveMQ's September 2026 launch of an industrial data platform is a statement about where its growth is, and it is not banking messaging.

### What an MQTT broker does not give a bank

Five gaps, stated without hedging, because each one is a design consequence:

1. **No JMS and no mainframe protocol heads.** An MQTT broker speaks MQTT. It does not give a JMS application a destination, does not speak the AMQP 1.0 or MQ protocol a core banking system uses, and has no CICS or IMS bridge. The protocol-bridge job (Job B) is not covered; it is re-homed to a bridge or a gateway component that the bank now operates.
2. **No fan-out to a subscriber that has not subscribed.** MQTT has hierarchical topics with wildcards and QoS, but the broker does not propagate subscriptions between sites as a routing table; the inter-site mechanism is a **bridge**, configured per pair, in the vendor's bridge extension. A mesh of bridges is a topology the bank maintains.
3. **No transactional enqueue with the core.** See the specification point above. There is no `XAResource`, no local database transaction and no two-phase commit in MQTT 5.0. A payment instruction that must commit in the core's transaction cannot be committed by an MQTT publish.
4. **A tenancy model that is not a Message VPN.** EMQX 6.0's press release claims "complete multi-tenancy" and enterprise isolation per tenant (EMQ, 30 September 2025; flagged in the audit, because the EMQX 6.0 product documentation was not read in this pass). Whatever that isolates, it is not the object [solace_platform_guide.md](solace_platform_guide.md) §8 describes: one Message VPN containing a topic space, its clients, authentication, ACLs, bridges, replication state, replay configuration and per-VPN limits, with five on the Enterprise software edition and one per Solace Cloud service. A tenancy unit that contains queues, replay and replication state is a different product surface from a tenancy unit that partitions MQTT sessions; the estate must check which one its regulation actually requires.
5. **No dead-message queue in the Solace sense.** MQTT retires a QoS 1/2 handshake or leaves the message with the session; it does not give an operator a per-queue dead-message destination with redelivery limits and an eligibility flag. That logic moves to the application.

### The line, in one sentence

**An MQTT broker replaces Solace at the device edge and nowhere else** - and if the estate's connection count is dominated by MQTT devices, that is a genuine finding: the licence's largest line may be a job that a device broker does for a fraction of the operational weight. Section 2's second question is how to discover whether this is the case.

---

## 9. Cloud-Native Pub/Sub: The Strongest Argument for Leaving

### The case at its strongest

The honest argument for leaving Solace is not that any of the alternatives is better. It is that **the bank already owns a broker it did not have to buy**. Every major cloud has a managed publish/subscribe service, included in the estate's cloud agreement, integrated with its identity and networking, with no fleet to patch, no HA group to size, no version cadence to follow and no connection-count licence. For an estate that is moving workloads to one cloud and has no cross-cloud requirement, the first question is not "which broker replaces Solace" but "why is there a broker here at all".

The services, dated: **Amazon EventBridge** generally available 11 July 2019 (aws.amazon.com, "Introducing Amazon EventBridge"); **Azure Event Grid** generally available 30 January 2018 (azure.microsoft.com); **Google Cloud Pub/Sub** generally available 12 August 2015 (Google Cloud blog). Amazon SNS and SQS are older still and are referenced without a launch date here because none was verified in this pass. All five are maintained, all five are documented, and none is going away.

### The filtering gap: an attribute bag is not a topic tree

This is the migration's central mechanics problem, and it is visible in each vendor's own documentation:

| Service | How a subscriber selects what it receives | Source (read 2026-12-25) |
|---|---|---|
| **Amazon SNS** | A subscription is per topic; a filter policy matches **message attributes** (exact, `anything-but`, prefix, and wildcard patterns on attribute *values*), with a documented complexity budget - 100 points total, at most 3 wildcards per pattern, no nested policy for attribute-based filtering | docs.aws.amazon.com, filter-policy constraints and string value matching |
| **Azure Service Bus** | A subscription carries a **SQL filter, correlation filter or boolean filter** evaluated against system and application properties; `LIKE` patterns over property values, not wildcards over topic names; filters cannot see the message body | learn.microsoft.com, topic-filters and filter examples |
| **Google Cloud Pub/Sub** | A subscription attaches to a **single topic** and may carry a filter on **attributes only, not message data**; the filter cannot be changed or removed once applied | docs.cloud.google.com, subscription properties and filtering |
| **Amazon EventBridge (content-based)** | Rules match fields in the **event body** (content-based event patterns) | aws.amazon.com EventBridge documentation; only the GA date and the content-based model are verified here |

The consequence is architectural, not cosmetic. A Solace estate's routing is a *tree*: `cymbal/payments/instruction/>` is expressed once on a queue and the broker computes the path. In a cloud pub/sub service the same intent becomes a *set of properties on each message* and a *filter per subscription* - so the topic hierarchy must be flattened into attributes, every publisher must be changed to emit them, and every subscription must be re-expressed as a filter. Worse, the two most important properties of the Solace model have no direct equivalent: a wildcard subscription that matches a subtree (SNS and Service Bus can express a prefix on a property, not a level-aware tree), and a queue whose subscription set is itself the routing table. Pub/Sub's immutability rule - a filter, once applied, cannot be changed - is a particularly sharp edge for an estate used to editing a subscription in Broker Manager.

### The mesh gap: geo-replication is not a mesh

Azure Service Bus is the cloud service with the most explicit multi-region data replication, and its own documentation draws the line: Geo-Replication is available on the **Premium tier**, is **primary-secondary**, supports **one** secondary region, and "**you can't read or write on the secondary regions**" (learn.microsoft.com, service-bus-geo-replication, read 2026-12-25). It replicates metadata and message data, and promotion moves the hostname. That is a disaster-recovery pair, correctly built and honestly described - and it is not active-active distribution, it is not a routing table, and it does not let a Tokyo consumer read a Singapore stream without a promotion.

No verification in this pass found a native, vendor-supported bridge from one cloud's event bus to another's; cross-cloud messaging is connected by applications, connectors or a broker that sits across the clouds - which is, of course, the thing Solace's mesh was sold to be. The cross-cloud question that made the mesh attractive in the first place ([solace_platform_guide.md](solace_platform_guide.md) §6) is not answered by choosing a cloud. It is answered by choosing one cloud and forbidding the others, which is a business decision with its own cost.

### The lock-in it re-creates

Solace's lock-in, as the sibling guide puts it, is located one layer lower than Confluent's: not a licence that restricts the protocol but a protocol that restricts the features - the full feature set rides SMF, and the open protocols are documented as lossier ([solace_platform_guide.md](solace_platform_guide.md) §14). Cloud pub/sub's lock-in is one layer higher and harder to see: **the routing rules, the filters, the event schema, the identity model and the delivery semantics are all expressed in the cloud vendor's API and priced in its units.** Leaving is not a broker swap; it is a rewrite of every publisher's property set and every subscriber's filter.

The sibling guide's measure of Solace's licence - connections, up to 100,000 in the largest service class, with the platform's own plumbing drawing from the same limits ([solace_platform_guide.md](solace_platform_guide.md) §12) - has a cloud analogue that is not a licence but a meter: the cloud services publish per-operation and per-unit prices on public pages. Those unit prices are not reproduced here because none was read in this pass; what is verified is the contrast that Solace publishes no price at all (§12), which means a cloud comparison is at least *possible to compute* before signing, and a Solace comparison is not.

### The verdict, withheld

This section does not say choose the cloud. It says that for an estate with one cloud, no cross-cloud requirement, no mainframe protocol bridge and no sub-millisecond fan-out, the cloud-native service answers Job B inside that cloud for a marginal cost, and the Solace licence is paying for jobs the estate is not doing. For an estate with two clouds and a mainframe, Section 9's argument reverses: the cloud service is a third silo, not a replacement.

---

## 10. The Event Mesh Without Solace

The mesh job (Job C) is the hardest to replace, because DMR is not a feature - it is a behaviour: subscriptions are advertised and summarised across the mesh, and messages are forwarded by interest, so a consumer that deploys in Tokyo changes the routing in Singapore without anyone configuring a link to it ([solace_platform_guide.md](solace_platform_guide.md) §6). This section asks what the alternatives actually offer for that behaviour, with the mechanism and the date of each.

| Option | Mechanism, as documented | What propagates | Active-active? | What it is not |
|---|---|---|---|---|
| **Kafka mirroring (MirrorMaker 2)** | Replication of topics between clusters for DR, aggregation or migration ([kafka_alternatives_guide.md](kafka_alternatives_guide.md) §2, §5) | Data and offsets, per configured topic set | Yes, with bidirectional replication configured by hand | Not interest-driven: a new consumer does not create replication |
| **Confluent Cluster Linking** | "Directly connect clusters and mirror topics from one cluster to another"; built into Confluent Server and Confluent Cloud; sources include Confluent Platform 7.0.x or later and Kafka 3.0.x or later; Confluent Platform 8.0 released 11 June 2025 (docs.confluent.io, read 2026-12-25) | Topic data and consumer offsets, per link | Active-active is a configuration of links in both directions, not a routing table | A link per pair; connections are explicit |
| **NATS superclusters and leaf nodes** | Gateways join clusters; "a gateway forwards a message to another cluster only when that cluster has a subscriber for it, and prefers a local worker over a remote one"; leaf nodes dial outbound and bridge subject interest; JetStream streams can be mirrored or sourced across the leaf link (docs.nats.io, read 2026-12-25) | **Interest** (subjects) across gateways and leaves | Yes, for NATS subjects: a subscriber in the remote cluster attracts traffic | Interest is NATS subject interest, not MQ queue or JMS destination interest; there is no queue with a subscription set and a spool |
| **Pulsar geo-replication** | Replication of messages between provisioned clusters that a tenant can access; "managed at the namespace level", enabled per tenant; individual topic partitions and non-partitioned topics are local to each cluster (pulsar.apache.org, geo-replication, 4.1 docs; Pulsar 5.0 LTS released 5 October 2026) | Data at namespace level | Yes - geo-replication is active-active by design within a namespace | Not routing: every cluster in the namespace receives the namespace's topics |
| **IBM MQ 10.0: clusters plus Native HA with Cross-Region Replication** | Clusters provide service availability and message routing by configured topology; Native HA replicates a queue manager's log to three instances; **CRR replicates a queue manager asynchronously across regions**, with unplanned failover and planned switchover at RPO zero (IBM announcement AD26-0278, 21 April 2026; availability 16 June 2026) | A queue manager across regions; queue-manager clusters across queue managers | DR pair (with active sites in a DR/HA RDQM configuration) | A configured topology: no subscription propagation, and CRR is an add-on |
| **Azure Service Bus Geo-Replication** | Premium tier, primary-secondary, one secondary, no reads or writes on the secondary (learn.microsoft.com, read 2026-12-25) | Metadata and message data to one secondary region | No - active-passive | Not a mesh |
| **An integration-platform mesh** | The event plane as a pattern: topic routing, bridging (MQ↔Kafka, Kafka↔MQ), global discovery - the category row in [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) line 431 | Whatever the platform's own connectors route | Depends on the platform | Integration architecture, not a broker; the pattern is owned by that guide |

Read the table and the answer is legible: **two families have interest propagation - NATS gateways and Solace DMR - and only one of them is a broker with queues, JMS and a mainframe connector.** NATS's gateway behaviour is the closest functional analogue to DMR in the whole table and it is genuinely close: "the interconnection of clusters ... a message crosses a gateway only when the other side has interest in its subject, and queue groups prefer local workers automatically" (docs.nats.io topologies, read 2026-12-25). It is interest propagation for subjects. It does not carry a JMS destination, an MQ queue handle or a Guaranteed-message spool across the link; and its cross-protocol reach is a preview gateway, not a broker head.

The ones that are *not* interest propagation are not inadequate - they are a different product. A Kafka mirror or a Cluster Linking pair is simpler to reason about, has better visibility (replication lag is a metric, not a silent subscription state) and, for a two-site bank with a known consumer list, is the correct design. That is the whole point of the matrix: the mesh is not a requirement, it is a preference for a particular failure mode.

### The failure-mode trade, stated honestly

The vendor's own guide notes that a mesh's failure mode is silence - a subscription that never propagated, a service with DMR off by default, a link down that nobody sees because the publisher reported success ([solace_platform_guide.md](solace_platform_guide.md) §6, §9). A mirrored topology fails loudly: consumers stop receiving, lag climbs, alerts fire, and the topology is a document someone can read. For a bank whose on-call rota is thin, **"more configuration, visible" can be an improvement on "less configuration, invisible"** - and that is an argument for leaving that has nothing to do with licence. It should be weighed against the opposite: a mirror has to be told what to replicate, so a new topic in Singapore is not in Tokyo until someone adds it, whereas a mesh gets that for free. Both failure modes are real; they differ in who notices.

---

## 11. Migration Mechanics: What Does Not Survive

A migration from Solace is not a broker swap. It is a translation of four artifacts - an address space, a set of delivery contracts, a tenancy model and a client estate - and the honest inventory below says which of them can be carried, which can be bridged, and which must be redesigned. The Solace-side facts are the sibling guide's, cited by section; they are not re-derived.

### The inventory

| Element | What it is in Solace (cross-reference) | Does it survive a move? | What replaces it |
|---|---|---|---|
| **The topic hierarchy** | `/`-separated levels, case-sensitive, 128 levels and 250 bytes maximum ([solace_platform_guide.md](solace_platform_guide.md) §4, claim 13) | **As a naming convention, yes.** As a routing object, only where the target has a separator and wildcards | NATS subjects (`.`); RabbitMQ topic-exchange routing keys (`.`); IBM MQ topic strings (`/`); Kafka topic names (flat, with a mapping); cloud pub/sub properties (flattened) |
| **Wildcards `*` and `>`** | `*` one level; `>` the rest, last level only; both literal in publish topics (§4, claim 13) | **Partially.** Semantics differ in three ways that break translations | NATS `*`/`>` (`foo.>` does not match `foo`); RabbitMQ `*`/`#` (`#` matches zero or more, so `a.b.#` matches `a.b`); MQ `+`/`#`; Kafka regex over flat names, no level awareness; SNS/Service Bus attribute filters |
| **Subscription exceptions `!`** | A queue subscription may exclude a subtree | **No.** No equivalent was found in any candidate in this pass | Re-express as an allow-list of subscriptions, or as a filter in the application. Enumerate the exceptions before the migration, because they are invisible in a topic-pattern count |
| **Queues and their order modes** | Exclusive (total order, one active consumer), partitioned (order per key, parallel consumers), non-exclusive (round-robin, order explicitly not preserved); DMQ eligibility, redelivery limits (§4, §11) | **The guarantee yes, the object no** | Kafka: a topic plus a share group (per-record ack since 4.2); order becomes key-to-partition design. RabbitMQ: quorum queue plus DLX. IBM MQ: a queue with a backout queue. Cloud: SQS or Service Bus with a DLQ |
| **Direct versus Guaranteed** | Direct is best-effort, unretained, unacknowledged; Guaranteed is acknowledged and stored (§4) | **As a distinction, yes; as a per-message property, not always** | Kafka has one delivery model (a record in a log). Cloud pub/sub has at-least-once with a retention window. A transport (Aeron/Chronicle) is best-effort or persisted at the application's choice |
| **The replay log** | Size-evicted oldest-first, VPN-scoped, not replicated to DR, Guaranteed messages only (§4, §11, claim 16) | **No - and it is not the thing to preserve** | Kafka's record store (offset reset) is a stricter and better replay; JetStream replays by sequence or time. The estate should say which replay it actually used, because Solace's is a delivery aid |
| **Message VPN tenancy** | Its own topic space, clients, authentication, ACLs, bridges, replication state and replay configuration; 5 on Enterprise software, 1 on Standard, 1 per Solace Cloud service; internal features draw from the same limits (§8, claims 33, 35) | **As a boundary, partially; as an object, no** | NATS accounts; RabbitMQ vhosts; Kafka ACLs and naming; EMQX tenants; cloud namespaces. None bundles a queue, a replay configuration and a replication state in one object |
| **The connector estate** | Micro-Integrations for IBM MQ, TIBCO EMS, JMS, Oracle AQ, Salesforce, SQS, SNS, Azure Service Bus, Google Pub/Sub, Snowflake, PostgreSQL, MySQL CDC, SQL Server CDC, SFTP, MQTT (§3) | **No.** Every connector is a configuration artifact of the old broker | The target's connectors (Kafka Connect; MQ 10.0 now includes the Kafka Connect framework), or rewritten adapters. This is the single largest hidden work item in most migrations |
| **Client libraries and their features** | SMF native, first-party clients for nine language families; AMQP clients cannot set Deliver to One, DMQ Eligible, Eliding Eligible, Response Message, Sender ID or Sequence Number, and cannot see Discard Indication or the Replication Group Message ID; AMQP is documented as persistent-only (§11, claim 21) | **Standard-protocol clients can be repointed; SMF clients cannot** | A client that uses only JMS or AMQP standard features is a configuration change. A client that uses Solace properties is a rewrite. The AMQP-is-persistent-only rule means an estate's "fast" path is probably SMF, and therefore in the rewrite set |
| **DMR configuration and the mesh** | Internal links, external links via gateway nodes, subscription propagation with summarisation, remote subscriptions not persisted (§6, claim 24) | **No** | Mirroring configuration (MM2, Cluster Linking), NATS gateways, Pulsar geo-replication, MQ CRR - all configured topologies (§10) |
| **Certificates, pre-shared keys, VPN port plans** | Per-link certificate and pre-shared key hygiene; MQTT needs a port per VPN (§5, §7) | **No** | A new trust model, new ports, new runbooks |

Three of those rows deserve a sentence each, because they are where migrations actually go wrong.

**Subscription exceptions are the invisible artifact.** A queue subscribed to `cymbal/trades/>` with `!` exceptions on three subtrees looks like one subscription in a count and behaves like four. The migration inventory must list exceptions explicitly; a pattern count will not reveal them, and the new broker's wildcard semantics will not reproduce them (see the NATS and RabbitMQ differences above).

**The connector estate is the cost that is not in the licence.** Every Micro-Integration is a place where an external system's protocol, schema and delivery guarantee meet the broker's. Rebuilding a connector is not a configuration copy - it is an integration project with a test plan, a reconciliation and a cutover. An estate with fifteen connectors has fifteen integration projects, and the licence saving has to survive all fifteen.

**Clients that use only standard APIs are the good news.** The sibling guide makes the point that Solace's lock-in is one layer lower than a licence: "a bank can leave the vendor without rewriting its code (AMQP is still AMQP) - but it cannot leave without losing behaviour" ([solace_platform_guide.md](solace_platform_guide.md) §14). The corollary for migration is precise: **the estate can be split into clients that will port in a configuration change and clients that will not, and the split is discoverable before the migration starts** by checking which Solace-specific properties each client sets. That check is the single highest-value week of the programme.

### What can be bridged, and the dual-run

Bridging, as a technique, exists and is documented on both sides:

- **Solace's own Kafka bridging** is in-broker (no Kafka Connect required), maps one fixed Kafka topic per queue binding, and works on software brokers only, not appliances ([solace_platform_guide.md](solace_platform_guide.md) §5, claim 22). That makes "Solace to Kafka" the shortest migration path on the table - and it is a reason the Kafka migration is the one most often attempted first.
- **IBM MQ 10.0 includes the Kafka Connect framework** and packages the MQ source and sink connectors with an XML converter (IBM announcement AD26-0278, 21 April 2026). The MQ side of a bridge is now a supported, first-party path.
- **NATS's MQ Gateway** - MQTT and AMQP clients pointed at a gateway, "every message becomes a NATS message" - is in public preview (Synadia newsletter, November 2026) and is a bridge, not a migration.
- **AMQP and JMS clients** can be connected to most candidate brokers with little or no change, if they stay inside the standard.

The dual-run period is where the money and the risk both live. A workable pattern, in the order that keeps rollback possible:

1. **Stand up the target alongside Solace** and bridge or dual-publish into it. Consumers that can read the new broker read it in shadow, and their output is compared to the Solace-fed output.
2. **Move producers last, and one topic family at a time.** Producers are where the delivery contract is asserted; moving them first removes the ability to compare.
3. **Keep the reverse path.** The rollback is the bridge in the other direction, plus the old subscriptions still in place - which means the Solace estate must not be decommissioned until the last consumer has cut over.
4. **Accept that the licence is still running.** Solace's licence metric is connections, and connections do not drop until consumers move ([solace_platform_guide.md](solace_platform_guide.md) §12). Dual-run is, by construction, a period of paying for both stacks and operating both - the migration cost line that business cases most often omit.

---

## 12. The Decision Framework

The framework has one design decision built into it: **some axes are gates that eliminate candidates, and some are preferences that rank the survivors.** Scoring a gate is how a business case ends up recommending a product that cannot transact with the core banking system.

### The gates

A candidate that fails any of these is out, whatever its score. Each gate is phrased as a question the estate can answer yes or no, with a citation for why it bites.

| # | Gate | Fails when | Why it is a gate, not a preference |
|---|---|---|---|
| **G1** | **Transactional enlistment** | A payment or instruction must be enqueued in the same transaction as the core banking update, and the candidate cannot enlist in that transaction (MQ on z/OS with XA/local transaction, or the database itself via TxEventQ/outbox) | This is a correctness requirement with a regulatory face. Kafka's transactions are Kafka-internal; the MQTT specification defines no transaction manager (§8). If the answer is "an outbox between them", the gate is passed by a design, not a product |
| **G2** | **Delivery guarantee and poison-message handling** | The candidate has no acknowledged, retained delivery and no dead-message destination with redelivery limits or an equivalent convention | The sibling's own point that a settlement instruction may not be lost ([message_queue_data_loss_guide.md](message_queue_data_loss_guide.md), referenced from [solace_platform_guide.md](solace_platform_guide.md) §17) |
| **G3** | **Mainframe affinity** | The consumer is CICS or IMS on z/OS and the candidate is not native there | The mainframe is the real test of a protocol bridge ([solace_platform_guide.md](solace_platform_guide.md) §5). MQ passes by being there; Kafka passes only with a connector and a z/OS-side endpoint; an MQTT broker fails |
| **G4** | **Latency envelope** | The requirement is deterministic sub-millisecond fan-out in one data centre | No broker in this guide has a verified comparable figure; the only verified figures are Solace appliance numbers (§1, claim 38). The gate eliminates brokers for Job A and points at transports (§3.5) |
| **G5** | **Residency and control-plane jurisdiction** | The estate cannot use a SaaS control plane or a foreign-region replication pair | Solace's own 2026 answer to this is Sovereign Home Cloud, "available first to self-managed customers", with Home Cloud "in development" ([solace_platform_guide.md](solace_platform_guide.md) §13) - i.e. the constraint is live for the incumbent too. Cloud pub/sub fails where the data cannot leave the region |
| **G6** | **Exit and price transparency** | The estate cannot obtain a written quote that itemises what it is buying, or a licence metric it can predict | Solace publishes no price ([solace_platform_guide.md](solace_platform_guide.md) §12); a candidate that also refuses a written itemised quote carries the same risk. IBM publishes part numbers, not prices, in the announcement (§6) - that is a gate question, not an automatic failure |

Gates G1 to G4 are hard in the sense that no amount of preference can compensate: a product that cannot transact, cannot guarantee, cannot reach the mainframe or cannot meet the latency has failed a requirement. G5 and G6 are hard in the manner of constraints: they remove options rather than disqualify products, and they frequently disqualify the alternative *and* the incumbent or neither.

### The preferences

Among survivors, eight axes, with what evidence actually informs each. No weights are supplied here on purpose - weights are a governance decision, and a guide that supplies them is declaring a winner.

| Axis | What to score | Evidence that informs it | Direction |
|---|---|---|---|
| **Latency** | Not a preference if it is a gate. If it is not a gate, score the *published* figure with its form factor | Appliance figures only for Solace (§1); no comparable verified figure for any candidate in this pass | Prefer the candidate whose figure is published for the form factor you will deploy |
| **Retention and replay** | Retention window, replay addressing (offset/sequence/time), replication of retained data | Kafka: retention is the product; Solace: replay log not replicated (§11); JetStream: streams with limits | Prefer the candidate where retention is structural if events are records |
| **Routing** | Hierarchy, wildcards, exceptions, and whether the routing table is learned or configured | NATS `*`/`>` subscriber-only; RabbitMQ `*`/`#`; MQ `+`/`#`; Kafka regex; SNS/Service Bus/Pub/Sub filters (§3, §5, §9) | Prefer the candidate whose wildcard semantics match the estate's actual patterns |
| **Protocol interop** | Number of native heads, and whether translation happens in the broker | Solace: SMF hub with AMQP/MQTT/JMS/REST heads; MQ: native heads and mainframe; Kafka: connectors; MQTT brokers: MQTT only | Prefer fewer new components per protocol |
| **Tenancy** | Whether the isolation unit contains queues, replay and replication state | Message VPN (§8) vs NATS accounts, RabbitMQ vhosts, EMQX tenants, cloud namespaces | This is a gate if a regulator requires per-entity isolation |
| **Ops burden** | Brokers per site, release cadence, upgrade model, on-call surface | Solace: 3 per HA site, bi-weekly rolling releases plus LTS (§9, claim 36); Kafka: ~3 releases/year (kafka downloads page); MQ: 5-year LTS plus CD; HiveMQ/Aeron: frequent maintenance releases (§3) | Prefer the cadence the team can actually absorb |
| **Licensing** | The metric (connections, processors, messages, units), the floor, and whether the price is published | Solace: connections (§12); IBM MQ: VPC or PVU part numbers (§6); cloud: per-operation | Prefer a metric you can forecast from your own inventory |
| **Skills** | Who can operate it at 03:00, in the building | Solace Academy is vendor training (§13 of the sibling); Kafka's hiring market is larger (§11); neither figure is published | Prefer the product whose failure modes the on-call rota has already met |

### How to run it

1. Write the gates as requirements with an owner and a date. Put them in the RFI.
2. Eliminate. Record why, in writing, because the eliminated candidate will be proposed again in two years.
3. Score the survivors on the eight preferences, with the evidence column populated from the estate's own inventory (Section 2) rather than from vendor material.
4. Send the shortlist to the vendor for an **itemised written quote** - the only way to price the decomposition (Section 13).
5. Put the resulting cost, risk and migration plan into one document with the record-versus-message question answered first, because it decides whether retention or routing is the first-class property and therefore whether the whole exercise is about a broker or a log ([solace_platform_guide.md](solace_platform_guide.md) §11).

---

## 13. Cost: The Licence, the Three-Product Arithmetic and the Hidden Lines

No prices are printed in this section. That is not an omission; it is the finding. Solace publishes no price ([solace_platform_guide.md](solace_platform_guide.md) §12), no price was found in this pass for Solace, TIBCO EMS or IBM MQ, and any figure printed here would be invented. What follows is therefore a **cost model** - the lines an estate must populate from its own quotes and invoices - not a cost estimate.

### The licence question

The sibling guide's conclusion stands verbatim: Solace publishes licensing models ("Fixed Subscriptions" and "Consumption Pricing"), purchasing routes (direct, AWS/Google Cloud/Azure marketplaces, resellers), a 30-day trial, and a **PCU** billing formula that is a formula and not a price ("95 × 500 / 8760 = 5.422 PCUs" is the documentation's illustration). It also records a cached, undated "$36,000" Event Portal figure that it flags and refuses to quote as current, and a discrepancy on trial length (30 days on solace.com, 15 days on the AWS Marketplace listing) ([solace_platform_guide.md](solace_platform_guide.md) §12, claims 40-42).

Three consequences for a business case:

- **"We have no price, so we assume a 20% saving" is not a business case.** The estate's own invoice is the only licensed evidence of what it pays.
- **The free edition is not an escape route.** Solace Event Broker Standard Edition is free at 10,000 msg/sec ingress, 1,000 client connections, 800 GB spool, 240 million queue messages, one user-configured Message VPN, HA and replay included, **no disaster recovery replication**, no Solace support, and the current documentation states it is "not to be used in production environments" with the docs table reading "Production Deployable: No" (§12, claims 30-32, including the contradiction with an older cached page that called it "Free production software"). An estate of any size cannot downshift to free.
- **A licence metric that is connections makes fan-out the bill.** The sibling guide's worked example from RBC Capital Markets' vendor case study - ~30,000 connections, 400+ application teams - is a fan-out-shaped estate paying a fan-out-shaped licence (§12, claim 45, vendor-published). If Cymbal Bank's connection count is dominated by one job, that job's replacement is where the money is.

### The three-products-instead-of-one arithmetic

The line items, laid out so the committee sees both columns. The right-hand column is **not** a claim that three products cost more - it is the list of things that must be counted.

| Cost line | One platform (Solace) | Three products (transport + broker + mesh) | Where the number comes from |
|---|---|---|---|
| Product licences | One contract; metric = connections, service class, PCUs, tiers (§12) | Three contracts (or two, if one is open source); metrics may be connections, cores, nodes, messages | Written quotes |
| Licence floor | Rises with fan-out | One floor per product that has one; Kafka has no licence floor but has an ops floor (§11 of the sibling) | Quotes; internal count |
| Broker/node count | 3 per HA site, 4-6 per DR pair, plus gateways (§6, §9) | Add the transport cluster nodes, the queue managers, the Kafka brokers and controllers | Design, not quote - and it is a design choice |
| Upgrade cadence | Bi-weekly rolling releases since 10.25.0, plus an LTS line (10.25.0 June 2025, 10.26.0 June 2026) (§9, claim 36) | Aeron 1.54.3 (25 Nov 2026) and 1.54.4 (9 Dec 2026); Kafka ~3 releases/year; MQ 5-year LTS plus CD; each needs its own calendar | Vendor release pages (§3) |
| On-call surfaces | One product's failure modes, one runbook family, one "is the mesh up" question | Three products' failure modes, three runbooks, and a new question: which of the three is the cause | Operations model |
| Certificates and links | Per link, one trust model | Per product, plus the inter-product links | Design |
| Skills and training | Vendor training; smaller market (§11, §13) | Larger market for Kafka; new training for the transport; the MQ skill exists in the bank | HR and training plan |
| Migration | - | Re-design, connector rebuild, client rewrites, dual-run (§11) | Programme cost |
| Dual-run | - | Both stacks operated and paid for until the last consumer moves | Invoice |

The arithmetic that decides it is usually this: **how many of the three products does the estate already own?** If IBM MQ is already on z/OS for the payments estate, and Kafka is already in the data platform, then "three products" is one new product plus two already-paid-for ones - and the case for leaving is strong. If none of the three is owned, the estate is not replacing one product with three; it is replacing one contract with three contracts, three on-call surfaces and a new integration project between them. That is the corollary from Section 1 made arithmetic, and it is the single most useful question in this section.

### Migration cost

The drivers, each of which can be counted before the migration starts:

- **The number of distinct topic patterns and subscription exceptions** (Section 11) - drives the re-design effort.
- **The number of clients by protocol**, split into standard-API clients and Solace-specific clients - the first is a configuration change, the second a rewrite. The split is discoverable by inspecting which properties each client sets (§11).
- **The number of connectors** - each is an integration project.
- **The number of queues with guarantees**, and which order mode each uses - the partitioned queues are the ones that become a key-design exercise in Kafka (§5).
- **The number of Message VPNs** and what each isolates - five on Enterprise software is five tenancy migrations, not one (§8).
- **The number of cross-site links** - the mesh job's replacement is a topology per link (§10).

### Dual-run cost

Dual-run is a payment, not a phase. Solace's licence is connections-based and connections do not fall until consumers leave ([solace_platform_guide.md](solace_platform_guide.md) §12); the target stack's operational cost starts on day one; and the bridge itself is a new component with its own failure modes and its own 03:00. A business case that puts the saving in year one has assumed a dual-run period of zero. The honest plan puts the licence saving in the year after the last consumer moves, and puts the dual-run cost in the year before it.

### Skills cost

Two skills costs, in opposite directions. Leaving Solace costs the estate the eight years of Solace-specific knowledge in the team (Solace Academy exists because the skill is vendor-trained - §13 of the sibling) and replaces it with a skill that is more widely available but not free: Kafka operators exist in the market, but the estate's *particular* Kafka topology is a new thing to learn. Staying costs the estate the price of a thinner external population and a vendor training relationship. Neither is quantified here because neither vendor publishes a number; both should be a line in the plan, sized in person-days from the team.

### What the section can and cannot say

It can say: the licence is one of nine cost lines; the licence metric is connections; the free edition is not a production route; the three-product arithmetic turns on what the estate already owns; and the migration and dual-run lines are larger than any business case that omits them assumes. It cannot say which way the numbers fall, because no price exists in public for the incumbent and none was found in this pass for its conservative alternatives. **Anyone budgeting from this guide should assume zero price knowledge and demand itemised written quotes from every candidate, including the incumbent.**

---

## 14. The Case Against the Thesis

A guide that only argues its own thesis is a brochure. This section states the case against leaving - and against the three-jobs thesis itself - as strongly as the evidence allows, and does not resolve it.

### "There is one replacement after all: a modern Kafka stack plus connectors"

This is the strongest objection, and 2026 made it stronger. Assemble it honestly:

- **Queues**: KIP-932 share groups with per-record acknowledgement and delivery-attempt counting are preview in Kafka 4.1 (2 September 2025) and "production-ready in Apache Kafka 4.2" (released 17 February 2026). The queue gap on the wire is closed.
- **Retention and replay**: Kafka's log is the retention story, with tiered storage to object storage since 3.6 ([kafka_alternatives_guide.md](kafka_alternatives_guide.md) §1, §2). Nothing in Solace is its equal at this.
- **Protocol bridging**: Kafka Connect with source and sink connectors, and for the mainframe case specifically, IBM MQ 10.0 now **includes** the Kafka Connect framework and packages the MQ source and sink connectors with an XML converter (IBM announcement AD26-0278, 21 April 2026). The bridge is a first-party product, not a community project.
- **Cross-site**: MirrorMaker 2, or Confluent Cluster Linking (available in Confluent Platform from 7.0.x and Confluent Cloud; sources include Kafka 3.0.x or later; Confluent Platform 8.0 on 11 June 2025), configured per link (§5, §10).
- **Routing**: regex subscription over topic names, resolved server-side since KIP-848 ([solace_platform_guide.md](solace_platform_guide.md) §11, claim 29), plus routing in the application - Kafka Streams topologies are easier to test than a broker routing table, and most teams put routing there anyway.

Now the honest part of this objection: **if the estate's latency requirement is "low milliseconds" rather than "microseconds", and its consumers are all Kafka clients or can be reached by a connector, then a Kafka stack is one platform that covers two of the three jobs outright and the third by configuration.** The three-jobs thesis then reduces to a claim about *defaults*: a log makes retention first-class and everything else second-class. The rebuttal is real - defaults decide failure modes, and "second-class" is where features go to be argued about during an incident - but the counter-rebuttal is that defaults are a configuration and a pattern decision, and configuration is cheaper than migration. The sibling guide puts the convergence the other way round too: the routing vendor bought a Kafka-API-compatible object-storage engine (Nisshi, announced 27 October 2026) and calls Kafka "part of your event mesh", while the log vendors added queues, tiered storage and server-side pattern resolution ([solace_platform_guide.md](solace_platform_guide.md) §14). **When both categories end up with both properties, "record versus message" is a difference of degree and default, not of kind** - and this guide's three-jobs framing is the same kind of claim, one layer up.

### "Leaving a working broker is always a net loss"

The argument runs: the licence is a visible, annually negotiated number; the migration is invisible until it is over budget. A working broker has known failure modes, a trained team, working runbooks and satisfied auditors. A replacement has a re-design (Section 11), a dual-run (Section 13), a retraining period and a new set of failure modes. The licence saving is capped and recurring; the migration risk is a distribution with a long tail.

This is not a strawman and the evidence does not refute it. Two things can be said for the other side, and both are dated facts rather than preferences. First, the incumbent's cost is not static: Solace's metric is connections, so fan-out growth increases the bill every renewal (§12), and a single owner's continuity vehicle (US$790m, May 2026) and a product roadmap moving toward agents and cloud ([solace_platform_guide.md](solace_platform_guide.md) §2, §3) are facts a bank should price into "what happens in 2029" rather than assume away. Second, some migrations are *not* a net loss even at the level of the individual job: the worked example in Section 15 shows one job where the replacement strengthens a transaction boundary rather than weakening it. But the general form of the objection stands: **absent a migration programme that the bank has costed, leaving a working broker is a bet, and the safer bet is often to renegotiate.**

### "The real alternative is to use less messaging"

The cheapest messaging platform is the one you do not run. The evidence is in the incumbent's own metric: **the licence counts connections** ([solace_platform_guide.md](solace_platform_guide.md) §12). Every consumer deleted, every endpoint collapsed, every topic that turns out to have no subscriber is a direct reduction in the renewal quote - with no migration, no dual-run and no new product. And the sibling's own "when not to choose it" section names the case: a table in the database with an outbox and a polling worker is a correct answer for a large class of banking integration problems, and costs nothing beyond the database already there ([solace_platform_guide.md](solace_platform_guide.md) §13).

If half the estate's connections are dashboards polling topics, the answer to "what replaces Solace" may be "nothing - delete the subscriptions". This objection is stronger than it looks, because the alternatives question is always asked at the wrong altitude: the estate asks which product replaces Solace, and the cheaper answer is which requirements replace their own subscriptions.

### "An integrated platform is worth a premium precisely because the sum is cheaper than three parts"

This is the case *for* paying, and it is the case the thesis most needs to survive. A single platform gives one topic tree, one routing table, one tenancy object, one console, one upgrade cadence, one on-call surface, one contract and one place where a subscription either propagated or did not. Three products give three of each, plus the interfaces between them: as Section 13's line items show, the operational count triples, the certificate models triples, and something new enters the failure domain - *which of the three is the cause*.

The strongest form of the argument is not that Solace is cheaper; it is that **the price of a broker is the integration it replaces.** The sibling guide's conclusion is the same sentence in different words: "for one event that must reach three differently-guaranteed consumers across a mainframe, two clouds and a trading floor, the alternative to a router is three integrations, and three integrations is the thing a bank actually cannot afford to build and keep" ([solace_platform_guide.md](solace_platform_guide.md) §14). Add IBM MQ's 2026 position to that: the conservative broker now offers a cross-region replication add-on and an included Kafka Connect framework, so it is converging toward "one platform" from the other direction, at a processor-based price. The convergence premium is therefore not obviously Solace's to charge; it may be MQ's.

### What survives all four objections

Nothing in this section is resolved, but one thing is clarified. Each objection attacks a different part of the thesis:

| Objection | What it would have to be true to win | Where the evidence currently sits |
|---|---|---|
| One replacement exists | That routing-by-hierarchy and multi-protocol heads are defaults, not requirements - i.e. that no consumer needs the broker to decide delivery by topic tree, and connectors suffice | Partly true for Kafka+Connect+share groups; the connector estate is still a component (Section 11) |
| Leaving is a net loss | That the estate cannot cost the migration, or that the incumbent's post-2029 cost is not visibly higher | The 2026 facts (convergence, ownership churn, licence metric) push against this; the migration risk is real |
| Use less messaging | That the connection count is materially reducible without functional loss | Supported by the licence metric; the inventory in Section 2 is the test |
| Integrated platform is worth a premium | That the sum of the three parts, operated, exceeds the integrated price | Not testable without prices, which do not exist in public (§13) |

The last row is the killer. **The premium case cannot be settled, because the incumbent publishes no price and the alternatives' prices are commercial.** What an architect can do is make the decomposition explicit, demand itemised quotes, and put the migration cost next to the licence - which is what this guide has tried to make possible.

---

## 15. The Cymbal Bank Worked Example

**Cymbal Bank** is a Singapore-based bank with a trading floor in Singapore, a Tokyo hub, a z/OS core banking estate with an IBM MQ queue manager on the mainframe, and a Solace Enterprise licence that has been renewed twice. The estate is different from the single-site example in [solace_platform_guide.md](solace_platform_guide.md) §15: here the licence is large enough to be worth decomposing. Numbers of consumers and nodes below are illustrative; the products, mechanisms, dates and failure modes are not.

### The decomposition: what the licence actually does

| Job | The estate's topics and endpoints | The mechanism today | What it pays for |
|---|---|---|---|
| **J1 - pre-trade risk fan-out** | `cymbal/risk/pretrade/equity/sg/order/<client>` - one publish per order, **fourteen** in-memory consumers: the risk engine, the limit checker, surveillance, four algo gateways, three strategy bridges | **Direct** messaging on the appliance; 12 direct subscribers plus one Guaranteed queue for the limit-check audit trail | Job A: latency and fan-out. The appliance is on the floor for this and nothing else |
| **J2 - payment instruction to the mainframe** | `cymbal/payments/instruction/hvps/outbound` - **Guaranteed**, one exclusive queue per currency (three currencies), order per account, DMQ with a redelivery limit of 5, consumed by a Solace Micro-Integration that puts the instruction onto an IBM MQ queue on z/OS | Job B: a transactional queue, a protocol bridge, and a mainframe at the end of it | Job B. This is the job a regulator would ask about |
| **J3 - cross-site distribution** | Singapore and Tokyo are a two-site mesh (three brokers per site, plus a DR replica): Tokyo's risk hub subscribes to `cymbal/risk/pretrade/equity/sg/>`; Tokyo audit subscribes to `cymbal/payments/instruction/hvps/audit/`; Singapore subscribes to `cymbal/marketdata/jp/>` published in Tokyo | **DMR** with subscription propagation across gateway nodes; a subscription in Tokyo changes routing in Singapore without a configuration change | Job C: one publish, multi-site, interest-driven |

Note what the decomposition already shows: **the same three brokers carry all three jobs, and the licence counts connections, not jobs.** Fourteen risk consumers plus Tokyo subscribers plus the audit queues are all connections; the appliance, which is the only part of the platform that earns its price in Job A, is not separately visible on the invoice.

### The replacement: three products, one per job

**J1 goes to a transport: Aeron.** Risk fan-out moves from the appliance's Direct messaging to Aeron Transport with UDP multicast in the Singapore data centre, with Aeron Cluster for the risk engine's replicated state. The 12 direct consumers become Aeron subscribers on a channel; the limit-check audit trail, which is a Guaranteed delivery, moves onto the **IBM MQ estate the bank already owns** rather than onto a new broker. What is bought: Aeron expertise and, if the bank chooses, commercial support. What is lost: the broker-side subscription model (an Aeron subscriber is a configured channel endpoint, not a subscription that takes effect for the publisher).

**J2 goes to IBM MQ 10.0, on the mainframe that already consumes it.** The Solace queue and its Micro-Integration are retired; the payment engine publishes to an IBM MQ queue, and the z/OS queue manager feeds the CICS bridge. Two facts from this pass make this the conservative and defensible choice. IBM MQ 10.0 is generally available on z/OS from 19 June 2026, is a follow-on LTS release supported for a minimum of five years, and - relevant to this bank's cross-site requirement - offers **Native HA and a Cross-Region Replication Add-On** in the same release (IBM announcement AD26-0278, 21 April 2026). And the transaction boundary improves: the instruction can now be enqueued within the mainframe side's transaction rather than arriving through a connector that sat outside both systems' transactions. **This is the one job where the migration is a strict improvement, and saying so is part of the honesty of this example.**

**J3 goes to a log with a mirror.** Kafka 4.4 (released 22 October 2026) in both sites, with MirrorMaker 2 - or Confluent Cluster Linking if the bank prefers a commercial product with links between clusters (Confluent Platform 8.0, 11 June 2025) - mirroring `cymbal/risk/pretrade/equity/sg/...` to Tokyo and `cymbal/marketdata/jp/...` to Singapore. Topics replace subscriptions; a topic list replaces a routing table. The Tokyo risk hub becomes a Kafka consumer with a consumer group.

### What the estate looks like afterwards

| Function | Before | After | Products |
|---|---|---|---|
| Pre-trade risk fan-out | Solace appliance, Direct, 14 consumers | Aeron multicast transport; audit trail on the existing MQ estate | Aeron (+ MQ) |
| Payment instructions | Solace Guaranteed queues, 3 currencies, DMQ, Micro-Integration to MQ | IBM MQ 10.0 queues on z/OS, CICS bridge; no connector | IBM MQ |
| Cross-site | Solace DMR mesh, subscription propagation, 3 brokers per site | Kafka in each site, MirrorMaker 2 / Cluster Linking, a topic list per direction | Kafka (+ MM2) |
| Connectors | 1 Solace Micro-Integration (MQ) | 0 | - |
| Hosting and DR | Solace HA groups plus DR replicas; appliance pair in Singapore | Aeron cluster nodes per site; MQ Native HA (3 instances, log replication) plus CRR add-on; Kafka brokers + KRaft controllers per site plus mirror | 3 platforms |

### The operational count

| Surface | Before | After |
|---|---|---|
| Products with an on-call runbook | **1** | **3** (Aeron, IBM MQ, Kafka) |
| Broker-like nodes per site | 3 Solace software brokers (HA group) + appliance pair | Illustratively, 3 Aeron cluster nodes, 3 MQ Native HA instances, 3 Kafka brokers + 3 controllers - and the DR side for each |
| Release cadences to track | 1 (Solace bi-weekly rolling releases plus an LTS line - [solace_platform_guide.md](solace_platform_guide.md) §9, claim 36) | 3: Aeron 1.54.3 (25 Nov 2026) and 1.54.4 (9 Dec 2026); Kafka's goal of three releases a year (kafka.apache.org); MQ's LTS plus continuous delivery (MQ 10.0.1 CD on 13 October 2026) |
| Trust models | 1 (certificates and pre-shared keys per Solace link) | 3, plus the inter-product hops |
| Upgrade windows per year | "when the Solace rolling release lands" | Three foreign calendars, each with its own breaking-change notes |
| Failure modes that page | the mesh | the transport, the queue manager, the log, and the joint question |

### The new failure modes, named

1. **The routing table becomes a configuration file.** Adding a fifteenth risk consumer is now a change to a multicast channel or a subscriber registry, not a subscription that takes effect for the publisher. The estate traded a learned table for a configured one - which is more visible and more work.
2. **The mesh becomes a list of topics.** A new Tokyo consumer of a Singapore topic needs a mirror entry and a topic in the destination cluster. Nothing propagates. The estate traded "silence" for "a ticket".
3. **The payment path is shorter and better bounded, and that is a win.** The queue, the order guarantee and the mainframe are now in one product. The cost is that the cross-site audit of the payment queue now depends on an MQ replication mechanism (CRR add-on, 16 June 2026) rather than on Solace's own replication - and the add-on is priced.
4. **Three 03:00 candidates for one symptom.** "The risk feed stopped" now has four possible owners: Aeron, the risk application, the network, or the MQ queue that carries the audit trail. The triage tree is deeper than one vendor's escalation path.
5. **Two of the three products are now load-bearing for regulatory evidence.** The audit trail sits on MQ; the payment order sits on MQ; the pre-trade evidence sits partly on Aeron's archive (the Aeron repository describes an Archive module that records message streams to persistent storage "for later, or real-time, replay" - github.com/aeron-io/aeron, read 2026-12-25). An auditor's question now spans three systems.

### What Cymbal Bank's architect records

Three findings, and one unresolved item.

**The saving came from two jobs, not three.** J1 (the appliance) and J3 (the mesh) paid for their own replacements: the appliance's licence line disappears, and the mesh's broker count drops because a mirror is fewer moving parts than a mesh for two sites. J2's replacement was already owned - the bank had IBM MQ on z/OS for the core - so it was a *retirement*, not a purchase, and it improved the transaction boundary. That is the Section 13 arithmetic in one estate: the case turns on what you already own.

**The convergence was real and it was priced.** Before: one contract, one console, one routing table, one on-call surface, one upgrade calendar. After: three of each, two new interfaces, and a mapping exercise (Section 11) that consumed more effort than the licence negotiation. The estate was not paying for a broker. **It was paying for the convergence, and it now knows what the convergence was worth: the difference between one on-call surface and three, measured in the migration.**

**The unresolved item is Job A's latency, and it cannot be resolved on paper.** The appliance's published figures (~20 µs Direct, ~75 µs Guaranteed at 140K msg/s) are the only verified figures in this guide, and they belong to a form factor the estate is removing. Aeron's 1.54.4 release is dated and maintained, but **no latency figure for it was verified in this pass**, so the replacement for Job A must be justified by a benchmark on Cymbal Bank's own order flow - not by a datasheet, and not by this guide. The honest entry in the decision record is: *Job A is migrated on the argument of architecture (a transport for a transport), pending a measured benchmark; if the benchmark fails the envelope, the appliance returns and the case loses its largest saving.*

**The ledger.** Whether the era of paying Solace was worth it now has an answer that depends on one number the estate controls: how many of the fourteen risk consumers actually needed microseconds. If twelve of them needed "fast enough", the convergence was over-bought and the migration wins. If the risk engine needed the appliance, the bank has replaced a licensed, integrated system with published figures with a bespoke one built from a library - and that is a decision to make deliberately, not to discover in a post-implementation review.

---

## 16. The Claims Audit

Every substantive claim in this guide, marked ✅ verified at source during this pass (2026-12-25) unless noted, ⚠ flagged as secondary, ambiguous or vendor-asserted, or ❌ rejected. Claims marked "sibling" are verified in [solace_platform_guide.md](solace_platform_guide.md) and reused rather than re-verified, as that guide's §2 and §16 carry the primary sources.

### The gap, the boundary and the Solace facts reused

| # | Claim | Verdict | Source and date |
|---|---|---|---|
| 1 | [kafka_alternatives_guide.md](kafka_alternatives_guide.md) mentions Solace zero times in 903 lines | ✅ | `grep -ci solace technology/kafka_alternatives_guide.md` = 0, run 2026-12-25 |
| 2 | [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) mentions Solace twice, "Solace-class" once, as the event-mesh category row at line 431 | ✅ | `grep -c 'Solace'` = 2; line 431 printed, run 2026-12-25 |
| 3 | Solace's corporate dates: founded 2001 Ottawa; Bridge Growth majority 6 April 2016; Event Mesh 29 November 2018; PubSub+ retired May 2025 (day flagged); Nisshi.io announced 27 October 2026; Agent Mesh Enterprise GA 2 December 2025; continuation vehicle US$790m 5 May 2026 | ✅ (sibling) | [solace_platform_guide.md](solace_platform_guide.md) §2, claims 1-12; not re-verified in this pass |
| 4 | Solace publishes no price; PCU formula is not a price; only licensed metric is connections; free Standard Edition limited to 10,000 msg/s, 1,000 connections, 800 GB, 1 VPN, no DR replication, "not to be used in production"; cached "$36,000" Event Portal figure; 30-day vs 15-day trial discrepancy | ✅ (sibling) | [solace_platform_guide.md](solace_platform_guide.md) §12, claims 30-42; the pricing page was not re-fetched in this pass |
| 5 | Solace appliance figures: ~20 µs Direct, ~75 µs Guaranteed at 140K msg/s; no software latency figure published | ✅ as vendor statement (sibling) | [solace_platform_guide.md](solace_platform_guide.md) §11, claims 38-39 |
| 6 | Solace topic limits: 128 levels, 250 bytes; `*` one level; `>` rest, last level only; `!` exception; wildcards literal in publish topics | ✅ (sibling) | [solace_platform_guide.md](solace_platform_guide.md) §4, claim 13 |
| 7 | Solace replay log evicts oldest-first, is VPN-scoped, and is not supported with replication | ✅ (sibling) | [solace_platform_guide.md](solace_platform_guide.md) §4, claim 16 |
| 8 | Solace AMQP clients cannot set Deliver to One, DMQ Eligible, Eliding Eligible, Response Message, Sender ID or Sequence Number; AMQP persistent-only | ✅ (sibling) | [solace_platform_guide.md](solace_platform_guide.md) §5, claim 21 |
| 9 | Solace Message VPN contains topic space, clients, auth, ACLs, bridges, replication state and replay configuration; 5 per Enterprise software edition, 1 per Standard, 1 per Solace Cloud service | ✅ (sibling) | [solace_platform_guide.md](solace_platform_guide.md) §8, claims 33-35 |
| 10 | Solace Micro-Integrations exist for IBM MQ, TIBCO EMS, JMS, Oracle AQ, Salesforce, SQS, SNS, Azure Service Bus, Google Pub/Sub, Snowflake, PostgreSQL, MySQL CDC, SQL Server CDC, SFTP, MQTT | ✅ (sibling) | [solace_platform_guide.md](solace_platform_guide.md) §3 |
| 11 | Solace Kafka bridging is in-broker, one fixed Kafka topic per queue binding, software brokers only, not appliances | ✅ (sibling) | [solace_platform_guide.md](solace_platform_guide.md) §5, claim 22 |
| 12 | Solace Cloud limits a mesh to 15 event broker services; DMR disabled by default for new cloud services; DMR export filters shipped October 2026 | ✅ (sibling) | [solace_platform_guide.md](solace_platform_guide.md) §6, claims 25-27 |

### Kafka, the log family and the queue gap

| # | Claim | Verdict | Source and date |
|---|---|---|---|
| 13 | Kafka releases: 4.4.0 on 22 October 2026; 4.3.0 on 22 May 2026; 4.2.0 on 17 February 2026; 4.1.0 on 2 September 2025; 4.0.0 on 18 March 2025 | ✅ | kafka.apache.org/community/downloads and release announcements, read 2026-12-25 |
| 14 | KIP-932 Queues for Kafka: preview in Kafka 4.1; "production-ready in Apache Kafka 4.2"; share groups with per-record acknowledgement and delivery-attempt counting | ✅ | kafka.apache.org/42/getting-started/upgrade; KIP-932 preview release notes, read 2026-12-25 |
| 15 | "Kafka 4.1 made queues production-ready" | ❌ **Rejected** | 4.1 shipped KIP-932 as **preview** and its release notes say it is "not yet recommended for use on production clusters"; production-ready is 4.2 |
| 16 | Kafka's project goal is three releases a year, a release every four months | ✅ | kafka.apache.org/community/downloads, read 2026-12-25 |
| 17 | Kafka topics are flat; consumer groups subscribe by name or regex, resolution moved server-side with KIP-848 | ✅ (sibling) | [solace_platform_guide.md](solace_platform_guide.md) §11, claim 29 |
| 18 | Apache Pulsar: 5.0 LTS on 5 October 2026; 4.1 on 9 September 2025; 4.0 LTS on 21 October 2024 | ✅ | pulsar.apache.org/download and 4.1 announcement, read 2026-12-25 |
| 19 | Pulsar geo-replication is enabled per tenant, managed at namespace level, with partitions local to each cluster | ✅ | pulsar.apache.org/docs geo-replication, read 2026-12-25 |
| 20 | Redpanda Streaming 26.3 current; 26.3.2 on 9 December 2026 | ✅ | docs.redpanda.com release notes, read 2026-12-25 |

### IBM MQ, TIBCO EMS and ownership

| # | Claim | Verdict | Source and date |
|---|---|---|---|
| 21 | IBM MQ 10.0 announced 21 April 2026; Multiplatforms available 16 June 2026; z/OS 19 June 2026; LTS supported for a minimum of five years | ✅ | IBM announcement AD26-0278; IBM community blog (Ian Harwood), 11 June 2026 |
| 22 | IBM MQ 10.0 includes Native HA and a Cross-Region Replication Add-On; CRR replicates a queue manager asynchronously across regions, with unplanned failover and planned switchover "providing a recovery point objective of zero" | ✅ | IBM announcement AD26-0278, read 2026-12-25 |
| 23 | The CRR capability is a separately listed add-on (with a non-production variant) | ✅ | Same announcement, availability table |
| 24 | IBM MQ 10.0 includes the Kafka Connect framework, MQ source and sink connectors, and a Kafka XML converter | ✅ | Same announcement, "first available in 9.4.x CD releases" list |
| 25 | IBM MQ 10.0 licensing is listed by Virtual Processor Core and Per Processor Value Unit; no price in the announcement | ✅ | Same announcement, Passport Advantage ordering information |
| 26 | Native HA replicates the queue manager log to three instances, one active; since 9.4.4 available on Linux and preferred over RDQM in most circumstances | ✅ | IBM Docs, IBM MQ 10.0.x "Configuring high availability and disaster recovery", read 2026-12-25 |
| 27 | MQ 9.4 LTS available 18 June 2024, supported to at least June 2029; MQ 9.4.5 CD on 5 February 2026 | ✅ | IBM "Introducing IBM MQ version 9.4" (announced 14 May 2024); IBM fix lists, read 2026-12-25 |
| 28 | TIBCO EMS: 10.5.1 September 2026; 10.5.0 February 2026; 10.4.0 February 2025; 8.7.0 out of support 30 September 2025; 8.7.0 supported Jakarta Messaging 3.0 | ✅ | docs.tibco.com EMS 10.5.1 and 8.7.0 release notes; support.tibco.com support policy, read 2026-12-25 |
| 29 | EMS 10.5.1 names TIBCO FTL 7.1.2 or later and TIBCO Rendezvous 8.8.1 or later as compatible | ✅ | docs.tibco.com, EMS 10.5.1 release notes (September 2026) |
| 30 | Vista Equity Partners acquired TIBCO for $4.2 billion in December 2014 | ⚠ | Wikipedia "TIBCO Software"; the figure is repeated in CSG coverage. Secondary sources only in this pass |
| 31 | Citrix take-private ($16.5bn) closed September 2022 and was combined with TIBCO to form Cloud Software Group; TIBCO operates as a business unit of CSG | ✅ | Wikipedia "Cloud Software Group"; TIBCO blog "Introducing Cloud Software Group", 20 October 2022; cloud.com/news |
| 32 | In 2026 Cloud Software Group split Citrix and TIBCO into separate legal entities and is exploring running them as independent units | ⚠ | 9fin, June 2026; Bloomberg Law, 3 September 2026. **No primary Cloud Software Group statement located** in this pass |
| 33 | "TIBCO is owned by Citrix" | ❌ **Rejected** | TIBCO has been a business unit of Cloud Software Group since September 2022, alongside Citrix; the 2026 reports describe the two as separate legal entities under the same parent |
| 34 | CSG markets $2bn of senior secured notes to refinance debt due 2029 (November 2026) | ⚠ | Bloomberg, 2 November 2026 (paywalled; headline and summary only) |

### Brokers, lightweight, MQTT and transports

| # | Claim | Verdict | Source and date |
|---|---|---|---|
| 35 | RabbitMQ: 4.4 October 2026 (commercial support to 31 October 2028), 4.3 April 2026, 4.2 October 2025; commercial edition is VMware Tanzu RabbitMQ | ✅ | rabbitmq.com/commercial-features, read 2026-12-25 |
| 36 | Broadcom completed its acquisition of VMware on 22 November 2023 | ✅ | investors.broadcom.com press release, 22 November 2023 |
| 37 | RabbitMQ 4.2.0 (27 October 2025) defaults the AMQP 1.0 `durable` field to false and adds SQL filter expressions for streams | ✅ | github.com/rabbitmq/rabbitmq-server release v4.2.0, read 2026-12-25 |
| 38 | Broadcom requires a minimum order of 72 cores for Tanzu products from 10 April 2025, including Tanzu RabbitMQ | ⚠ | acemq.com blog (third-party consultancy). Broadcom's own order terms were not read |
| 39 | RabbitMQ topic exchanges: `.` separators, `*` exactly one segment, `#` zero or more; `audit.events.#` matches `audit.events` | ✅ | rabbitmq.com/docs/4.3/exchanges, read 2026-12-25 |
| 40 | Apache Artemis 2.57.0 on 9 September 2026; renamed from ActiveMQ Artemis at 2.50.0 on 23 January 2026; ActiveMQ Classic 6.4.0 on 27 October 2026 | ✅ | activemq.org project guides (page checked 6 December 2026), read 2026-12-25 |
| 41 | NATS 2.12.14 released 30 July 2026; 2.12.0 added atomic batch publish, counter streams, delayed scheduling | ✅ | github.com/nats-io/nats-server releases; docs.nats.io upgrade-to-2.12 |
| 42 | NATS graduated from the CNCF, announced 10 November 2026; the CNCF project page records the Graduated date as 2 November 2026 | ✅ | cncf.io announcement and project page, read 2026-12-25 |
| 43 | In 2025 Synadia announced intent to withdraw NATS from the CNCF and move to BSL; an agreement on 1 May 2025 transferred the NATS trademark registrations to the Linux Foundation without forking | ✅ | InfoQ, 26 May 2025; CNCF blog, 1 May 2025 |
| 44 | NATS subjects: `*` matches one token; `>` matches one or more tokens and must be last; wildcards are subscriber-only; `foo.>` does not match `foo` | ✅ | docs.nats.io "Subjects & wildcards", read 2026-12-25 |
| 45 | NATS gateways forward a message to another cluster only when that cluster has a subscriber, prefer a local worker, and keep queue-group traffic local; leaf nodes dial outbound and bridge subject interest | ✅ | docs.nats.io super-clusters, leaf-nodes, topologies, read 2026-12-25 |
| 46 | Synadia MQ Gateway (MQTT and AMQP clients, messages become NATS messages) is in public preview | ✅ | Synadia "NATS Monthly - November 2026", read 2026-12-25 |
| 47 | EMQX Enterprise 6.0 launched 30 September 2025 (changelog dated 29 September 2025); 6.0.5 on 4 December 2026; adds message queuing and Last Value Queues | ✅ | emqx.com changelogs, EMQ press release 30 September 2025, read 2026-12-25 |
| 48 | EMQX is under BSL 1.1 from version 5.9 (announced 7 May 2025); versions up to 5.8 remain Apache 2.0; single-node production allowed free, clustered production needs a commercial licence | ✅ | emqx.com news 7 May 2025; emqx.com licence FAQ, read 2026-12-25 |
| 49 | EMQX 6.0 offers "complete multi-tenancy" isolating tenants within a cluster | ⚠ | EMQ press release only; EMQX 6.0 product documentation not read in this pass |
| 50 | HiveMQ 4.58 on 8 December 2026; 4.55 LTS on 1 September 2026; Community Edition 2026.6 on 17 December 2026 | ✅ | hivemq.com/changelog, read 2026-12-25 |
| 51 | HiveMQ is privately held, venture-backed, with €9.3m seed (2021) and €40m Series A (2022), €49.3m total; no acquisition found | ⚠ | Third-party company profiles (joltek.com, 20 November 2026; PitchBook); HiveMQ's own funding page not read |
| 52 | HiveMQ launched "HiveMQ Platform" for industrial data on 9 September 2026 | ✅ | hivemq.com/news, read 2026-12-25 |
| 53 | Aeron 1.54.4 on 9 December 2026; 1.54.3 on 25 November 2026; Aeron Cluster provides Raft-replicated state machines; an Archive module records streams to persistent storage for replay | ✅ | github.com/aeron-io/aeron releases and repository description; real-logic.org, read 2026-12-25 |
| 54 | Chronicle Queue 2026.10 on 21 December 2026 | ✅ | github.com/OpenHFT/Chronicle-Queue releases, read 2026-12-25 |
| 55 | libzmq 4.3.5 released 9 October 2023, relicensed to MPL 2.0 | ✅ | github.com/zeromq/libzmq release v4.3.5, read 2026-12-25 |

### Protocol, cloud, MQTT and the mesh

| # | Claim | Verdict | Source and date |
|---|---|---|---|
| 56 | MQTT 5.0 is an OASIS Standard dated 7 March 2019; §4.3.3 defines QoS 2 exactly-once delivery; the spec's example notes a QoS 2 publish delivered at QoS 1 may duplicate | ✅ | docs.oasis-open.org/mqtt/mqtt/v5.0, read 2026-12-25 |
| 57 | MQTT 5.0 defines no transaction manager and no enlistment of an application database | ✅ (that none is defined) | Same specification; the specification defines client-server and server-client delivery only |
| 58 | Solace's MQTT 3.1.1 conformance documentation states QoS 2 messages from clients are treated as QoS 1 and QoS 2 subscriptions are downgraded to QoS 1, "allowed by the specification" | ✅ | docs.solace.com MQTT 3.1.1 conformance spec, §4.3.3, read 2026-12-25 |
| 59 | "MQTT QoS 2 gives exactly-once delivery into the application's database" | ❌ **Rejected** | The guarantee is a link guarantee (spec §4.3.3) and stops at the broker; the application's commit is outside it |
| 60 | Amazon EventBridge generally available 11 July 2019 | ✅ | aws.amazon.com "Introducing Amazon EventBridge", posted 11 July 2019 |
| 61 | Azure Event Grid generally available 30 January 2018 | ✅ | azure.microsoft.com GA post; "Last week in Azure" week of 29 January 2018 |
| 62 | Google Cloud Pub/Sub generally available 12 August 2015 | ✅ | Google Cloud blog, 12 August 2015 |
| 63 | SNS filter policies match message attributes; wildcard patterns on attribute values; complexity budget of 100 points and at most 3 wildcards per pattern; no nested filter policy for attribute-based filtering | ✅ | docs.aws.amazon.com, filter-policy constraints and string value matching, read 2026-12-25 |
| 64 | Azure Service Bus subscription filters are SQL, correlation or boolean filters over system and application properties; SQL `LIKE` uses `%` and `_`, and cannot filter on the body | ✅ | learn.microsoft.com, topic-filters and filter examples, read 2026-12-25 |
| 65 | Azure Service Bus Geo-Replication is Premium-tier, primary-secondary, one secondary region, and the secondary cannot be read or written | ✅ | learn.microsoft.com, service-bus-geo-replication, read 2026-12-25 |
| 66 | "Azure Service Bus geo-replication is active-active" | ❌ **Rejected** | The documentation is explicit: one primary serves producers and consumers; the secondary is unavailable |
| 67 | Google Cloud Pub/Sub subscription filters match attributes only, not message data, and cannot be changed or removed once applied | ✅ | docs.cloud.google.com, subscription properties and filtering, read 2026-12-25 |
| 68 | Confluent Cluster Linking connects clusters and mirrors topics; supported sources include Confluent Platform 7.0.x+ and Kafka 3.0.x+; available in Confluent Cloud | ✅ | docs.confluent.io, cluster-linking, read 2026-12-25 |
| 69 | Confluent Platform 8.0 released 11 June 2025, built on Apache Kafka 4.0 | ✅ | docs.confluent.io versions-and-interoperability; Confluent blog "Confluent Platform 8.0" |
| 70 | Oracle TxEventQ enqueues and dequeues can be incorporated in database transactions without distributed transactions; supported by Data Guard; 23ai adds refined Kafka Java API compatibility | ✅ | docs.oracle.com AQ/TxEventQ guides (23ai, 26), read 2026-12-25 |
| 71 | "No native, vendor-supported bridge from one cloud's event bus to another's was found" | ✅ (that none was found) | Searches in this pass; an absence finding, not a proof of non-existence |
| 72 | IBM MQ supports a backout threshold and backout requeue queue (BOTHRESH, BOQNAME) for poison messages, and a queue-manager dead letter queue | ✅ | IBM Docs, "Handling poison messages in IBM MQ classes for JMS", MQ 9.4.x, read 2026-12-25 |
| 73 | RabbitMQ dead-letters messages to a dead-letter exchange on rejection, TTL expiry, length overflow, or a quorum queue exceeding its delivery limit | ✅ | rabbitmq.com/docs, "Dead Letter Exchanges" (four triggers; quorum-queue delivery limit), read 2026-12-25 |

---

## 17. What Could Not Be Verified, the Glossary, the Cross-References and the Close

### What could not be verified

Ten entries, honestly recorded, because a gap that is named is a gap a reader can close.

1. **Any price.** None for Solace (the sibling guide's finding, reaffirmed by not finding one), none for IBM MQ, TIBCO EMS, EMQX, HiveMQ or Confluent. IBM publishes part numbers; Solace publishes a PCU formula; neither publishes a price. **Anyone budgeting from this guide should assume zero price knowledge and demand itemised written quotes.**
2. **A latency figure for any replacement.** No published figure was verified for Aeron, Chronicle Queue, NATS, Kafka, IBM MQ, EMQX or HiveMQ in this pass. The only verified figures are Solace appliance numbers. Section 15 therefore concludes that Job A's replacement needs a benchmark, not a citation.
3. **The 2026 Cloud Software Group separation of Citrix and TIBCO.** Reported by 9fin (June 2026) and Bloomberg Law (3 September 2026); no primary CSG or TIBCO statement was located. Marked flagged in the audit.
4. **HiveMQ's funding and enterprise licence terms.** The funding figures come from third-party company profiles; HiveMQ's own funding page and any price list were not read. HiveMQ's changelog was read, so the release facts are verified and the ownership facts are not.
5. **EMQX 6.0's multi-tenancy internals.** The press release claims complete multi-tenancy and tenant isolation; the product documentation was not read, so the claim is printed as the vendor's and flagged.
6. **A dead-letter equivalent in NATS JetStream.** JetStream has consumers, acknowledgement policies and delivery limits; whether that constitutes a dead-message destination with redelivery limits in the Solace sense was not verified in this pass.
7. **The unplanned-failover RPO of IBM MQ CRR.** The announcement states RPO zero for **planned switchover** and describes replication as asynchronous; the RPO for unplanned failover is not in the announcement and was not found elsewhere.
8. **Whether Confluent Cluster Linking supports bidirectional active-active replication for arbitrary topics.** Its documentation describes links and mirroring; bidirectional operation was not verified in this pass and is not claimed here.
9. **Solace's own dual-run and migration licensing.** Whether the connection metric is waived, discounted or unchanged during a migration period is not published, and the sibling guide records the same absence (§12). Section 13 therefore states the conservative assumption.
10. **Google Cloud Managed Kafka's current status.** The Kafka alternatives guide records it as announced in 2024; whether it is generally available in December 2026 was not re-verified in this pass.

### Glossary

**Appliance (Solace 3530 / 3560)** - the hardware form factor; the only form factor with published latency figures (~20 µs Direct, ~75 µs Guaranteed at 140K msg/s, vendor datasheet).

**Aeron** - a transport (UDP unicast, multicast, IPC) plus Aeron Cluster (Raft-replicated state machines) and an Archive module for persistent recording; 1.54.4 on 9 December 2026.

**BSL 1.1 (Business Source License)** - a source-available licence; EMQX has used it from version 5.9 (May 2025), converting each version to Apache 2.0 four years after publication.

**Cluster Linking** - Confluent's mechanism for connecting clusters directly and mirroring topics between them; available in Confluent Platform and Confluent Cloud.

**CRR (Cross-Region Replication)** - IBM MQ 10.0's asynchronous replication of a queue manager across regions inside Native HA; unplanned failover and planned switchover (RPO zero on the latter); sold as an add-on.

**Direct messaging** - Solace's best-effort path: not retained for offline clients, discardable under congestion, unacknowledged.

**DMR (Dynamic Message Routing)** - the mechanism that makes a set of Solace brokers a mesh: subscriptions propagate and are summarised, and messages are forwarded by interest.

**The three jobs** - this guide's decomposition of Solace: the ultra-low-latency distributor, the multi-protocol translation hub, the wide-area event mesh. Each has a different best alternative.

**Guaranteed messaging** - Solace's acknowledged, stored delivery; subscriptions attach to an endpoint (queue or topic endpoint), not to a client.

**Geo-replication** - Pulsar's active-active replication of a namespace across clusters; also the generic term for cross-region replication (Azure Service Bus uses it for an active-passive Premium-tier pair).

**JetStream** - NATS's persistence layer: streams (with limits), consumers (with acknowledgement policies), stream mirroring and sourcing.

**KIP-932 / share groups** - Queues for Kafka: cooperative consumption with per-record acknowledgement and delivery-attempt counting; preview in Kafka 4.1, production-ready in 4.2.

**Leaf node** - a NATS server that dials outbound to a hub and bridges subject interest; the edge-extension mechanism.

**Licence metric (connections)** - Solace's commercial unit: every consumer, every internal DMR/replication/bridge client, every platform feature counts against it.

**Message VPN** - Solace's isolation unit: its own topic space, clients, authentication, ACLs, bridges, replication state and replay configuration; five on Enterprise software, one on Standard, one per Solace Cloud service.

**MirrorMaker 2 (MM2)** - Kafka's cross-cluster replication tool for DR, aggregation or migration.

**Native HA** - IBM MQ's log-replication high availability: three queue-manager instances, one active, replicated log.

**Outbox** - writing an event to a table inside the business transaction and publishing it from a worker; the "no broker" alternative for an internal hop.

**QoS 0 / 1 / 2** - MQTT's qualities of service: at most once, at least once, exactly once - per MQTT 5.0 §4.3.3, a link guarantee between client and server.

**RDQM (replicated data queue manager)** - IBM MQ's DRBD-based three-node high availability for RHEL, and its DR/HA cross-site variant; Native HA is now preferred in most circumstances.

**Replay log** - Solace's size-limited, VPN-scoped, non-replicated store of Guaranteed messages for replay.

**RPO (recovery point objective)** - the tolerated data loss on failover; IBM MQ CRR claims zero for a planned switchover.

**Share group** - the KIP-932 consumer group: cooperative consumption of a topic with per-record acknowledgement; a queue-like construct over a log.

**Subscription exception (`!`)** - a Solace queue subscription operator that excludes a subtree; no equivalent was found in the candidates reviewed.

**Supercluster** - NATS clusters joined by gateways, which forward only where there is interest in the target cluster and prefer local workers (geo-affinity).

**TxEventQ (Transactional Event Queues)** - Oracle Database's in-database partitioned queues; enqueue and dequeue can join the database transaction; 23ai adds refined Kafka Java API compatibility.

**Topic hierarchy** - an address of levels separated by `/` in Solace (or `.` in NATS and RabbitMQ); the object that a mesh propagates and a cloud filter cannot reproduce.

### Cross-references

- [solace_platform_guide.md](solace_platform_guide.md) - the boundaried guide. §2 (dated company history), §3 (product family and connector catalog), §4 (topics, queues, VPNs, replay), §5 (protocols and field loss), §6 (DMR), §7-§9 (HA, tenancy, operations), §11 (Solace versus Kafka and versus IBM MQ, and the record-versus-message framing this guide cites rather than re-argues), §12 (cost and licensing as far as it is public), §13 (when not to choose it), §15 (its own single-site worked example).
- [kafka_alternatives_guide.md](kafka_alternatives_guide.md) - the Kafka-alternatives taxonomy this guide does not re-rank. Covers Redpanda, Pulsar, RabbitMQ, Kinesis, NATS, RocketMQ, Redis Streams and Google Pub/Sub in 903 lines and mentions Solace zero times (measured 2026-12-25).
- [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) - integration architecture; its line 431 is the event-mesh category row this guide expands into Section 10.
- [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) - queue-manager and channel recovery mechanics; the counterpart to Section 6's topology-level account of MQ 10.0.
- [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) - failure domains, blast radius and per-tenant SLOs; the vocabulary Section 8 applies to tenancy.
- [dds_guide.md](dds_guide.md) - the data-centric pub/sub alternative for the latency job, with no broker in the data path.
- [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) - the delivery-guarantee trade-offs behind gate G2 in Section 12.
- [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md) - the mainframe and core estate the payment-instruction job (Section 15, J2) touches.
- [../banking/financial_infrastructure_guide.md](../banking/financial_infrastructure_guide.md) - payment-infrastructure context for the instruction queue.
- [../banking/capital_markets_architecture_guide.md](../banking/capital_markets_architecture_guide.md) - the trading-floor context the pre-trade risk fan-out (Section 15, J1) sits in.

### The Close

The argument, in order.

Solace does three jobs at once, and a licence renewal hides the join. The latency job is an appliance and a best-effort routing path; the translation job is a broker with its own protocol as the hub; the mesh job is a routing table the network computes. Each is a real product, each has a real replacement, and the replacements are different products: a transport, a durable transactional broker or a log, a routed or mirrored topology. **The question is never "what replaces Solace" but "which of Solace's three jobs am I replacing".**

The candidates are dated and they are strong. Kafka 4.4 with share groups production-ready since 4.2 covers the record and the queue and leaves the protocol bridge to connectors that IBM now ships with MQ. IBM MQ 10.0, generally available on 16 June 2026, has added cross-region replication, Native HA and an included Kafka Connect framework, so the conservative broker now reaches two of the three jobs from the other direction, at a processor-based price. NATS has graduated from the CNCF and its gateway behaviour is the closest thing to DMR outside Solace - for subjects, not for JMS destinations. RabbitMQ's topic exchanges and NATS's subjects are easier translations of a Solace topic tree than Kafka's flat names, and neither has a Message VPN. An MQTT broker is a device edge and nothing more, and its own specification says why: exactly-once is a hop guarantee, and Solace's own conformance documentation admits the downgrade. The cloud pub/sub services are the strongest argument for leaving until the estate remembers it is cross-cloud and its filtering model is an attribute bag. In-transaction options - TxEventQ and the outbox - are the alternatives nobody quotes and the ones that delete requirements instead of replacing products.

What does not survive is the part the business case always under-prices. Topic trees become naming conventions or property bags. Subscription exceptions vanish. Queues lose their order-mode expressiveness and, in Kafka, become a key-design exercise. Replay changes meaning. Message VPNs become accounts or vhosts or namespaces, none of which bundles queues, replay and replication state. Connectors are integration projects - the largest hidden line in the migration. Clients using only standard protocols port; clients using SMF properties are rewritten, and the AMQP-persistent-only rule means the latency clients are probably in the rewrite set. DMR becomes a topology someone has to enumerate. And the licence runs until the last consumer moves, so dual-run is a payment with a date on it.

Then the cost, stated without a single invented figure. Solace publishes no price, the free edition is not production-deployable, the licence counts connections so the bill is fan-out-shaped whatever the requirement is, and the three-product arithmetic turns on one question: **how many of the three products does the estate already own?** Where MQ is already on the z/OS estate and Kafka is already in the data platform, leaving is one new product and two retirements; where none is owned, it is three contracts, three on-call surfaces and an integration project between them. The convergence was the thing being paid for, and its price is the difference between one on-call surface and three, measured in the migration.

The case against is printed as strongly as the evidence allows. A modern Kafka stack plus connectors, share groups and a mirror looks like one replacement, and the categories are converging from both ends - the routing vendor bought a Kafka-API-compatible object-storage engine in October 2026, and the log vendors added queues and tiered storage. Leaving a working broker is a bet with a long tail, and the safer bet is often a renegotiation. The cheapest alternative is to use less messaging: the licence counts connections, so deleting subscriptions is a savings plan that needs no migration at all. And an integrated platform can be worth a premium precisely because three parts, operated, cost more than one - a premium that cannot be priced from public sources, because the incumbent publishes no price.

The worked example is where this guide takes its own stand. Cymbal Bank decomposed one licence into three jobs and replaced each with a different product: a transport for the pre-trade risk fan-out, IBM MQ on the mainframe for the payment instruction, a Kafka mirror for Singapore and Tokyo. Two of the three jobs paid for their own replacements and one was already owned, and one of the three strengthened a transaction boundary, which is the case for leaving at its best. And the operational count tripled: three runbooks, three release calendars, three trust models, and a new question at 03:00 - which of the three is the cause. The unresolved item is the latency, and it is unresolved because no verified figure exists for the replacement; the honest record says benchmark it or the largest saving is not real.

This guide does not declare a correct option, because the correct option is a decision about which of the three jobs *this* bank actually needs, made with itemised quotes on the table. What it does declare is narrower and, it is hoped, more useful: **an estate that leaves Solace to save a licence usually ends up running three products instead of one - so the decision is not whether the licence was worth it, but whether the estate was paying for a broker or for the convergence.**

**three jobs, three replacements, one convergence: if you leave, know which of the three you were buying - and price the two you will now have to run yourself.**

---

*Related guides: [solace_platform_guide.md](solace_platform_guide.md) (the Solace platform, its dated history, its comparisons and its public cost position) · [kafka_alternatives_guide.md](kafka_alternatives_guide.md) (the Kafka-alternatives taxonomy and selection framework) · [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) (integration architecture and the event plane) · [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) (MQ recovery mechanics) · [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) (failure domains and multitenancy) · [dds_guide.md](dds_guide.md) (the data-centric low-latency alternative) · [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) (delivery-guarantee trade-offs) · [../banking/capital_markets_architecture_guide.md](../banking/capital_markets_architecture_guide.md) · [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md) · [../banking/financial_infrastructure_guide.md](../banking/financial_infrastructure_guide.md)*

— Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore
