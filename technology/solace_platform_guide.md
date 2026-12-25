# The Solace Platform - Routing, Not Storage

**Author:** Jack Liu Shurui, Solution Architect
**Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research) - **Series:** Technology Research Guides - **Version:** 1.0 - **Date:** December 2026
**Context:** A first-principles examination of the Solace Platform (the product formerly sold as PubSub+): what it actually is, how it routes, what its event mesh costs to run, and the one architecture question that decides between it and a log - are these events a **record** or a **message**? Every product name, date, protocol and number in this guide was verified at source during the writing pass on 25 December 2026; where a page would not load or a figure is not published, that is stated rather than filled from memory.

**Companion guides (cross-reference, do not re-derive):** [kafka_alternatives_guide.md](kafka_alternatives_guide.md) for the broker-alternatives landscape; [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) for integration architecture and where an event mesh sits in it; [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) for messaging-tier recovery mechanics; [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) for the availability/multitenancy tension this guide applies but does not re-argue; [dds_guide.md](dds_guide.md) for the data-centric pub/sub alternative in the low-latency space.

**Table of Contents**

1. [The Overview, the Gap and the Boundary This Guide Does Not Cross](#1-the-overview-the-gap-and-the-boundary-this-guide-does-not-cross)
2. [The Company: A Hardware Heritage and a Rename](#2-the-company-a-hardware-heritage-and-a-rename)
3. [The Product Family](#3-the-product-family)
4. [The Core Model: Topics, Queues and Message VPNs](#4-the-core-model-topics-queues-and-message-vpns)
5. [Protocols and Interoperability: One Publish, Many Consumers](#5-protocols-and-interoperability-one-publish-many-consumers)
6. [The Event Mesh: Dynamic Message Routing](#6-the-event-mesh-dynamic-message-routing)
7. [High Availability and Disaster Recovery](#7-high-availability-and-disaster-recovery)
8. [Multi-Tenancy: What a Message VPN Isolates](#8-multi-tenancy-what-a-message-vpn-isolates)
9. [Operations: What the On-Call Engineer Owns](#9-operations-what-the-on-call-engineer-owns)
10. [Banking Use: What Is Documented](#10-banking-use-what-is-documented)
11. [The Comparison: Solace Against Kafka and Against IBM MQ](#11-the-comparison-solace-against-kafka-and-against-ibm-mq)
12. [Cost and Licensing: What Is Public](#12-cost-and-licensing-what-is-public)
13. [When Not to Choose It](#13-when-not-to-choose-it)
14. [The Case Against the Thesis](#14-the-case-against-the-thesis)
15. [The Cymbal Bank Worked Example](#15-the-cymbal-bank-worked-example)
16. [The Claims Audit](#16-the-claims-audit)
17. [What Could Not Be Verified, the Glossary, the Cross-References and the Close](#17-what-could-not-be-verified-the-glossary-the-cross-references-and-the-close)

---

## 1. The Overview, the Gap and the Boundary This Guide Does Not Cross

The thesis is one sentence: **Solace's bet is routing, not storage, and the question it settles is not "which is faster" but "are these events a record or a message".**

A record is a position in an ordered, retained sequence. Its value is that it survives, in order, for as long as the retention policy says, and that any reader can go back to an old position and read it again. Kafka is a record store with a delivery mechanism attached: the partition *is* the ordering guarantee, the offset *is* the reader's address, and replay is not a feature but the consequence of the storage contract.

A message is a delivery to a destination. Its value is that it reached a named place, under a named guarantee, on a path that the infrastructure chose. Solace is a router with storage attached: the topic *is* the address, the queue *is* the destination, the wildcard subscription *is* the path computation, and retention exists to serve guaranteed delivery and a bounded replay, not to be the contract. Solace's own documentation is explicit that this is the primary object: "Topics are central to how Solace event brokers move events from publishers to subscribers" (docs.solace.com, Event Messaging Overview, read 2026-12-25).

Both platforms can do the other's job, badly. Kafka can emulate a queue (and, as the sibling guide records, Kafka 4.1 added queue semantics) but a topic-pattern-addressed queue with per-message acknowledgement, a dead-message queue and a broker-side replay log is not what the log is for. Solace can retain and replay (it has a replay log and a message spool measured in terabytes) but the replay log is a ring buffer evicted by size, is scoped to a Message VPN, is not replicated to the disaster-recovery site, and stores only Guaranteed messages - which is a different promise from "the log is the system of record". The choice between them is therefore about **which property must be first-class**, and the honest answer is that most estates need one property first-class and the other second-class, and should say which.

### The gap this guide fills, measured

The repository's Kafka alternatives guide is the natural home for "Solace vs Kafka" and it does not have it. On 2026-12-25, in this pass, `grep -ci solace technology/kafka_alternatives_guide.md` returned **0** across a 903-line guide that compares Redpanda, Apache Pulsar, RabbitMQ, Amazon Kinesis, NATS, Apache RocketMQ, Redis Streams and Google Cloud Pub/Sub. That is the gap stated in the dispatcher's own words, and it is worth naming precisely: a 903-line survey of the Kafka-alternative landscape that covers eight platforms and mentions the one Canadian vendor that sells against Kafka in the same accounts, zero times. The alternatives guide's taxonomy is by *architecture* (log, queue, streaming, cloud-managed) and Solace does not fit any of its boxes cleanly, which is probably why it fell out.

The integration guide does mention the event mesh, once, as a category row: "**Event mesh** | The event plane only: moving events across brokers, clouds, and geographies | Topic routing, bridging (MQ↔Kafka, Kafka↔MQ), global discovery | **Solace-class brokers**, Kafka MirrorMaker / Confluent Cluster Linking, AMQP bridges" ([enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md), line 431). "Solace-class" is a category, not a product, and that guide's job is to teach the pattern, not the vendor. Section 6 of this guide is the depth that row compresses.

### The boundary, declared by name

| Guide | Lines | Lines of ownership - and what this guide does not do |
|---|---|---|
| [kafka_alternatives_guide.md](kafka_alternatives_guide.md) | 903 | Owns the alternatives landscape: Redpanda, Pulsar, RabbitMQ, Kinesis, NATS, RocketMQ, Redis Streams, Google Pub/Sub, the selection framework, migration. **Mentions Solace zero times** (verified 2026-12-25). This guide owns the comparison that guide never makes; it does not re-rank the eight platforms it covers. |
| [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) | 749 | Owns integration architecture: ESB, integration mesh, iPaaS, API gateway, the event plane as a pattern. Names the event mesh only as a category row and "Solace-class" once (line 431). **This guide does not re-teach integration architecture**; where an event mesh is placed in an estate, that guide is the reference. |
| [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) | 1298 | Owns messaging-tier DR mechanics: queue-manager and channel state, log and backup, broker recovery. **This guide does not re-derive MQ recovery**; Section 7 covers what Solace's own replication does and does not replicate. |
| [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) | 1063 | Owns the availability-versus-multitenancy argument, failure domains, blast radius, per-tenant SLOs. **Section 8 applies its vocabulary to a Message VPN and does not restate the argument.** |
| [dds_guide.md](dds_guide.md) | 778 | Owns the data-centric pub/sub model (DCPS, QoS policies, no broker in the data path) that competes with Solace in low-latency trading. Not re-derived here. |

### The decoder

Nine terms carry the guide. Several are used loosely in the market, so they are pinned to the vendor's own words.

| Term | Working meaning in this guide (vendor definition in quotes where one exists) |
|---|---|
| **Event broker** | The Solace product that moves messages. "Solace Event Broker" is the current name; three form factors exist - software, appliance, and the cloud-managed event broker service (docs.solace.com, Name Changes for Solace Products, read 2026-12-25). |
| **SMF** | Solace Message Format - "the underlying messaging protocol for Solace" (docs.solace.com, Topics, read 2026-12-25). Every open protocol's message is translated into an SMF message on arrival and back out on delivery. |
| **Topic** | A hierarchical address of levels separated by `/`; case-sensitive; maximum 128 levels and 250 bytes (docs.solace.com, Topics, read 2026-12-25). |
| **Queue / endpoint** | The store a Guaranteed message lands in. "A queue is an endpoint configured with topic subscriptions that clients can publish messages to and consume messages from" (docs.solace.com, Topic Endpoints and Queues, read 2026-12-25). |
| **Direct messaging** | Best-effort: not retained for a disconnected client, discardable under congestion, not acknowledged. For "high-rate or very low-latency" applications that tolerate loss (docs.solace.com, Event Messaging Overview). |
| **Guaranteed messaging** | Persistent: "messages can't be lost once they are acknowledged by the event broker"; subscriptions attach to an endpoint, not to a client; delivery is acknowledged (same source). |
| **Message VPN** | The isolation unit. "A managed object on an event broker that allows for the segregation of topic space and clients" (docs.solace.com, Message VPNs, read 2026-12-25). |
| **DMR** | Dynamic Message Routing - the mechanism that makes a set of brokers an event mesh by propagating subscriptions and forwarding messages according to them (docs.solace.com, Dynamic Message Routing, read 2026-12-25). |
| **Record versus message** | This guide's own framing, not a vendor term. Record = retained, ordered sequence addressed by position. Message = delivery to a destination, addressed by topic, governed by a delivery guarantee. Section 11 turns this into the comparison; Section 15 turns it into a design. |

A note on scope honesty: this guide is written from public sources only. Solace publishes architecture, protocol and limits documentation in the open, which makes most of the technical claims checkable; it does not publish prices, customer contract terms, or independent performance benchmarks, which makes the commercial claims mostly uncheckable. Where that asymmetry affects an argument, it is flagged rather than papered over.

---

## 2. The Company: A Hardware Heritage and a Rename

Solace is a private Canadian company, founded in 2001, headquartered in Ottawa (Kanata), controlled by a New York private-equity firm since 2016, and named after the thing it spent its first seventeen years selling: a low-latency message router in a rack.

### The founding, and the claim that had to be rejected

The task brief that prompted this guide carried a specific claim - that Solace was founded in 2001 as a Salomon Smith Barney spin-out. **That claim does not survive verification and is rejected.** No source found in this pass - not Solace's own team pages, not the 2016 acquisition coverage, not the Ottawa Citizen or Globe and Mail profiles of the founder - describes a bank spin-out. The accounts that do exist describe something else and agree with each other:

- Wikipedia's company entry (read 2026-12-25) states founding in 2001 by **Craig Betts**, "with the idea of embedding messaging functionality in hardware", headquartered in Kanata, Ontario; and names Denis King as President & CEO and Betts as Founder and Chairman.
- Solace's own team page for Craig Betts (read 2026-12-25): "Craig Betts founded Solace with the vision of embedding application intelligence directly into networks." That is a networking thesis, not a banking one.
- The Ottawa Citizen's coverage of the 2016 acquisition (6 April 2016) gives the origin story in the founder's own terms: **"Company founder and chief executive Craig Betts got the idea for Solace Systems when, while working as a systems integrator, he grew frustrated at the difficulty of making software applications talk to one another."**
- The Globe and Mail's profile of the CEO transition (2017) adds the financing history: Betts "spent seven hard years raising money and building out his firm's technology", with backing during the 2000s from Terry Matthews, Teachers Private Capital, Genuity Capital Partners and the Tandem Expansion Fund. The Ottawa Citizen's 2016 piece puts the total raised since 2001 at "more than $60 million".

The person who thought the company up came from systems integration and networking capital, not from a bank's trading floor. The low-latency reputation came later, from the customers.

### The appliance heritage, dated

This is the part of Solace's history that is genuinely different from every broker it competes with, and it is unusually well documented because the company issued press releases for each generation.

| Date | Event | Source (all read 2026-12-25) |
|---|---|---|
| 2001 | Solace Systems founded in Ottawa by Craig Betts | Wikipedia; Ottawa Citizen 2016-04-06; solace.com/company/team/craig-betts |
| April 2004 | Flagship product released. A 5 October 2004 release refers to "releasing our flagship product in April 2004" | Press release, Solace Opens Toronto Sales and Support Office, 2004-10-05 |
| 25 April 2005 | **3200 Series Multiservice Message Router** reaches general availability; chassis with redundant system elements, 3202 routing module "a silicon-based content processing engine", running **SolOS 2.0** | Press release, 2005-04-25. *EE Times* (2005-04-25) reported "custom silicon and a proprietary real-time OS", FPGA-based acceleration, and that "Solace had to develop a hard-real-time operating system, SolOS". |
| 15 April 2008 | **3260 Content Router**: up to 10 hardware blades; "millions of messages per second with latency measured in tens of microseconds"; **Topic Routing Blade** "greater than 10 million messages per second per blade"; **Network Acceleration Blade** "eight million messages per second per installed blade, with just tens of microseconds of latency overhead" | Press release, 2008-04-15 |
| 3 June 2014 | **3500 series** (3560 and 3530), 2U chassis with 6 and 8 blades; 3560 at "450,000 guaranteed messages per second", fan-out "up to 1.6 million", non-persistent fan-out "as high as 24 million messages per second"; 200,000 simultaneous web-messaging connections; 20-25% less power than the 3200 series; **SolOS 7.0** | Press release, 2014-06-03 |
| 6 April 2016 | **Bridge Growth Partners acquires a majority interest** in Solace Systems | Bridge Growth Partners release, 2016-04-06; BusinessWire same date; *Bloomberg* same date ("Solace provides messaging technology to banks, exchanges") |
| 8 September 2017 | Founder **Craig Betts becomes Executive Chairman**; **Les Rechan** (ex-Halogen Software) becomes President and CEO | Solace press release, 2017-09-08 |
| (2020) | **Denis King**, previously COO, becomes CEO, replacing Rechan | Wikipedia; RedMonk client profile 2020-06-18 |
| 24 May 2018 | **Solace PubSub+** brand launched; free edition announced; PubSub+ Cloud generally available after a six-month beta | Solace press release, 2018-05-24 (also PRNewswire/CNW same date) |
| 29 November 2018 | **"Event Mesh"** announced, with DMR, message replay, and Kafka connectors | Solace press release, 2018-11-29 |
| 5 May 2026 | Bridge Growth closes a **single-asset continuation vehicle of US$790 million (C$1.1 billion)** for Solace, co-led by Apogem, Golub, HSBC Asset Management and Schroders Capital; Bridge Growth to hold "over 15%" post-closing; HOOPP rolls its minority position | Solace press release, 2026-05-05; *Bloomberg* same date |
| 26 August 2026 | Mike Capone, former CEO of Qlik, joins the Solace board | Solace press release, 2026-08-26 |
| May 2025 | **"PubSub+" retired from product names.** PubSub+ Platform becomes Solace Platform, PubSub+ Event Broker becomes Solace Event Broker, PubSub+ Cloud becomes Solace Cloud, PubSub+ Connectors become Micro-Integrations | Solace blog, Introducing Solace Platform; docs.solace.com, Name Changes for Solace Products (both read 2026-12-25) |

Three things in that table matter for an architecture decision.

**The appliance was the business, and the pivot was deliberate.** The 2005 and 2008 releases describe a silicon-and-OS router aimed at carrier-grade and financial message routing; the 2014 release still leads with rack-unit density and blades. The 2018 release is the turn: a free software edition, a cloud service going GA, and a brand name ("publish/subscribe *plus*") that advertises patterns rather than hardware. The 2016 acquisition by a growth-equity firm is the same story told financially - *Bloomberg*'s framing of Bridge Growth's rationale was cloud, big data and IoT.

**The company sold to banks and exchanges before it sold to anyone else.** *Bloomberg*'s 2016 coverage identifies the customer base as banks and exchanges; the 2018 "About Solace" boilerplate names SAP, Barclays and the Royal Bank of Canada. The 2018 event-mesh release names RBC Capital Markets as running a Solace event mesh in production. That is the low-latency heritage, and it is real - but note what it is: the heritage is an **appliance** at a **trading** firm. Section 14 asks whether the advantage generalises past the appliance.

**There is no acquisition of other companies in the timeline until 2026.** Solace acquired the **assets of Nisshi.io** - an Apache 2.0, Apache Kafka API-compatible, "diskless" streaming project that stores stream data in object storage - announced as part of the Fall 2026 product edition on **27 October 2026**. The project was previously named Tansu (renamed at version 0.7, released 16 October 2026); its creator, Peter Morgan, joined Solace to lead the engineering team; the enterprise version is "in development and not yet generally available" (Solace press release 2026-10-27; Solace blog, Nisshi Diskless Streaming, read 2026-12-25). That single transaction is the most thesis-relevant fact in this guide, because the routing vendor just bought a storage product with a Kafka-shaped API. Section 14 takes it up.

An honest note on the ownership state: as of the 2026 continuation vehicle, Solace is still private and still controlled by the same sponsor that bought it in 2016. There is no public financial disclosure, so revenue, growth and customer count are not verifiable from any source reviewed here - the company-page figures "480+ employees, 17+ offices, 25 patents" on solace.com/company (read 2026-12-25) are the vendor's own marketing numbers and are repeated here as such.

---

## 3. The Product Family

Solace stopped describing itself as a message broker some time ago. The current packaging has four "foundational capabilities" - agentic processing, stream data processing, event mesh, and democratized access - over a set of separately named products (solace.com/company and solace.com/products/platform, read 2026-12-25). The table below is the estate as named in the documentation and release notes, not the marketing diagram. The 2025 rename matters operationally: GitHub repositories, Docker images and Kubernetes resources still carry `pubsubplus`, and older runbooks use the old names, so the mapping in docs.solace.com's "Name Changes for Solace Products" page is the reference to keep.

| Product (current name) | Former name | What it is for | What it runs on | Licensing, as far as it is public |
|---|---|---|---|---|
| **Solace Event Broker** (Software) | Solace PubSub+ Software Event Broker | The broker itself; two editions, Standard and Enterprise | Hypervisors (VMware, KVM, Hyper-V), containers, AWS/Azure/GCP/OpenStack, Kubernetes, OpenShift, PCF (solace.com, Self-Managed Software, read 2026-12-25) | Standard Edition is free (limits in Section 12); Enterprise Edition licensed. No list price published |
| **Solace Event Broker** (Appliance) | Solace PubSub+ Appliance | Hardware-accelerated broker for deterministic low latency | **Solace 3530** and **Solace 3560** (2U, 6 and 8 blades); 4x10GE or 8x10GE I/O cards (press release 2014-06-03; appliance page read 2026-12-25) | Sold as a licensed appliance; no list price published |
| **Solace Cloud** event broker service | PubSub+ Cloud / PubSub+ Event Broker Service | Managed broker, one dedicated instance per service, one Message VPN per service | Public clouds, virtual private clouds, on-prem Kubernetes | Service classes by connection count (Section 12); no list price published |
| **Solace Event Portal** | PubSub+ Event Portal | Design, catalog, discover, govern events, schemas and event APIs; generates AsyncAPI; audits runtime against design; pushes broker configuration | SaaS | Subscribed separately; docs indicate features gate on subscription. A cached price point exists (Section 12) |
| **Event mesh / Mesh Manager** | same | Builds and visualises a mesh of event broker services; creates the DMR links | Inside Mission Control (Solace Cloud Console) | No separate price found; requires the mission-control-manager role |
| **Mission Control** | PubSub+ Mission Control | The management plane: deploy, upgrade, patch and operate brokers; contains **Cluster Manager** and **Mesh Manager** | SaaS for Solace Cloud; coming to self-managed estates as **Sovereign Home Cloud** (Fall 2026) | No separate price found |
| **Broker Manager** | PubSub+ Broker Manager | Per-broker web GUI: queues, clients, subscriptions, VPN settings, monitoring | Local browser for software/appliance; Cloud Console for cloud brokers | Included |
| **Solace Insights** | PubSub+ Insights | Observability: account and service dashboards, monitors, logs and metrics, distributed tracing | Cloud-delivered; backend "powered by Datadog" (solace.com, Observability, read 2026-12-25) | Docs: dashboards "visible only when the account is subscribed to Insights" - so separately subscribed |
| **Solace Micro-Integrations** | PubSub+ Connectors | Connectors and processors that move events on and off the mesh: **IBM MQ**, **TIBCO EMS**, JMS, Oracle AQ, Salesforce, SQS, SNS, Azure Service Bus, Google Pub/Sub, Snowflake, PostgreSQL, MySQL CDC, SQL Server CDC, SFTP, MQTT, plus the **Micro-Integration Development Kit** with an AI-assisted workflow (Fall 2026) | Runtimes alongside the mesh | Included or subscribed per packaging; not published |
| **Solace Agent Mesh** | n/a | Agent framework: orchestration, connectors (SQL, API, MCP), gateways (web chat, Slack, Teams), RBAC against the requesting user's permissions | Community edition is open source on GitHub (SolaceLabs/solace-agent-mesh); **Enterprise** GA 2 December 2025; **Agent Mesh Desktop** for Mac/Linux/Windows and a third-generation Go architecture in Fall 2026 | Community free; Enterprise commercial |
| **Solace Schema Registry** | n/a | Datastore for sharing event schemas across EDA and API estates | Self-managed | Listed on docs.solace.com (read 2026-12-25); licensing not published |
| **Nisshi Diskless Streaming** | n/a (acquired) | Kafka API-compatible streaming with data in object storage (S3, Google Cloud Storage, PostgreSQL, SQLite) | Single binary; "brokerless"/diskless by design (solace.com blog, read 2026-12-25) | Open source Apache 2.0; enterprise version "in development and not yet generally available" (press release 2026-10-27) |
| **Studio / Pipeline Manager** | n/a | Visual design of real-time integration pipelines, defined in configuration for CI/CD | In Solace Platform | New in Fall 2026; naming is inconsistent between the release blog ("Studio") and the edition page ("Pipeline Manager") - see Section 16 |
| **Broker MCP Server** | n/a | Model Context Protocol server letting AI assistants monitor and manage brokers: **29 read-only tools** and, opt-in, **18 write-capable tools** | Alongside the broker | New in Fall 2026 |

Two structural observations about that table.

**The platform's centre of gravity has moved twice in eighteen months.** In 2025 the story was the rename and the agent framework; in October 2026 the edition press release leads with a Kafka-API-compatible diskless engine and the second bullet is a more structured way to build agents. Neither of those is a routing improvement. A broker vendor that spends its roadmap on a storage engine and an agent runtime is telling you where the growth is expected to come from, and it is not from the appliance.

**Only one of these products must be installed where the bank's data is.** The broker and (in self-managed estates, until Sovereign Home Cloud ships) Broker Manager run inside the bank. Portal, Insights, Mission Control, the agent runtime and the MCP server are cloud-side control and design planes. That split is the important thing in a regulated estate, and it is the thing Solace was explicitly addressing in 2026 with the "Sovereign Home Cloud" package - a Mission Control that runs on-premises, "with zero dependency on Solace infrastructure when that's what your environment requires", including air-gapped environments (solace.com/blog/sovereign-home-cloud, read 2026-12-25).

---

## 4. The Core Model: Topics, Queues and Message VPNs

If the thesis is that Solace routes rather than stores, this is the section where the routing is actually specified. Everything below is from docs.solace.com as read on 2026-12-25, and it is more specific than the marketing copy - which is why it is worth reading before designing a topic hierarchy.

### Topics: hierarchy, wildcards, and the rules that bite

- A topic is a NULL-terminated UTF-8 string of levels separated by `/`, in the form `a/b/c`.
- **Maximum 128 levels; maximum 250 bytes** for the string excluding the terminator.
- **Case-sensitive.** `animals/domestic/cats` is not `Animals/Domestic/Cats`.
- In **subscriptions**: `/` separates levels, `*` matches exactly one level, `>` matches multiple levels **and is only a wildcard when used at the last level**, and a leading `!` in a queue subscription declares a subscription exception.
- In **publishing topics**: `/` separates levels, and `*`, `>` and a leading `!` are **literal characters** - the documentation says do not use them when creating topics.
- Empty levels (`/a/b`, `a//b`) are permitted for MQTT compatibility, with client-API-specific restrictions on subscribing to them.
- Reserved topics exist and are real: the broker auto-creates a `#P2P/` subscription per client for request/reply addressing, and `_P2P` is the MQTT-safe spelling of the same thing. Queue routing, message promotion/demotion and disaster recovery are also driven through reserved topics.

The design consequence is that the topic hierarchy is the routing table. A well-built hierarchy (`cymbal/trades/equity/sg/executed/...`) lets a consumer subscribe to a subtree instead of enumerating destinations, which is precisely the property a log lacks: in Kafka the unit a consumer subscribes to is a topic (a set of named partitions), not a pattern over a namespace. That is the whole argument for routing in one sentence, and it is a real one - but see Section 14 for the counter, which is that IBM MQ's topic trees have done exactly this with `/`, `#` and `+` since MQ 7 (IBM Docs, Topic-based wildcard scheme, read 2026-12-25).

### Direct versus Guaranteed: the two contracts

| Property | **Direct** | **Guaranteed** |
|---|---|---|
| Retention for an offline client | None - "messages are not retained for a client when that client is not connected" | Retained "until they are consumed by a client" |
| Loss under congestion or failure | "Messages can be discarded when congestion or system failures are encountered" | "Messages can't be lost once they are acknowledged by the event broker" |
| Acknowledgement | None | Acknowledged on delivery; producer is acked once stored |
| Where the subscription lives | On the consuming client | On an **endpoint** (queue or topic endpoint) |
| Intended use | "High-rate or very low-latency message messaging applications that can tolerate occasional message loss" | Applications that "require persistent storage of the messages they send or intend to receive" |

(docs.solace.com, Event Messaging Overview, read 2026-12-25.)

There is a third state people confuse with these two. **Persistence** is a property of a message; **durability** is a property of an endpoint. A message published with `Persistent` delivery mode is written to non-volatile storage even if no durable endpoint has subscribed; a message published `Direct` is stored *only if* a queue or durable topic endpoint matches its topic. A durable queue "exists until removed by an administrative action" and accumulates while consumers are offline; a temporary queue "lasts only as long as the client's session is connected". Getting this backwards is the most common way a design produces silent loss: a publisher sending "Direct" to a topic whose consumers have not yet bound their queues will see those messages delivered to nobody and stored nowhere.

Mapping the open protocols onto these two contracts is documented and lossy in specific places (Section 5): MQTT QoS 0 maps to Direct, QoS 1 and 2 both map to Persistent; AMQP is documented as processing "only persistent messages" today.

### Queues: four decisions inside one object

A queue is not a single thing. It is four independent choices, and the combinations determine both scale and ordering:

| Decision | Options | What it buys | What it costs |
|---|---|---|---|
| **Durability** | Durable vs temporary | Durable accumulates while the consumer is offline | Storage; queues live until administratively deleted |
| **Access type** | **Exclusive** vs **non-exclusive** | Exclusive = one active consumer at a time, broker elects a new one "randomly selected from the waiting pool" on disconnect; this is the documented way to preserve order ("commonly used when all messages in a queue must be processed in order"). Non-exclusive = competing consumers, round-robin, order not preserved | Exclusive caps you at one active consumer; non-exclusive gives up ordering |
| **Ordering with scale** | **Partitioned queue** | "Partitioned queues use a partition key to split ingress events into partitions. All events within a partition are always delivered to the same consumer" - order per key with parallel consumers | Partitioned queues are capped per service class (50 for the small classes, 1,000 for the largest) |
| **Endpoint type** | Queue vs **topic endpoint** | Topic endpoint attracts messages for a single topic; "should be used only with JMS applications"; queues are "significantly more flexible" and recommended | Topic endpoints are a narrower tool left over from JMS |

(docs.solace.com, Event Messaging Overview and Topic Endpoints and Queues, read 2026-12-25.)

This is where the record-versus-message framing pays. Kafka's ordering guarantee is structural: N partitions, one consumer per partition per group, order per partition, always. Solace's ordering is a **configuration choice per queue** - you can have total order with one consumer, partition order with many, or no order with competing consumers, and the broker will not stop you from choosing badly. That is more expressive and more dangerous. A settlement queue that was accidentally created non-exclusive will interleave messages and nothing in the broker will complain.

### Replay: a convenience with three limits

Solace does have replay, and the documentation is precise about what it is:

- "Message replay allows an event broker to resend messages to new or existing clients that request them, hours or even days after those messages were first received"; replay can be performed on a queue or topic endpoint.
- "If you enable message replay, event brokers store Guaranteed messages in a replay log. These messages are kept until the log is full, after which the oldest messages are removed to free-up space for new messages."
- Which topics go into the replay log is configurable by topic filter (wildcards and exceptions included) from 10.0.0 - a genuine improvement, and one an operator should use, because an unfiltered replay log fills with noise.
- **"Message replay is not supported with replication."** The DR documentation states: "Messages written to the replay log on the active site may not be written to the replay log at the standby site."

(docs.solace.com, Topic Endpoints and Queues; Data Center Replication Overview; community.solace.com release note on configurable replay topics. Read 2026-12-25.)

That last limit is the single most consequential fact in this guide for anyone planning recovery, and Section 15 builds a worked example on it. A replay log is not a replicated log. If the recovery plan says "we will replay from the broker at the DR site", the plan has a hole in it that the broker's documentation says out loud.

### Message VPNs and the addressing rules around them

Connection requires a Message VPN name; if none is supplied the `default` VPN is used, which always exists and cannot be deleted. "Clients in different Message VPNs can subscribe to identical topics... However, only clients connected to the same Message VPN as a particular publisher receive messages from that publisher." A connection "can't change its assigned Message VPN once it has been established". Cross-VPN movement requires a **VPN bridge**, which is unidirectional or bidirectional and configures the topic subscriptions that cross - the static alternative to DMR (Section 6).

Note the asymmetry that trips up cloud deployments: **software and appliance brokers have many Message VPNs; a Solace Cloud event broker service has exactly one** customer-configurable VPN. The vendor's answer to "how do I isolate tenants in the cloud" is "create another event broker service", which means the isolation unit is a licensed broker, not a namespace (Section 8).

---

## 5. Protocols and Interoperability: One Publish, Many Consumers

The claim that sells Solace into a heterogeneous bank estate is protocol interoperability, and it is largely true - with a specific technical meaning that is worth stating exactly, because it is not "any protocol can talk to any other at full fidelity".

### What the broker accepts

Documented as supported on an event broker service: **SMF** (Solace's own protocol, over TCP or WebSocket, with Solace client libraries for C, .NET, Java, JCSMP, Java RTO, Go, JavaScript, Node.js and Python, plus Spring Boot JMS/Java and Spring Cloud Stream), **JMS 1.1**, **AMQP 1.0**, **MQTT 3.1.1 and 5.0**, and **REST** over HTTP; Web Transport is the WebSocket variant of SMF (docs.solace.com, Messaging Components and Application Interactions; Client Application Connectivity and Security, read 2026-12-25).

Default ports on a Solace Cloud event broker service, from the connectivity documentation: 443 secured web transport, 5671 secured AMQP, 8443 secured MQTT over WebSocket, 8883 secured MQTT, 9443 secured REST, 55443 secured SMF; plaintext ports (80, 1883, 5672, 8000, 9000, 55003, 55555) are not enabled by default. Protocols, ports and APIs are configurable per service - which is the first thing to lock down in a regulated estate.

### What "interoperability" actually means

The mechanism is translation, and the documentation says so plainly: "The Solace event broker translates all messages from a protocol-specific message to SMF messages when it receives them. The event broker then translates the messages back from SMF messages to a protocol-specific message when it sends them to an application" (docs.solace.com, Protocol Metadata and Payload Encoding Interactions, read 2026-12-25).

So the honest description of protocol interop in Solace is: **one publish, many consumer protocols, through a hub format, with documented and asymmetric field loss.** The load-bearing details:

- **Payload interpretation is per-protocol and rule-based.** AMQP text vs binary is decided by `amqp-value` type, a JMS message-type annotation, or `content-type` matching `text/*`, `application/json`, `application/xml` and friends. MQTT 5.0 uses the Payload Format Indicator or Content Type. REST uses the `Content-Type` header; with no `Content-Type`, an unknown one, or a non-identity `Content-Encoding`, the payload is treated as unstructured bytes.
- **Some SMF semantics are simply not expressible in AMQP.** The documentation lists fields an AMQP publisher cannot set: *Deliver to One*, *DMQ Eligible*, *Eliding Eligible*, *Response Message*, *Sender ID*, *Sequence Number*; and fields an AMQP client cannot read back: *Discard Indication*, *Replication Group Message ID*, *Response Message*, *Sender ID*, *Sequence Number* (`first-acquirer` "is not implemented and is always false").
- **AMQP is documented as persistent-only**: "Currently, the Solace AMQP solution processes only persistent messages."
- **MQTT has no concept of a Message VPN**, so "for each unique message VPN created a new listen port needs to be assigned for each variant of MQTT traffic" - a real operational tax on multi-VPN brokers.
- **REST is not pipelined**: "each must carry the required authentication header and are individually authenticated", unlike a messaging connection authenticated once. REST egress uses REST Delivery Points (RDPs), capped per service class (200 to 1,500, depending on class).
- **JMS has no programmatic topic-to-queue mapping**, so the documentation recommends topic endpoints for JMS applications.

That list is the difference between a brochure and an architecture review. Interop is real - a JMS consumer and an MQTT consumer and a REST consumer can all see one publish - but the *rich* semantics (deliver-to-one, DMQ eligibility, eliding, message-ID, sequence number, replication group ID) live in SMF, and the open protocols see a subset. The bank that standardises on SMF gets the full feature set and the proprietary wire format; the bank that standardises on AMQP gets portability and a smaller feature set.

### Kafka, as a protocol Solace speaks

Kafka is not a native listen-port protocol on the broker; it is handled by **Kafka bridging**, which is built into the broker ("no external Kafka Connect infrastructure is required"). A **Kafka Receiver** takes records from Kafka topics, converts them to SMF messages and publishes them to broker topics, using a substitution expression to build an SMF topic from the Kafka topic name (the documented example converts `a.b.c` to `a/b/c`). A **Kafka Sender** takes messages from named queues and publishes them to Kafka. Three details matter: the target Kafka topic is "a single fixed value per queue binding"; partition choice is Random, Explicit or Consistent; and **Kafka bridging is "only supported on software event brokers, and not appliance event brokers"** (docs.solace.com, Kafka Bridging, read 2026-12-25). Service-class limits cap the bridge profile: Small is 10 Kafka bridges and 300 connections; Medium is 50 bridges and 2,000 connections.

### The mainframe is the real test

Nothing in the Solace protocol list is a mainframe protocol. There is no documented native CICS or IMS interface; the path is products: **Micro-Integration for IBM MQ**, **Micro-Integration for TIBCO EMS**, **Micro-Integration for JMS**, **Micro-Integration for Oracle AQ** (docs.solace.com, Name Changes for Solace Products; solace.com Fall 2026 edition page, read 2026-12-25). In practice a mainframe consumer is reached one of three ways: the mainframe is already an MQ client and a micro-integration bridges MQ to the mesh; the mainframe talks JMS through a gateway; or the mainframe is exposed as a REST or file-based endpoint. The first is the one banks actually have.

The important thing about that path is that it is a **bridge with two wildcard dialects**. IBM MQ topic trees use `/` with `#` for multi-level (which "can represent zero or more levels") and `+` for single-level (IBM Docs, Topic-based wildcard scheme, read 2026-12-25). Solace uses `/` with `>` for multi-level, valid only at the last level, and `*` for single-level. Semantics differ at the edges - MQ's `#` can match zero levels, Solace's `>` cannot appear mid-topic. So "the mainframe speaks something else" is not solved by buying a broker; it is solved by buying a broker plus a connector plus a topic-mapping exercise, and the mapping needs an owner. Section 15 shows the mapping going wrong in a specific, plausible way.

---

## 6. The Event Mesh: Dynamic Message Routing

An event mesh, in Solace's own definition, is "a network of event brokers and event broker services (or nodes) that routes events between applications, no matter where those applications are connected or deployed", and **Dynamic Message Routing (DMR)** "is a mechanism that allows connected nodes to automatically determine how to forward event messages" (docs.solace.com, Dynamic Message Routing, read 2026-12-25). The vendor launched the term on 29 November 2018 with a definition that is still the one in use: "An event mesh is an architectural layer that reliably routes events between applications and devices, regardless of where they're deployed, using any API, exchange pattern or communications protocol" (press release, 2018-11-29, attributed to Denis King, then COO).

### How brokers actually connect

DMR has a deliberately small set of moving parts, and understanding them is what makes the cost of a mesh legible.

**Links.** An administrator establishes a relationship between nodes; after that "the nodes dynamically discover how to route messages". Within a **cluster**, every node has a connection to every other node - these are **internal links**, and "collectively, we refer to this as a 'full mesh' of links". Between clusters, the connection is an **external link**, and it terminates on a **gateway node** in each cluster. Clusters need not be fully interconnected, and this is the sharpest constraint in the whole design: **"messages propagate only between directly connected clusters"** - if cluster A and cluster C have no external link, nothing passes between them, even both being linked to B.

**Subscription propagation.** Nodes advertise the subscriptions their clients need to their neighbours; gateway nodes aggregate the whole cluster's subscription set before advertising it; "No manual intervention is required to keep subscription information current". Within a cluster, "each node advertises the subscriptions it needs to its directly connected neighboring nodes... The receiving nodes don't further propagate those subscriptions" - because every node is connected to every other, the result is "a complete, non-duplicated set of subscription information for the entire cluster". Subscriptions learned from other nodes are **not persisted** by the receiving node (only its own Guaranteed subscriptions are), but both members of an HA pair learn them, so a failover does not lose the routing map.

**Data flow.** "Data flows only from the publisher-connected node to the consumer-connected node; messages do not flow through intermediary nodes." Client subscriptions are summarised before sharing, so three clients with the same subscription produce one propagated subscription. "Only one copy of each event message goes across the internal link, to be fanned out on the destination node." The vendor's stated benefit is bandwidth: "a node receives an event only when an application connected to it has a matching subscription, and events cross between sites only once no matter how many consumers subscribe."

That is a genuinely different routing model from a mirror. In a Kafka mirror, the second cluster has its own topics and offsets and every consumer subscribes again; the mirror copies bytes by topic name, and fan-out is re-done on the far side by whoever is there. In a Solace mesh there is **one logical subscription namespace**: an application subscribes once, wherever it is, and "client applications don't have to know about other sites in the network or take any special action". That is the property a bank with a trading floor in Singapore and a data centre in Tokyo is actually buying. Whether it is worth the broker count is the rest of this section.

### What a mesh costs in brokers, links and limits

| Cost item | Evidence | Implication |
|---|---|---|
| **3 brokers per HA site** | An HA redundancy group is "three event broker instances: two acting as active-standby messaging nodes and a third acting as a monitoring node" (docs.solace.com, High Availability for Software Event Brokers) | A mesh of N sites, each HA, is 3N brokers before any horizontal scaling |
| **O(N²) internal links per cluster** | "Every node in an internal DMR cluster exchanges subscriptions with every other node"; each node "has a connection to every other node" | A 10-node cluster is 45 bidirectional relationships to provision, monitor and firewall |
| **Full-mesh validation between clusters** | Cloud: "You can add a maximum of **15** event broker services to an event mesh" (docs.solace.com, Creating an Event Mesh) | The mesh has a documented ceiling; beyond it you tier the mesh, which Section 6's "only directly connected clusters" rule makes consequential |
| **Remote subscriptions consume your licence limits** | Service-class limits include a separate column for "Unique Local and Remote Topic Subscriptions" - 500,000 at the small end, 5,000,000 at the large end, with the footnote "Remote subscriptions are those that the local node learns from the event mesh" | A mesh multiplies subscription consumption. A wide wildcard at one site is charged to every site it is advertised to |
| **The mesh's own plumbing is charged to the limits** | "Event broker services utilize a varying number of internal topic subscriptions, clients, queues, and connections based on the configuration of these features: Config-Sync, Clusters and event mesh (DMR), Disaster Recovery (DR) using Replication, VPN Bridges... These internally created topic subscriptions, clients, queues, and connections draw from the posted limit numbers" (docs.solace.com, Service Class Options) | Enabling a mesh eats connections and subscriptions you thought you had bought for applications |
| **Every broker is a version to upgrade** | Version matrix: 10.26.0 LTS (June 2026) with bi-weekly rolling releases 10.26.1 through 10.26.12 (July-December 2026) (docs.solace.com, Event Broker Features and Releases) | N brokers is N upgrade events; the mesh's health depends on the version skew being managed |

Two operational traps in the same area, both documented in 2026 and both worth a change-management control:

- **DMR is disabled by default on new Solace Cloud services** from LTS maintenance version 10.26.0.9000-18 and rolling version 10.26.8.13158-17. "Only event broker services with DMR enabled appear in the service picker when you are adding services to an event mesh" - so a newly created service simply cannot be added to a mesh until someone flips the switch (docs.solace.com, Solace Cloud Releases and Creating an Event Mesh, read 2026-12-25).
- **DMR and VPN bridges both exist and can collide.** The documentation recommends not configuring VPN bridge links and DMR links between the same brokers "because this configuration causes duplicate message delivery". DMR is also mutually exclusive with the older **Multi-Node Routing** (MNR). And DMR and VPN bridges solve different problems: "When you want to strictly control which events go over a link between event brokers, use VPN bridges. When you want to build a large event mesh with minimal configuration effort... we recommend DMR."

The last of those was improved in late 2026: **DMR Export Filters** (10.26.9, October 2026; WebUI in 10.26.10, November 2026) let an operator allow or exclude subscription patterns advertised across external links, "to enforce cross-region and data-residency policies where clusters connect". Before that, "by default, every subscription in a Message VPN is advertised to other clusters" - which in a bank means a regional broker's wildcard can and does leak into another region's routing table unless you filter it. This is exactly the sort of control that gets found during a data-residency review rather than at design time.

### Mesh versus one cluster versus a Kafka mirror

| Option | What it gives | What it costs |
|---|---|---|
| **One HA cluster, one site** | Horizontal scale by adding nodes; a single subscription namespace; no WAN in the path | Single-site. DR is a separate manual replication design (Section 7) |
| **Event mesh (DMR)** | One logical subscription namespace across sites and clouds; publisher location invisible to subscribers; one copy of an event per link regardless of fan-out | 3 brokers per HA site, N² links, subscription leakage unless filtered, 15-service mesh ceiling in cloud, a mesh topology that must be documented and upgraded together |
| **Kafka MirrorMaker / Cluster Linking** | Byte-level replication to a second cluster; DR by promotion; consumers re-subscribe on the far side | Copy semantics: the remote cluster is a replica, not a single logical namespace; no pattern-addressed routing across sites; active-active is a design exercise per topic; but it needs no extra product tier |

The honest summary: **a mesh buys a single routing domain and pays for it in brokers, links and subscription capacity.** It does not buy storage, ordering or replay semantics that a log already has. And a mesh is not a DR plan - the documentation is explicit that DMR and replication are separate mechanisms that must both be configured, and that replication inside a DMR network needs Config-Sync per broker.

---

## 7. High Availability and Disaster Recovery

Solace separates the two things Kafka conflates into one replication factor, and the separation is the source of both its strength (a site failure is a different problem from a broker failure) and its operational cost (they are two configurations, with different failure modes, and only one of them is automatic).

### Within a site: an HA group of three

An HA redundancy group is **three event broker instances**: a primary messaging node, a backup messaging node, and a **monitoring node** that "acts as a tie-breaker and prevent[s] split-brain scenarios". All three communicate over static IP interfaces, by default ports **8300, 8301 and 8302**, and share a pre-shared key. Clients connect only to the active node. Guaranteed messages and messaging state are propagated from active to standby over the IP network. The documented failover sequence: backup takes over messaging activity; the failed primary returns, resynchronises to match the active backup, and then becomes standby again.

The quorum rule is worth reading twice, because it is the part that surprises people: "for an event broker to take (or keep) activity and provide service, it must be able to communicate with at least one other node in the group - either the mate event broker and/or the monitoring node". A network partition that isolates the active node from both its mate and the monitor makes the active node **give up activity**. That is correct behaviour, and it means the HA design has a network requirement that a naive two-node active/standby pair does not: three static addresses that can reach each other.

In Solace Cloud the same model is deployed by default for everything except the Standalone service classes, with pods spread across three availability zones - primary in one AZ, backup in a second, monitoring in a third - "fronted by a network load balancer that routes traffic to and from the active event broker" (docs.solace.com, High Availability in Solace Cloud, read 2026-12-25).

### What the client sees, in the vendor's numbers

From the same Solace Cloud HA page: "A brief interruption of **less than one minute** occurs during the HA activity failover. In comparison, outages of **15-30 minutes** occur for Enterprise-100 Standalone and standalone event broker services because they do not have an HA redundancy group."

And from the service level agreement (solace.com/legal/msa/cloud/sla, last revised 10 November 2025, read 2026-12-25):

| Component | Configuration | Commitment |
|---|---|---|
| Event Broker Services | High Availability | 99.95% or higher |
| Event Broker Services | Single Node | 99.5% or higher |
| Solace Cloud (Console, Event Portal, Insights and Mission Control) | - | 99.95% or higher |

with service credits of 5% (98.0-99.949% for HA; 98.0-99.49% for single node) and 15% (under 98%), and **exclusion (a): "immaterial outages of sixty (60) seconds or less in connection with a high availability switchover of Event Brokers"**. So the vendor's own customer-facing marketing page advertises "99.99% uptime" (solace.com/products/platform/cloud, read 2026-12-25) while the contractual commitment is 99.95%, and the one-minute switchover that the docs describe is explicitly outside the commitment. Those are not contradictory in a legal sense - the SLA defines the promise, the marketing page states an aspiration - but any architect who has quoted "99.99%" into a design document has quoted something Solace will not sign.

The other exclusions matter more than the credit table: acts of God, customer-side internet/equipment/software, and use "not materially conforming to the requirements described in the Documentation". In a broker estate, the last one is the one that bites, because "did you set the HA pre-shared key in all three nodes" is a documentation-conformance question.

### Across sites: replication, which is manual

DR is a different mechanism, with a different guarantee, and the documentation is refreshingly blunt about the limits.

- **Replication** propagates *guaranteed* messages from a Message VPN in an `active` replication state at one data centre to a matching Message VPN in `standby` at another. **Config-Sync must be enabled** for each broker in a replicated site (it synchronises the configuration parameters that must match).
- Transaction semantics propagate: "if the messages are part of a local or XA transaction, the transaction is propagated to the standby site and the transaction semantics are respected".
- The typical model is "a pair of replication sites located some distance apart (perhaps 50 or 100 miles)", with an HA pair at the primary and "a single event broker or an HA pair" at the standby.
- **Failover is not automatic**: "the failover is a co-ordinated operation that must be performed by network administrators. It does not happen automatically." Once the primary is restored, service can be failed back.
- **Replication is not a replacement for HA**, and HA is not a replacement for replication: "Event broker redundancy provides automatic protection against a single event broker failure. Replication protects against more catastrophic events in the data center and requires manual intervention."
- **The replay log is not replicated**: "Message replay is not supported with replication. Messages written to the replay log on the active site may not be written to the replay log at the standby site."
- Two subtle hazards: a bi-directional VPN bridge in a replicated VPN whose two ends subscribe to the same (or overlapping wildcard) topics can, after a replication failover, send messages back over the bridge and duplicate them at the origin; and a Kafka receiver in a replicated VPN must have an explicit consumer group ID configured.

(docs.solace.com, Data Center Replication for Disaster Recovery, read 2026-12-25.)

**The broker arithmetic that follows** is worth doing explicitly, because it is not in any vendor table. Following the documented "typical" model literally: primary site is an HA pair plus monitor = 3 brokers; standby site is "a single event broker or an HA pair" = 1 to 3 brokers. So a two-site, DR-protected, locally-HA deployment is **4 to 6 broker instances per replication group** before any event mesh nodes, any scale-out cluster, or any additional region. Add a mesh of three regions and you are managing a dozen or more broker nodes, each with a version, a certificate, a pre-shared key and a replication state. That number - not the licence cost - is the first thing a bank's platform team should price.

Cross-reference: the availability argument about why a per-tenant figure must be a per-tenant figure is [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) Section 7, and this guide does not re-argue it. Queue-manager-level recovery mechanics for the MQ tier are [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md). What belongs here is the specific gap in *this* product: a replay-based recovery plan that assumes the replay log follows the messages to the standby site is documented as unsafe.

---

## 8. Multi-Tenancy: What a Message VPN Isolates

A Message VPN "allows for the segregation of topic space and clients" and groups clients "such that messages published within a particular group are only visible to that group's clients". Within a VPN you get: its own client usernames and authentication, its own ACL profiles, its own bridges, its own replication settings, its own maximum connections, its own replay-log configuration, and its own protocol services (SMF, Web Transport, MQTT, REST, AMQP). Each connection belongs to exactly one VPN, the VPN is chosen at login, and the client "can't change its assigned Message VPN once it has been established". A VPN alias can be configured to collapse multiple VPNs into one "without needing to change your existing application code".

That is a real, well-specified isolation boundary. The question the availability guide teaches is the right one to ask of it, and the answer is not flattering: **a Message VPN is a data-plane isolation boundary, not a failure domain.**

| What a VPN isolates | What it does not isolate |
|---|---|
| Topic space and message visibility | CPU, memory, network and the **message spool** of the broker - all VPNs share them |
| Client authentication, ACLs, permissions | The broker process: a crash, an upgrade or a restart hits every VPN at once |
| VPN bridges, replication state, replay-log configuration | The management plane: a global read-write administrator sees every VPN |
| Per-VPN max connections and connection-level limits | The routing fabric: DMR is configured per VPN but the links, the gateway node and the HA group are the broker's |
| Per-VPN event generation and syslog scope (one VPN can be the Management Message VPN) | The port plan: MQTT "has no concept of a message VPN", so each VPN needs its own listen port per transport variant; AMQP likewise needs a port per VPN per transport |

(docs.solace.com, Message VPNs; Configuring Message VPNs Using the CLI; Messaging Components and Application Interactions. Read 2026-12-25.)

Three consequences that decide how a bank actually splits tenants:

**The VPN count is small.** The software edition comparison table states **one user-configured Message VPN on Standard Edition and five on Enterprise Edition** (docs.solace.com, Solace Software Event Brokers, read 2026-12-25). A Solace Cloud event broker service has **exactly one** customer-configurable VPN (plus `default`, which is disabled and unusable, and the internal `#cluster` and `#config-sync` VPNs). If a design assumed "one VPN per application team, hundreds of VPNs on one broker", the documentation says five on the software edition - and the appliance's count "depends on the type of Solace event broker used", with a hint that a 3560 with high-performance NABs and ADBs "may support even more" Message VPNs, without a number. Ask the vendor in writing; do not design against a number from a blog.

**In the cloud, the tenant unit is a broker.** "Event broker services are deployed on customer-dedicated software event brokers. This means that your event broker services are completely separated and isolated from other event broker services" (docs.solace.com, Service Class Options). Solace Cloud's multi-tenancy answer is therefore the silo model with no pool option: every tenant gets dedicated brokers with its own HA group of three and its own price. That is the strongest isolation on offer and the least efficient. The VPN, the namespace-level construct, is nearly vestigial in the cloud product - one per service.

**The mesh itself consumes the isolated budget.** Because Config-Sync, DMR, replication and VPN bridges create internal subscriptions, clients, queues and connections that "draw from the posted limit numbers", a tenant that joins a mesh has less capacity left for applications than the table suggests. On an Enterprise 1K service with nine internal connections consumed by features, "your event broker service would have another 991 connections available" - the vendor's own example. Capacity planning that ignores the platform's own consumption is how a well-provisioned estate runs out at the worst moment.

The right way to say it: a Message VPN makes one broker behave like several brokers for *messages*, and it does nothing at all about one broker being one failure domain for *everything on it*. That is the same conclusion the availability guide reaches about pools in general, applied to a product that also sells the silo answer at broker granularity.

---

## 9. Operations: What the On-Call Engineer Owns

### Configuration surfaces, and which one is authoritative

Five ways to configure the same object, which is both a strength and a drift risk:

1. **CLI** - a hierarchical command shell (`configure`, `create message-vpn <name>`, `redundancy`, `group`, `create node`), documented with full command trees.
2. **SEMP** - the Solace Element Management Protocol, a REST management API (SEMPv2), and a legacy "SEMP over message bus" mode that can be enabled per VPN to give clients "a limited subset of the event broker management commands for that message VPN".
3. **Broker Manager** - the per-broker web GUI (queues, clients, subscriptions, VPN settings, monitoring, DMR export filters from 10.26.10).
4. **Mission Control** - Cluster Manager (lifecycle) and Mesh Manager (mesh build); for Solace Cloud today, and for self-managed estates as **Sovereign Home Cloud**, which in 2026 also replaces **SolAdmin** - a product the vendor now describes as "in maintenance mode" (solace.com/blog/sovereign-home-cloud, read 2026-12-25).
5. **Event Portal push** - designs in Portal generate broker artefacts (subscriptions, ACLs, queues) and push them to environments, with CI/CD integration; plus a **Broker MCP Server** (29 read-only tools, 18 opt-in write tools) for AI assistants, new in Fall 2026.

An estate that lets all five write without a declarative source of truth will drift. The vendor's answer to drift is Event Portal's audit ("automatically audit runtime environments to ensure deployed configurations remain aligned with design intent") and Mission Control's change log ("every change is logged and exportable"). Both are cloud-side features; a bank that keeps Mission Control on-premises gets the export, but the audit-as-a-control still needs an owner.

### Upgrades: a cadence change that changes your calendar

Since **10.25.0 (June 2025)** Solace runs long-term support (LTS) releases plus **bi-weekly rolling releases**. The documented record: 10.25.0 LTS (June 2025); 10.26.0 LTS (June 2026), with rolling releases 10.26.1 through 10.26.12 dated July, August, September, October, November and December 2026 (docs.solace.com, Event Broker Features and Releases, read 2026-12-25). Support windows per release are published separately at solace.com/support/support-dates-for-release-versions (referenced from the same page; individual end-of-support dates were not verified in this pass).

The bi-weekly cadence is good for security patching and bad for a change board: a bank cannot take twelve rolling releases a year through a monthly CAB. The practical pattern - not a vendor recommendation, but the one the documentation's shape implies - is LTS plus maintenance patches, with rolling features only where an LTS has no backport.

**Deprecations already in the record** (same page, read 2026-12-25), which are the migration items that get missed:

- Cut-through persistence (CTP) deprecated with removal from 31 May 2022.
- The original MQTT OAuth Providers implementation deprecated, removal 15 September 2024 (replacement: OAuth profiles).
- Machine image packages for VMware, Hyper-V, KVM, OpenStack **no longer distributed as of 15 June 2024**; AWS AMI packages **as of 24 June 2025** - both to be replaced by the container. An estate built on VMs from images has a migration with a date on it.
- Solace Messaging API for OpenMAMA: builds stop October 2025.
- C API: Solaris builds deprecated (June 2026 removal); AIX/Linux PowerPC and iOS builds stop October 2026; Intel macOS builds stop February 2027.

### Capacity planning: the numbers an operator actually needs

| Parameter | Documented value | Source |
|---|---|---|
| Fresh installation connections | 100 by default; set `max-connections` to scale; Standard max 1,000, Enterprise max 200,000 | docs.solace.com, Using System Scaling Parameters |
| Storage IOPS baseline | **300 IOPS** for a 1K-connection broker; **10,000 IOPS** for a 100K broker | docs.solace.com, Deploying Solace Software Event Brokers in a Production Environment |
| Max guaranteed message size | 10 MB (100-connection class), 30 MB above | docs.solace.com, Service Class Options / System Scaling Parameters |
| Max queue messages | 240 million (Standard, and the small cloud classes) to **3 billion** (Enterprise, large classes) | same |
| Message spool | 800 GB Standard / 6 TB Enterprise; 25 GB (Enterprise-100 Standalone) to 1,000 GB (Enterprise 100K) in cloud | docs.solace.com, Solace Software Event Brokers; Service Class Options |
| Partitioned queues | 50 per service on the small classes, 500-1,000 on the large | docs.solace.com, Service Class Options |
| Kafka bridges | Small profile 10 bridges / 300 connections; Medium 50 / 2,000 | same |
| Queue messages vs connection scaling | From 10.8.1, a new broker with `max-connections` 100 defaults to 100 million queue messages; 1K or higher defaults to 240 million | docs.solace.com, Using System Scaling Parameters |

Two of those are the ones that cause incidents. The default is 100 connections, and a broker started with defaults will reject the 101st client - the documentation also notes that setting `max-connections` above the edition's maximum makes the broker **fail to start**, which is a self-inflicted outage with a clear error message. And queue capacity is expressed in *messages*, not bytes, so a queue of 10 MB messages at the 240-million limit is a 2.4 TB problem on a 800 GB spool - the spool, not the message count, will fill first.

### Observability

**Solace Insights** is the first-party answer: account-level and service-level dashboards in the Cloud Console, monitors and dashboards distributed as "Solace Insights Monitors for Datadog", and log/metric retention of **30 days, 90 days on request** (docs.solace.com, Insights Overview, read 2026-12-25). The backend is Datadog - a third-party dependency to note in a vendor-risk review. **Distributed tracing** is broker-native and OpenTelemetry-based, with receive spans (broker ingress) and egress spans added in the 10.10/10.26 lines, plus context propagation so a trace survives the hop through the broker. **Threshold crossing alerts** exist for broker conditions and, from 10.26.5, for appliance ADB ingress rates. **System events** are raised for cluster and link conditions - names in the 10.26.10 release notes include `SYSTEM_CLUSTERING_CLUSTER_DOWN`, `SYSTEM_CLUSTERING_TOPOLOGY_PROBLEM`, `VPN_BRIDGING_LINK_DOWN`, with new `..._FAILED` events raised when the condition persists more than three minutes, and 10.26.10 also added DMR export filters to the Broker Manager UI.

The gap those features share: they observe the broker. They do not tell you that a consumer is slow in a way that matters, because in a Direct-messaging path there is nothing retained to be slow *at*. Observability of a routing system is observability of delivery attempts, not of a backlog - which is a different mental model from consumer lag in Kafka, and the on-call runbook has to be written for the first model.

### The 03:00 inventory

What an on-call engineer actually gets woken for, from the documented mechanics:

- **HA failover that did not complete**: the active node gave up activity because it lost contact with both mate and monitor; nobody is active until the group reforms. Diagnosis is the three static IPs and ports 8300-8302, not the messaging layer.
- **Spool full or queue at max messages**: publishes are refused for the matching queues. The fix is a consumer or a threshold change, and the risk is that the queue at the limit is not the one that looks busy.
- **Replication queue full**: DR replication falling behind; the documented page "Replication Queue Full" exists precisely because it happens. On-call must know whether to accept RPO drift or to fail over.
- **A mesh link down**: subscriptions stop propagating, so a consumer at site B silently stops receiving what site A publishes - no error at the publisher, because Direct and Guaranteed both route by subscription. `VPN_BRIDGING_LINK_DOWN` / `SYSTEM_CLUSTERING_CLUSTER_DOWN` are the events; the new `..._FAILED` events after three minutes exist because "down" and "failed" needed different urgency.
- **Dead message queue growth**: a consumer that repeatedly nacks or exceeds its redelivery limit moves messages to the DMQ. The queue is a to-do list, and in a bank the number in it is the incident.
- **Certificate rotation**: DMR and replication links use client certificates; from 10.26.2 certificates can auto-synchronise across HA pairs and replication sites, but "by default, both scopes are disabled after an upgrade and enabled on new installations". An upgrade can therefore silently turn off the mechanism you believed was keeping the DR link's certs identical.
- **A new service that will not join the mesh**: DMR disabled by default on new services since 10.26.0.9000-18. It will not appear in the picker, and there is no error, because from the console's point of view it was never a candidate.

That last one is the canonical Solace operational failure: **a routing system fails silently by not routing.** Nothing loses a message; some destination simply never becomes a destination. A team whose mental model came from a log will look for an error and find none.

---

## 10. Banking Use: What Is Documented

The repository already asserts that Solace is in the banking backbone, twice, in passing. Both claims are the guide's own, unsourced, and are quoted here as claims rather than as evidence:

- [capital_markets_architecture_guide.md](../banking/capital_markets_architecture_guide.md), line 513: "**The backbone** - a message bus / event broker (Kafka, IBM MQ, Solace, and the classic TIBCO EMS - the markets legacy favourite) with **exactly-once or at-least-once semantics understood per use case**". Again at line 530, listing a "Pub/sub backbone (Kafka/MQ/Solace)" for the post-trade event-driven control path.
- [financial_infrastructure_guide.md](../banking/financial_infrastructure_guide.md), line 607: "The settlement core is event-driven: payment messages, settlement instructions, margin calls, and confirmations flow through deterministic, low-latency messaging (often proprietary or ultra-low-latency middleware - Solace, Kafka at the analytics edge, exchange-style binary protocols)."

Those two lines are the repository's position: Solace is one of four names a capital-markets architect writes down. The question this section answers is narrower and harder - what is documented by anyone other than the guide?

### What the vendor publishes, and what that is worth

| Claim | Source | What it is |
|---|---|---|
| "RBC Capital Markets runs its global low-latency trading platform on Solace - connecting 25,000 applications across all of those sites in six regions", deploying Solace "in more than 50 financial centers around the world"; "400+ application teams" using it across "~30,000 application connections"; the page headline is "**118B market data updates a day, with no outages**"; the challenge is dated "around 2010" | solace.com customer story for RBC Capital Markets (read 2026-12-25) | Vendor-published case study. Detailed, quantified, not independently audited |
| RBC Capital Markets "demonstrated... the critical role of PubSub+ in its successful digital transformation" at Gartner Symposium | Solace press release, 2018-11-29 | Vendor-published, contemporaneous with the event-mesh launch |
| "Established enterprises such as SAP, Barclays and the Royal Bank of Canada" use Solace | Solace press release boilerplate, 2018-11-29 | Vendor-published, undated as to when each became a customer |
| "RBC Capital Markets, Bosch, Heineken, PSA Singapore, United Airlines, Schwarz Group, Unilever, **HDFC Bank**, and hundreds more enterprises rely on Solace" | solace.com/company (read 2026-12-25) | Vendor marketing page. HDFC Bank appears as a name in a list; no case study for it was located in this pass |

That is the honest state of the evidence: **one well-documented capital-markets deployment (RBC Capital Markets), one bank named in a marketing list (HDFC Bank), and two banks named in 2018 boilerplate (Barclays, Royal Bank of Canada).** No customer list is invented here, and no payment-scheme deployment - no RTGS, no card network, no SWIFT-adjacent use - was located at source in this pass. That absence is worth stating plainly, because the financial-infrastructure guide's line about "payment messages, settlement instructions, margin calls" is a plausible architectural pattern, not a documented Solace reference. If a bank is choosing on reference customers, the references it can actually read are capital-markets market-data and trading, not payments.

### Why the product's mental model is a market-data one

Two small pieces of evidence show where the design came from, better than any case study:

- The vendor's own documentation uses a market-data example for the thing it considers central. The Message VPN explainer's example: "all of the subscriber clients subscribe to the topic `quotes/equities/NA`" (docs.solace.com, Message VPNs, read 2026-12-25). A quote feed, split by asset class and region, fanned out to every desk that subscribed. That is the archetypal workload: **one publish, thousands of subscribers, hierarchical topic, wildcard subscription, and a latency budget measured in microseconds.**
- The appliance figures are fan-out figures. The documented appliance numbers are point-to-point and *with fan-out* pairs - 12M msg/s point-to-point against 30M with fan-out for Direct; 620K against 5.5M for Guaranteed (solace.com, Turnkey Hardware Appliance, read 2026-12-25). A product optimised for fan-out is a market-data product.

This matters for fit. A bank's **market-data distribution** and **pre-trade risk fan-out** are the workloads Solace was built for and has public references for. A bank's **payment instruction store**, **settlement state machine** or **regulatory reporting feed** are record-shaped workloads that landed in the same architectural conversation because a broker was already in the building. Section 13 is about telling those apart before the licence is signed, and Section 15 is about what happens when one event has to serve both.

---

## 11. The Comparison: Solace Against Kafka and Against IBM MQ

The sibling guide's gap is stated in Section 1: 903 lines on Kafka alternatives, zero mentions of Solace, and a taxonomy that Solace does not fit. This section fills that gap on the axes that decide, and it does not re-rank Redpanda, Pulsar, RabbitMQ, Kinesis, NATS, RocketMQ, Redis Streams or Google Pub/Sub - that is the sibling's territory.

### Solace versus Kafka, axis by axis

| Axis | **Solace** | **Kafka** | Which is first-class |
|---|---|---|---|
| **Retention and replay** | Message spool (800 GB Standard / 6 TB Enterprise; 25 GB-1 TB per cloud service class) plus a **replay log** that is "kept until the log is full, after which the oldest messages are removed"; replay per queue or topic endpoint; configurable topic filter from 10.0.0; **not supported with replication**; Guaranteed messages only | A partitioned commit log with retention by time or size per topic; the log *is* the storage contract; replay by resetting a consumer's offsets; replication is part of the same mechanism; tiered storage to object storage (Kafka 3.6, per the sibling guide) | **Kafka**, decisively. Solace's retention is a delivery aid; Kafka's is the product |
| **Ordering** | Per queue, configured: exclusive queue = total order with one active consumer; partitioned queue = order per partition key with parallel consumers; non-exclusive queue = round-robin, order explicitly not preserved | Per partition, structurally. Order is a property of the log, not of a consumer's configuration | Kafka, because it cannot be configured away. Solace is more expressive and easier to get wrong |
| **Routing and addressing** | Hierarchical topic with `*` (one level) and `>` (rest, last level only), evaluated by the broker; subscriptions propagate across a mesh, so the routing table is a live, network-wide object; subscription exceptions (`!`) | Flat topic names; a consumer group subscribes to topic names or a **regex over topic names**, resolved by the coordinator (KIP-848 moved this server-side, per the Kafka KIP); no level-aware wildcards, no wildcard in the middle of a name | **Solace**, for pattern-addressed delivery and for "subscribers I have not met yet"; Kafka, for "everything under this prefix" at name level |
| **Protocol interop** | SMF (native), JMS 1.1, AMQP 1.0, MQTT 3.1.1/5.0, REST, WebSocket; translation via SMF with documented field loss; Kafka via in-broker bridging | Native Kafka protocol; client libraries in every language; Kafka Connect and the connector ecosystem for everything else; no native AMQP/MQTT/REST heads on the broker | **Solace**, for one publish consumed by different protocols on one broker. Kafka's answer is a connector, which is a different thing |
| **Ops burden** | 3 brokers per HA site; 4-6 per DR pair; bi-weekly rolling releases plus LTS; a routing fabric whose failure mode is silence; VPN/port plan; cert and pre-shared-key hygiene | A cluster of brokers plus KRaft controllers (ZooKeeper removed in 4.0, per the sibling guide); rebalancing and partition management; a much larger operator population and tooling market | Depends entirely on the team. Kafka's burden is larger in the abstract and smaller in practice because more people have carried it |
| **Licensing metric** | Connections (and, in cloud, service class by connection count), plus PCUs and product tiers | Open source; commercial distributions priced variously by Confluent and the cloud providers | Kafka has no floor; Solace's floor is a licence, and the floor rises with fan-out because every consumer is a connection |
| **Ecosystem and skills** | Vendor training via Solace Academy; a smaller open-source community; proprietary APIs for the full feature set | The largest event-streaming ecosystem: Connect, Streams, ksqlDB, Schema Registry, and a deep hiring market | **Kafka**, by a wide margin |

The two rows that decide most architectures are retention and routing, and they point in opposite directions - which is the thesis of this guide in table form.

### Solace versus IBM MQ

This comparison is more relevant to a bank than the Kafka one, and the repository's MQ guide owns the recovery mechanics; what follows is the architectural difference only.

| Axis | **Solace** | **IBM MQ** (as documented by IBM) |
|---|---|---|
| **Primary object** | Topic. "Topics are central to how Solace event brokers move events" | Queue. A queue manager with queues and channels; publish/subscribe is a topic-tree capability added around the queue model |
| **Topic trees** | `/` separator, `*` single level, `>` multi-level at the last level only, `!` subscription exception | `/` separator, `+` single level, `#` multi-level - and `#` "can represent zero or more levels", so `USA/#` matches `USA` itself (IBM Docs, Topic-based wildcard scheme, 9.4.x, read 2026-12-25) |
| **Routing across brokers** | DMR: self-learning subscription propagation; the mesh is the product | Queue-manager networks, clusters, channels, and topic-host routing; the administrator defines the topology |
| **Protocol interop** | Native AMQP, MQTT, REST, SMF; JMS via SMF; translation in-broker | Native MQSC/AMQP/MQTT/REST channels; JMS via MQ classes; the mainframe is native (CICS/IMS bridge) |
| **Low latency** | The heritage: appliance with ~20 µs (Direct) and ~75 µs (Guaranteed at 140K msg/s) per the vendor | Not the design centre; MQ is the reliability and integration workhorse |
| **Where it wins** | Fan-out routing, multi-cloud mesh, one-publish-many-protocols, deterministic latency on the appliance | Coexistence with mainframe and CICS/IMS; a 30-year operational skill base; queue semantics with transactional guarantees in the bank's existing estate |

The crucial correction to any "Solace invented hierarchical topic routing" narrative: **IBM MQ has had hierarchical topics with single- and multi-level wildcards since MQ 7.** What is different is not the topic tree; it is that Solace's routing table is a *dynamic, network-wide* object built by subscription propagation, while MQ's routing is configuration. That is the actual differentiator, and it is a smaller claim than "we invented routing" - which is good, because the smaller claim is the true one.

### The comparison the alternatives guide never makes, stated plainly

If the events are a **record** - they must be re-read later, in order, by consumers who may arrive months from now, and retention is the contract - the alternatives guide's eight platforms are the right conversation and Solace is a footnote. If the events are a **message** - they must reach a destination, under a named guarantee, over a path the infrastructure chooses, across protocols and sites, and nobody will ever ask for last Tuesday's copy - then Solace is a serious candidate and Kafka is the wrong first-class property. The sibling guide's taxonomy has no box for that because its boxes are all storage taxonomies. That is the gap, and this is the fill.

---

## 12. Cost and Licensing: What Is Public

Solace does not publish prices, and saying so explicitly is more useful than an estimate. What is public, verified on 2026-12-25:

| Item | What is published | Verdict |
|---|---|---|
| **Licensing models** | "Fixed Subscriptions" (for stable, predictable usage; can convert to consumption with the remaining term prorated) and "Consumption Pricing" ("annual drawdown licensing... a fixed bucket on a pay-as-you-go basis") | Verified: solace.com/products/pricing |
| **Purchasing routes** | Direct from Solace, through the AWS, Google Cloud and Azure marketplaces, or through a reseller | Verified: same page, with marketplace links |
| **Trial** | "Take a free 30-day test drive" | Verified on the pricing page. **A discrepancy**: the AWS Marketplace listing for the Solace Platform trial describes a "**15 day** trial period" or a standalone standard-edition broker for testing, priced "free of charge". Both are live pages; they disagree |
| **Free software edition** | Solace Event Broker **Standard Edition** is free: 10,000 msg/sec ingress limit, 1,000 client connections, 800 GB spool, 240 million queue messages, one user-configured Message VPN, HA and replay included, DMR available, **no disaster recovery replication**, throttled, and no Solace support | Verified: docs.solace.com, Solace Software Event Brokers and Using System Scaling Parameters |
| **Is the free edition production-usable?** | The product page: "Note that Solace does not offer support for Standard edition. Standard edition is **not to be used in production environments**." The docs table: "Production Deployable: **No**". A cached search result of the older `/products/prices` page reads "**Free production software**", and the 2018 launch release called the free edition "production-ready" | **Contradiction.** The current authoritative documents say no. See Section 16 |
| **Cloud billing unit** | Platform Capacity Units (PCUs), with drawdown billed hourly for event broker services and Micro-Integrations, "at an hourly rate of 1/8760th of the PCU cost for the service". The documentation's worked example: "if an event broker service has a PCU cost of 95 and it is used for a total of 500 hours in a month, its PCU consumption would be 95 X 500 / 8760 = 5.422 PCUs" - a formula illustration, **not a price** | Verified: docs.solace.com, Reviewing Your Drawdown Usage |
| **Service classes** | Enterprise-100 Standalone (100 connections, 25 GB), Enterprise 250, 1K, 5K, 10K, 50K, 100K (100,000 connections, 1,000 GB) - with per-class limits on message size, queues, subscriptions, bridges, RDPs | Verified: docs.solace.com, Service Class Options |
| **Event Portal** | A cached search result of `solace.com/products/prices` lists "PubSub+ Event Portal - Event Management - **Starting at $36,000 USD**" with 1-10,000+ objects and 1-120+ nodes. The live pricing page does not show this figure | **Flagged**: cached, undated, unverifiable at the live page. Do not quote as current |
| **Support tiers** | "Platinum support" appears in the plan descriptions; support windows at solace.com/support | Mentioned, not priced |
| **Per-connection cloud rates, PCU rate card, appliance prices, Event Portal tier names** | Not published anywhere located in this pass | **Not available** |

### What the licensing metric does to the architecture

The most consequential public fact in this section is that the licensing unit is **connections**, not throughput and not partitions. Three architectural consequences follow directly, and they are consequences of the metric rather than of the technology:

1. **Fan-out is cheap in bandwidth and expensive in licence.** A Solace mesh sends one copy of an event per link regardless of how many consumers subscribe (Section 6) - that is a genuine technical advantage. But every one of those consumers holds a connection, and connections are what the tier table counts: 250 on the entry cloud class, up to 100,000 at the top. A design that fans one topic out to 400 application teams, as RBC Capital Markets' story describes, is a design that buys connections.
2. **The platform's own plumbing is charged to the same budget.** Config-Sync, DMR, replication and VPN bridges create internal subscriptions, clients, queues and connections that "draw from the posted limit numbers" (Section 8). A mesh and a DR pair consume the licence you bought for applications.
3. **Topic wildcards reduce destination count but not connection count.** This is the subtle one. In Solace you can subscribe one consumer to a whole subtree - a real architectural saving in *queue* count and *configuration* count - but the consumer still holds one connection, and if you need it in three sites it holds three. The routing flexibility does not reduce the commercial unit.

That is the honest cost statement: the technology's advantage (routing) and the licence's unit (connections) are aligned with different workloads. Market-data fan-out with thousands of subscribers is exactly where Solace's routing shines and where its licence is largest.

---

## 13. When Not to Choose It

The case for Solace is real but narrow, and the conditions under which it is the wrong choice are specific enough to list.

**When the events are a record.** An estate already on Kafka doing replay analytics - re-reading months of history, re-deriving state, feeding a lakehouse from the log, running Kafka Streams - should not move to Solace. It would trade a per-partition, replicated, offset-addressed log for a spool plus a size-evicted, VPN-scoped, non-replicated replay log. The migration cost is high, the property being traded away is the one that made the original design work, and the sibling guide's own framing ("Choosing Kafka is rarely a wrong decision") applies. If Kafka is already there and the need is analytics, the need is already met.

**When the requirement is small and simple pub/sub.** A handful of queues, one team, no cross-site routing, no protocol variety: RabbitMQ, NATS, Amazon SQS/SNS, or even a Redis stream will do it. The Solace minimum viable production topology is an HA group of three brokers with three static IP addresses, a pre-shared key and ports 8300-8302 between them - and for DR, another one to three brokers. That is a lot of machinery for "notify the billing service". The availability guide's blast-radius arithmetic cuts the other way here: a 3-node quorum for a two-consumer use case creates more failure modes than it removes.

**When there is no broker skill in the team and no appetite to build one.** Six broker instances for a DR'd pair, bi-weekly rolling releases, an LTS calendar, certificate rotation on replication links, a VPN and port plan, and a failure mode that is silence. Solace Academy exists precisely because this is a trained skill; the Kafka hiring market is much larger. A bank that buys a mesh without buying the operational skill has bought a routing table nobody can read at 03:00. (This is not a Solace-specific defect - it is the same criticism made of Kafka in 2017 - but the reference population is thinner, and that is a risk that shows up two years later.)

**When a table in the database is enough.** The outbox pattern with a polling worker (`SELECT ... FOR UPDATE SKIP LOCKED`), used inside one transactional boundary, is a correct answer for a large class of banking integration problems, and it costs nothing beyond the database already there. If the event never needs to leave the transaction and the consumer never needs to be decoupled by more than a polling interval, a broker is an extra failure domain. The case for Solace starts when the consumer must exist outside the transaction's boundary, on another team's schedule, in another protocol, or in another data centre.

**When routing is not the requirement.** If the estate is one cluster, one site, one protocol, and no mesh, then the entire differentiation of this product is unused and the bank is paying routing prices for storage it could get for free. That is the honest converse of the thesis: **the product's value is proportional to how many destinations and how many protocols an event has to reach.**

**When the low-latency claim is the reason and the appliance is not the plan.** The verified latency numbers are appliance numbers. If the business case is "we need microsecond market-data distribution", the case is for a 2U appliance with blades, and it should be made with a benchmark on the bank's own traffic, not with a vendor page. If the plan is software on Kubernetes in a public cloud, the published latency figures do not apply to that deployment, and nobody in this pass published any that do.

**When data residency forbids a cloud control plane.** Portal, Insights, Mission Control and the MCP server are cloud-side. The vendor's 2026 answer is Sovereign Home Cloud, "available first to self-managed customers", with Home Cloud itself "in development". A bank that cannot use the cloud console must check, in writing, which capabilities exist in its air-gapped deployment today - and that list is shorter than the marketing diagram.

---

## 14. The Case Against the Thesis

A guide that only argues its own thesis is a brochure. This section states the case against the routing thesis as strongly as the evidence permits, and does not resolve it in favour of the vendor.

### "A mesh is more brokers to run"

This is the strongest objection and it is arithmetic. An HA site is three brokers. A DR pair is four to six. A mesh of three sites is nine brokers with a full mesh of internal links per cluster and cross-cluster links through designated gateway nodes. Add a 10-node horizontally-scaled cluster and you have 45 bidirectional internal relationships, each with a firewall rule. Subscription state is replicated network-wide, remote subscriptions consume licensed capacity, and the vendor added export filters in October 2026 precisely because by default every subscription is advertised to every connected cluster.

A Kafka mirror is also more brokers - but the mirror is a copy of a system you already know how to run, with one product, one version, one skill, and no routing to converge. The mesh is a second system with its own semantics: subscription propagation, gateway nodes, five different kinds of link (internal, external, bridge, replication, DMR export), and a documented 15-service ceiling in the cloud product. **The mesh converts an integration problem into a fleet problem**, and fleet problems are solved by headcount. The counter-argument - that the alternative is N point-to-point integrations, which is worse - is true, and it is not free either, but it does not make the fleet cheap. Both are costs; only one of them is a number you can count before you sign.

### "Kafka is adding routing"

The two categories have been converging from both ends for a decade, and the convergence has accelerated in the last year:

- The sibling guide records that **Kafka 4.1 added queue semantics** alongside KIP-848's rebalancing. Queue semantics is Solace's home ground.
- **Tiered storage** (Kafka 3.6, per the sibling guide) removed the "Kafka is expensive because of disks" argument - the same argument Solace is now making about Kafka with Nisshi.
- Kafka's pattern subscription is not absent: consumer groups subscribe by regex over topic names, and KIP-848 moved the resolution server-side, so "subscribe to everything matching a pattern" exists in Kafka with the coordinator doing the matching.
- Kafka Connect and Kafka Streams move routing and enrichment into the application layer, which is where most teams put it anyway, because a Streams topology is easier to test than a broker routing table.
- And **Solace itself now ships a Kafka API-compatible engine** - the Nisshi assets acquisition, 27 October 2026 - and describes it as "direct support for the Kafka protocol alongside its other protocols", "part of your event mesh".

Look at the direction of travel: the routing vendor bought a log, calls Kafka "part of your event mesh", and built bridging in both directions; the log vendors added queues, tiered storage and server-side pattern resolution. If both platforms end up with both properties, then "record versus message" is a difference of **degree and default**, not of kind - and the moat is the installed base and the defaults, not the architecture. The rebuttal is that defaults matter enormously (a system's failure mode is set by the property that is first-class), and the counter-rebuttal is that defaults can be changed by configuration, which is cheaper than migration.

### "The differentiator is a feature, not a moat"

Take the three advertised differentiators and look at how replicable each is:

- **Hierarchical topic routing with wildcards**: IBM MQ has had `/` with `+` and `#` since MQ 7, verified from IBM's own documentation. The topic tree is not unique to Solace.
- **Multi-protocol interoperability**: a translation layer from ingress protocol to an internal format and back out. Any broker with an AMQP and MQTT head has this. The field-loss tables in Section 5 show it is not a solved problem, but they also show it is a *specification* problem, not a hardware problem.
- **The dynamic mesh**: subscription summarisation, propagation and forwarding. A routing algorithm and a configuration plane. Hard to build, not hard to conceive, and the vendor has now spent eight years (event mesh launched November 2018) teaching the market the word.

What is genuinely hard to copy is the appliance: purpose-built silicon, an FPGA datapath, a hard-real-time OS, and the R&D organisation and supply chain to ship it. That is a moat - and it is the one the roadmap has abandoned. The 2026 edition shipping a diskless Kafka engine, an agent runtime and an MCP server is the clearest available evidence that the company's own view of where the growth is has moved off the hardware.

Any large broker vendor can close a feature gap in one release cycle. Nobody can copy a customer's 12 years of topic-naming convention, which is the real lock-in - and that lock-in is portability-hostile in exactly the way the alternatives guide complains about for Kafka.

### "The same lock-in, with a nicer dashboard"

The 2018 launch release claims the company is "supporting open source APIs to help developers avoid lock-in at all levels". The documentation read in this pass says something more nuanced: the full feature set is carried by **SMF**, a proprietary wire protocol, with first-party client libraries for nine language families; and the open protocols are documented as lossier than SMF - AMQP publishers cannot set *Deliver to One*, *DMQ Eligible*, *Eliding Eligible*, *Response Message*, *Sender ID* or *Sequence Number*; AMQP clients cannot see *Discard Indication* or the *Replication Group Message ID*; AMQP is "currently" persistent-only.

So a team that standardises on AMQP for portability gets a smaller product. A team that wants the product's features uses SMF and the Solace APIs. That is the same shape of argument the industry has with Confluent's Community License, located one layer lower: not a licence that restricts the protocol, but a protocol that restricts the features. It is arguably a *better* form of lock-in, because a bank can leave the vendor without rewriting its code (AMQP is still AMQP) - but it cannot leave without losing behaviour, and "we can port in theory, at a cost of the features we chose this product for" is the honest sentence. A generic "no lock-in" claim is not sustainable against that.

### "The low-latency advantage is the appliance, not the protocol"

The only verified performance figures found in this pass are appliance figures: Direct messaging "12M msgs/sec P2P, 30M with fan-out; up to 80 Gbps throughput; ~20µs latency"; Guaranteed "620K msgs/sec P2P, 5.5M with fan-out; 9.5 Gbps; up to 10B messages or 6 TB; ~75µs latency at 140K/sec"; "Availability: 99.999% uptime" (solace.com, Turnkey Hardware Appliance, read 2026-12-25). Lineage: the 2008 press release claims "tens of microseconds" and blades at 10M msg/s for topic routing; the 2014 release claims 450K guaranteed msg/s for the 3560.

**No software-broker latency figure was located.** That is the whole argument. If the latency advantage were a property of the protocol, or of the broker design, the software broker would carry a published number too - it is the form factor that runs in the cloud, ships in containers, and is on the strategic roadmap. The 2018 release's own claim that the three form factors are "fully interoperable" and speak the same protocol is the other half of it: same protocol, different latency, therefore the latency is the hardware.

Which means: the heritage that gives Solace its credibility in capital markets is a **hardware advantage in a hardware line the company is now investing around**, and the buyers who need it are a shrinking, specialised segment. The 99.999% availability figure on that page is also a vendor claim with no test evidence attached - and it sits next to a software HA model whose own documentation says a failover interruption is "less than one minute", and an SLA that excludes it.

### The decision ledger, since the guide will not declare a winner

| If this property must be first-class | The honest lean | The cost accepted |
|---|---|---|
| Re-reading history, months of retention, many re-readers, derived state | **Kafka-shaped** | Operational burden, rebalancing, partition planning; no native multi-protocol head; routing is application-layer |
| One publish reaching many destinations across protocols, sites and clouds by pattern | **Solace-shaped** | 3 brokers per HA site, 4-6 per DR pair, mesh links, connection-denominated licence, thinner skill base |
| The bank's mainframe is the biggest single consumer | **MQ-shaped** (or MQ + a mesh as the glue) | Coexistence design; not a Solace decision at all |
| Deterministic microseconds on a trading floor | **Appliance-shaped** - benchmark it | Hardware, supply chain, a specialised ops skill, and the 2026 roadmap does not point here |
| Nothing yet, one team, one queue | **Neither** - a database table or a small open-source broker | You will rebuild it later; that is acceptable |

The guide does not declare a correct option, and the reason is in the ledger: every row above is defensible, and the rows that matter most in a bank are usually the ones *not* on the table - where the team's skills are, what the incumbent already does, and which property the regulator or the risk function will ask about under stress.

---

## 15. The Cymbal Bank Worked Example

Cymbal Bank's equities desk executes a trade. One event is published. Three different things need it, and they need it three different ways: a pre-trade/post-trade **risk engine** that cannot wait, a **settlement** process that must not lose it, and a **mainframe** consumer that lives behind what the estate already has - an MQ queue manager - and speaks nothing else.

### The hierarchy, named

```text
cymbal/trades/equity/sg/executed/acct4471
       |      |       |   |    |        |
       |      |       |   |    |        +-- level 6: account (partition key, and the settlement unit)
       |      |       |   |    +----------- level 5: lifecycle event (executed | amended | cancelled)
       |      |       |   +---------------- level 4: market (sg | hk | tokyo)
       |      |       +-------------------- level 3: asset class (equity | fx | bond)
       |      +---------------------------- level 2: domain
       +----------------------------------- level 1: firm namespace
```

Six levels, well inside the documented maximum of 128 levels and 250 bytes (Section 4). The account is deliberately the *last* level so that it can be a partition key and so that a subscription can be written at any granularity above it. `executed` is deliberately a fixed level so that a consumer can exclude amendments and cancellations by not subscribing to them - the routing table does the filtering, and no consumer pays to read and discard.

| Consumer | Subscription | Endpoint | QoS | Protocol | Guarantee it needs |
|---|---|---|---|---|---|
| **Risk engine** (Singapore, in-memory positions) | `cymbal/trades/equity/>` | none - a Direct subscription on the client | **Direct** | SMF (Solace API for Java or C) | Lowest latency; may lose in-flight messages provided it can re-baseline from the position snapshot. It "cannot wait" - queueing behind a slow consumer is itself a failure |
| **Settlement** (regional, durable state machine) | `cymbal/trades/*/*/executed/*` | durable **partitioned queue**, partition key = account, non-exclusive | **Guaranteed** | SMF or JMS | Must not lose; must preserve per-account order; must scale with account count |
| **Mainframe** (Core Banking Ledger, on z/OS) | `cymbal/trades/*/sg/executed/*` (Singapore only) | durable **queue** (exclusive is fine - one bridge consumer), drained by a **Solace Micro-Integration for IBM MQ** into an MQ queue | **Guaranteed** | SMF in, **IBM MQ** out | Must not lose; must be idempotent on the mainframe side; the mainframe will not be a Solace client today |

One publish, at `cymbal/trades/equity/sg/executed/acct4471`, with a trade payload. Three subscriptions match. Two of them are Guaranteed endpoints, one is Direct.

### Why one publish can serve three guarantees

This is the part of the product that the thesis is actually about, and it is worth spelling out because it works for a reason:

- **The three consumers never see each other.** The publisher does not know they exist. Each endpoint owns its own subscription, its own retention, its own acknowledgement. Risk's Direct subscription and settlement's durable queue are not two copies of the same thing; they are two different contracts against one event.
- **Adding a fourth consumer is a subscription, not a project.** A new compliance feed on `cymbal/trades/>` costs a queue and a connection. In a point-to-point world it is an integration. In a Kafka world it is either a new consumer group on the same topic (cheap, if the topic exists) or a new topic and a republish (if the payload must change).
- **The protocol boundary is crossed server-side.** The mainframe consumer is reached by a micro-integration that reads the queue and writes to MQ; the risk engine is an SMF client; nothing in the publisher changed. This is the "one publish, many consumer protocols" claim of Section 5, in a form a bank can actually test.
- **Persistence is decided by the endpoint, not only by the publisher.** The documentation states that a message sent with `Persistent Delivery Mode` set to `Direct` "is only placed onto the non-volatile storage media if the message topic is subscribed to by a queue or a durable topic endpoint" (docs.solace.com, Event Messaging Overview). So a publisher that chooses Direct for latency does **not** lose settlement's copy: settlement's durable queue matches, and the message is stored for it. **Caution, and this is a design claim that must be tested rather than assumed**: the publisher receives no acknowledgement in that path, so it cannot know the message was stored. Treat this as a mechanism to verify in the bank's own lab before it appears in a design document - what is verified here is the documented rule, not its behaviour under the estate's load.

### The point where one design fails

The tempting simplification is one durable queue, shared: *"let's create a `trade-settlement` queue bound to `cymbal/trades/*/*/executed/*`, and have both the settlement service and the MQ micro-integration read from it - that way nobody gets a duplicate."*

That design fails, and it fails in one of exactly two ways depending on a setting:

- **If the queue is non-exclusive**, the two consumers become competing consumers in round-robin. Settlement processes some messages, the mainframe ledger receives the others, and the firm's books silently diverge. Nothing is lost, nothing errors, and the reconciliation break appears weeks later.
- **If the queue is exclusive**, the broker delivers to one consumer at a time and elects another only when the active one disconnects. One of the two systems goes idle indefinitely.

The root cause is in the model from Section 4: **a queue is a destination, not a topic.** Two consumers behind one queue are competing for one destination; two requirements need two destinations. The correct Cymbal Bank design is three endpoints: one Direct subscription plus two durable queues, each bound to the same wildcard where their guarantees coincide. The cost of the correct design is that the event is delivered twice - once to settlement, once to the ledger - so **idempotency on the mainframe side is a design requirement, not a nice-to-have**, and the trade ID that makes it idempotent has to be in the payload (or a user property), not inferred.

A second, cheaper failure sits one level down, in the settlement queue's access type. To add consumers for load, someone sets the partition count aside and clicks "non-exclusive". That removes per-account ordering: two fills for the same account can be processed out of order, and a settlement state machine that assumed `executed → amended` will reject the amendment or apply it twice. The fix is the **partitioned queue** keyed on account, which preserves "all events within a partition are always delivered to the same consumer" - and which is capped: 50 partitioned queues per service on the small cloud classes, 500 to 1,000 on the largest (Section 9). A bank with more settlement units than that has a sizing conversation, not a design conversation.

### The second failure: the recovery plan that assumes the replay log followed the messages

Settlement's runbook says: *"If the settlement database is corrupted, replay the last four hours from the broker's replay log."* That works at the primary site. Then the primary site fails over to the DR site, the settlement database there is out of date, and the runbook is invoked on the standby. The documentation says: **"Message replay is not supported with replication. Messages written to the replay log on the active site may not be written to the replay log at the standby site."** (docs.solace.com, Data Center Replication for Disaster Recovery, read 2026-12-25.)

The four hours of replay are gone at precisely the moment the plan needs them. This is the sharpest single lesson available from this product's documentation, and it is a design-time catch, not an operational one - because the fix has to exist before the failover:

- **Make the recovery record independent of the broker's replay log.** Settlement's queue can also feed a Kafka sender (one fixed Kafka topic per queue binding, Section 5) or an archival consumer that writes to the ledger store. Either way, the thing you replay from is not the thing that fails over.
- **Or do not plan on replay at all.** The honest banking answer is that the trade store is the system of record and the broker is a transport: on a settlement database restore, re-feed from the ledger, not from a message log. That is a legitimate and common design, but it must be *decided*, because the runbook above looks reasonable and is wrong.
- **Or accept it explicitly.** "RPO for settlement after a site failover is the replication lag; recovery from corruption within the DR site is a full ledger re-feed, estimated at X hours." A written statement of that is worth more than a replay log nobody replicated.

And the same DR design has two other traps already listed in Section 7: the failover is **manual** ("a co-ordinated operation... It does not happen automatically"), and if the settlement queue is fed by a bi-directional VPN bridge whose two ends subscribe to overlapping wildcards, replication failover can push messages back over the bridge and duplicate them at the origin.

### What the Cymbal Bank architect records

| Decision | Choice | Why, and what was given up |
|---|---|---|
| Topic hierarchy | `cymbal/trades/{asset}/{market}/{event}/{account}` | Level-aware wildcards give each consumer a different view of one event. Given up: MQ's `#` can match zero levels, Solace's `>` must be last - so the mainframe-side mapping is hand-written, not mechanical |
| Risk engine QoS | Direct, no queue | Cannot wait; re-baselines from a snapshot. Given up: any window where risk is down is a window of silently missed trades, and there is no backlog to inspect |
| Settlement endpoint | Durable, partitioned by account, non-exclusive | Order per account with scale. Given up: 50-partition ceiling on the small service classes, and the partition key must be set at publish time |
| Mainframe path | Separate durable queue + Micro-Integration for IBM MQ | Two requirements, two destinations. Given up: duplicate delivery to the ledger, therefore idempotency, therefore a trade-ID contract with the mainframe team |
| Recovery record | Kafka sender or archival consumer alongside settlement | Because the replay log is not replicated. Given up: another moving part and a second retention policy to govern |
| Broker count | 3 (primary HA) + 1 to 3 (DR) per replication group, before any mesh | Recorded so the platform team can staff it; a mesh across three regions means nine-plus nodes and nine-plus upgrade events per cycle |

---

## 16. The Claims Audit

Every substantive claim in this guide, marked ✅ verified at source during this pass (2026-12-25) unless noted, ⚠ flagged as ambiguous, contradictory or vendor-asserted, or ❌ rejected.

### Company, dates and acquisitions

| # | Claim | Verdict | Source and date |
|---|---|---|---|
| 1 | Solace founded 2001 by Craig Betts, Ottawa/Kanata, as Solace Systems | ✅ | Wikipedia "Solace Corporation"; solace.com/company/team/craig-betts; Ottawa Citizen 2016-04-06; Globe and Mail 2017. All read 2026-12-25 |
| 2 | Solace was a spin-out of Salomon Smith Barney | ❌ **Rejected** | No source found. Accounts describe the founder as a systems integrator frustrated by application-to-application messaging; funding from Terry Matthews, Ontario Teachers', Genuity, Tandem. The claim appears to be confusion with a customer or a peer, not an origin |
| 3 | 3200 Series Multiservice Message Router generally available 25 April 2005 | ✅ | Solace press release, 2005-04-25. A 2004-10-05 release states the flagship product was released "in April 2004" - the nuance is recorded in Section 2 |
| 4 | 3260 Content Router, "tens of microseconds", topic routing blade >10M msg/s per blade | ✅ | Solace press release, 2008-04-15 |
| 5 | 3530/3560 launched 3 June 2014; 3560 at 450,000 guaranteed msg/s | ✅ | Solace press release, 2014-06-03 |
| 6 | Bridge Growth Partners acquired a majority interest 6 April 2016 | ✅ | Bridge Growth Partners release 2016-04-06; BusinessWire same date; Bloomberg same date |
| 7 | Bridge Growth continuation vehicle US$790M (C$1.1B), 5 May 2026; Bridge Growth >15% post-close | ✅ | Solace press release 2026-05-05; Bloomberg same date |
| 8 | "PubSub+" retired from all product names | ✅ | docs.solace.com "Name Changes for Solace Products" (full new/old mapping) and solace.com/blog/introducing-solace-platform |
| 9 | The rename took effect on 14 May 2025 | ⚠ | The vendor blog is undated in the copy retrieved; the day is stated by secondary sources. The month (May 2025) is consistent with the blog's dated image assets. Treat the exact day as unverified at primary source |
| 10 | Nisshi.io assets acquired; Apache 2.0, Kafka API-compatible, object storage; announced 27 October 2026; enterprise version not yet GA | ✅ | Solace press release 2026-10-27; solace.com/blog/nisshi-kafka-diskless-streaming (former name Tansu; Peter Morgan joined Solace) |
| 11 | "Event Mesh" launched 29 November 2018 with DMR, replay and Kafka connectors | ✅ | Solace press release 2018-11-29 |
| 12 | Solace Agent Mesh Enterprise GA 2 December 2025; Community on GitHub | ✅ | Solace press release 2025-12-02 |

### Product, protocol and architecture

| # | Claim | Verdict | Source and date |
|---|---|---|---|
| 13 | Topic limits: 128 levels, 250 bytes, case-sensitive; `*` one level, `>` multi-level at last level only; `!` exception in queue subscriptions; `*`/`>`/`!` literal in publish topics | ✅ | docs.solace.com, SMF Topics |
| 14 | Direct vs Guaranteed semantics; persistence vs durability distinction; Direct publish stored only if a durable endpoint matches | ✅ | docs.solace.com, Event Messaging Overview |
| 15 | Exclusive vs non-exclusive queue; partitioned queues preserve order per partition; topic endpoints "should be used only with JMS applications" | ✅ | docs.solace.com, Event Messaging Overview; Topic Endpoints and Queues |
| 16 | Replay log evicts oldest when full; scoped to message VPN; **not supported with replication** | ✅ | docs.solace.com, Topic Endpoints and Queues; Data Center Replication Overview |
| 17 | HA group is 3 instances (2 messaging + 1 monitoring), ports 8300-8302, static IPs, shared key; quorum rule | ✅ | docs.solace.com, High Availability for Software Event Brokers |
| 18 | Solace Cloud HA failover "<1 minute"; standalone outages "15-30 minutes" | ✅ (as vendor statement) | docs.solace.com, High Availability in Solace Cloud |
| 19 | SLA commitment 99.95% HA / 99.5% single node; 60-second switchover exclusion; last revised 10 November 2025 | ✅ | solace.com/legal/msa/cloud/sla |
| 20 | Marketing page advertises "99.99% uptime" | ✅ (that it says so) ⚠ (that it is the commitment) | solace.com/products/platform/cloud. The contractual figure is 99.95%; the 99.99% is not in the SLA |
| 21 | Protocols: SMF, JMS 1.1, AMQP 1.0, MQTT 3.1.1/5.0, REST, WebSocket; documented field loss for AMQP; AMQP "processes only persistent messages"; MQTT needs a port per VPN | ✅ | docs.solace.com, Messaging Components and Application Interactions; Protocol Metadata and Payload Encoding Interactions |
| 22 | Kafka bridging: in-broker, no Kafka Connect required; one fixed Kafka topic per queue binding; **software brokers only, not appliances** | ✅ | docs.solace.com, Kafka Bridging |
| 23 | Micro-Integrations exist for IBM MQ and TIBCO EMS | ✅ | docs.solace.com name-change table; solace.com Fall 2026 edition page |
| 24 | DMR: full mesh internal links, external links via a gateway node, only directly connected clusters exchange messages, subscription propagation with summarisation, remote subscriptions not persisted | ✅ | docs.solace.com, Dynamic Message Routing; DMR Subscription Propagation |
| 25 | Maximum 15 event broker services per event mesh (Solace Cloud) | ✅ | docs.solace.com, Creating an Event Mesh |
| 26 | DMR disabled by default for new Solace Cloud services from 10.26.0.9000-18 / 10.26.8.13158-17 | ✅ | docs.solace.com, Solace Cloud Releases; Creating an Event Mesh |
| 27 | DMR export filters shipped 10.26.9 (Oct 2026) and in Broker Manager 10.26.10 (Nov 2026) | ✅ | docs.solace.com, Event Broker Features and Releases |
| 28 | IBM MQ has hierarchical topics with `#` (zero or more levels) and `+` (one level) | ✅ | IBM Docs, Topic-based wildcard scheme, MQ 9.4.x |
| 29 | Kafka consumer groups can subscribe by regex over topic names; resolution moved server-side with KIP-848 | ✅ | Apache Kafka KIP-1412 description referencing KIP-848; KafkaConsumer javadoc `subscribe(Pattern)` |
| 30 | Free Standard Edition: 10,000 msg/s, 1,000 connections, 800 GB spool, 1 VPN, no DR replication, unsupported | ✅ | docs.solace.com, Solace Software Event Brokers; Using System Scaling Parameters |
| 31 | Standard Edition "not to be used in production" / "Production Deployable: No" | ✅ (current docs) | docs.solace.com and solace.com Self-Managed Software |
| 32 | The 2018 launch called the free edition "production-ready"; a cached pricing page called it "Free production software" | ✅ (that they said it) ⚠ | Press release 2018-05-24; cached search result of solace.com/products/prices. **Contradicts (31)** |
| 33 | Enterprise software edition: 5 user-configured Message VPNs; Standard 1; Solace Cloud service 1 | ✅ | docs.solace.com, Solace Software Event Brokers; Message VPNs |
| 34 | Service-class limits table (message sizes, queues, subscriptions, RDPs, Kafka bridge profiles, partitioned queues) | ✅ | docs.solace.com, Service Class Options for Event Broker Services |
| 35 | Internal platform features consume licensed connections/subscriptions ("991 connections available" example) | ✅ | docs.solace.com, Service Class Options |
| 36 | Upgrades: 10.25.0 LTS June 2025; 10.26.0 LTS June 2026; rolling releases 10.26.1-10.26.12 through December 2026; bi-weekly cadence since 10.25.0 | ✅ | docs.solace.com, Event Broker Features and Releases; Solace Cloud Releases |
| 37 | Deprecations: machine images ended June 2024, AWS AMI June 2025, MQTT OAuth Providers Sept 2024, OpenMAMA builds Oct 2025, Intel macOS builds Feb 2027 | ✅ | docs.solace.com, Event Broker Features and Releases (deprecated features table) |
| 38 | Appliance figures: 12M direct msg/s P2P / 30M fan-out / ~20µs; 620K guaranteed / 5.5M fan-out / ~75µs at 140K/s; 99.999% availability | ⚠ (vendor datasheet, no test conditions published) | solace.com, Turnkey Hardware Appliance |
| 39 | No software event broker latency figure is published | ✅ (that none was found) | Repeated searches of docs.solace.com and solace.com; see Section 17 |
| 40 | Solace Cloud pricing: no dollar figures; PCU drawdown formula and the "95 PCU / 500 hours" worked example | ✅ | docs.solace.com, Reviewing Your Drawdown Usage; solace.com/products/pricing |
| 41 | Event Portal "Starting at $36,000 USD" | ⚠ | Cached search result of solace.com/products/prices; the live pricing page does not show it. Undated |
| 42 | Trial length 30 days (solace.com) vs 15 days (AWS Marketplace) | ⚠ **Discrepancy** | solace.com/products/pricing; AWS Marketplace listing for "Solace Platform - Trial" |
| 43 | The Kafka alternatives guide mentions Solace zero times in 903 lines | ✅ | `grep -ci solace technology/kafka_alternatives_guide.md` = 0, run 2026-12-25 |
| 44 | The integration guide names the event mesh only as a category row and "Solace-class" once | ✅ | technology/enterprise_middleware_integration_platform_guide.md, line 431 |
| 45 | RBC Capital Markets: 50+ financial centres, 25,000 applications, ~30,000 connections, 400+ application teams, "118B market data updates a day" | ⚠ (vendor-published case study, not independently audited) | solace.com customer story for RBC Capital Markets |
| 46 | Barclays, Royal Bank of Canada, SAP as customers; HDFC Bank named on the company page | ⚠ (vendor-published names, no case study located for HDFC Bank) | Press release 2018-11-29; solace.com/company |
| 47 | Studio and "Pipeline Manager" are the same new 2026 capability | ⚠ **Naming inconsistency** | The Fall 2026 blog lists "**Studio**"; the edition page and product page headline "**Pipeline Manager**". Both describe a visual, configuration-defined pipeline builder. Treated as one thing with two names until the vendor says otherwise |
| 48 | "Solace Home Cloud" vs "Sovereign Home Cloud" | ⚠ **Naming in flux** | The docs name-change table lists "Solace Home Cloud" (from PubSub+ Home Cloud); the Fall 2026 edition page calls the new capability "Sovereign Home Cloud" |
| 49 | "No lock-in" (2018 launch claim) versus documented feature loss on the open protocols | ⚠ **Tension** | Press release 2018-05-24 ("open source APIs to help developers avoid lock-in at all levels") against the AMQP field tables in docs.solace.com |
| 50 | Message VPN count on the appliance is not published as a number | ✅ (that it is not) | docs.solace.com, Configuring Message VPNs Using the CLI ("depends on the type of Solace event broker used") |

---

## 17. What Could Not Be Verified, the Glossary, the Cross-References and the Close

### What could not be verified

Ten items, honestly recorded, because a gap that is named is a gap a reader can close.

1. **The exact founding date.** A secondary source states 25 September 2001; no primary source confirms a day. "2001" is the verified fact.
2. **Founders other than Craig Betts.** A secondary source names co-founders including Pierre Lemay and describes alumni of Newbridge Networks and Nortel. No primary source confirmed this in the pass, and no vendor page lists co-founders. Treated as unverified, not printed as fact.
3. **Any price, at all.** No list price, no PCU rate card, no per-service hourly rate and no appliance price could be found. The only figure encountered was the cached "$36,000" Event Portal line, flagged. **Anyone budgeting from this guide should assume zero price knowledge and demand a written quote.**
4. **Software event broker latency.** No published figure was located for the container, VM or cloud form factors. The 20 µs / 75 µs figures are appliance figures. If a latency requirement is being written, it needs a benchmark, not a citation.
5. **The number of Message VPNs supported on the appliance.** The documentation says it depends on the model and configuration; the "may support even more" phrasing for the 3560 with NABs and ADBs is not a number. This matters for multi-tenant designs and must be asked in writing.
6. **Event Portal packaging tiers.** Secondary sources describe Foundation / Accelerate / Scale tiers and a specific feature split; no live Solace page located in this pass confirmed that packaging. **Not repeated as fact here.**
7. **Whether the "Direct publish stored for a durable subscriber" rule behaves as documented under load.** The rule is documented (claim 14); its interaction with acknowledgement and latency at a bank's volumes is a test, not a citation. Section 15 marks it as such.
8. **Solace Cloud status/history.** `status.solace.com` could not be retrieved in this pass - the fetch tool refused the URL as a private or internal address. Any historical availability claim about Solace Cloud is therefore unverified here; the SLA is the only availability evidence in this guide.
9. **A payments-specific deployment.** No documented Solace deployment in RTGS, card clearing, SWIFT-adjacent or interbank payment processing was located. The financial-infrastructure guide's assertion is a pattern, not a reference.
10. **The date of the PubSub+ rename blog post** (see claim 9), and **the end-of-support dates for specific LTS versions** - Solace publishes these at a support-dates URL referenced from the release notes, but the individual dates were not verified in this pass.

### Glossary

**Appliance (Solace 3530 / 3560)** - the hardware form factor: a 2U chassis with 6 or 8 blades, an operating system (SolOS), and a datapath in hardware. The only form factor with published latency figures.

**Broker Manager** - the per-broker web GUI. Renamed from PubSub+ Broker Manager in May 2025.

**Direct messaging** - best-effort delivery: not retained for offline clients, discardable under congestion, unacknowledged. The "cannot wait" path.

**DMR (Dynamic Message Routing)** - the mechanism by which a set of brokers and services becomes an event mesh: nodes exchange subscription information, update it automatically, and forward by it. Internal links form a full mesh within a cluster; external links join clusters through gateway nodes.

**DMQ (dead message queue)** - where messages go when a consumer cannot process them within its redelivery limits. In Solace, DMQ eligibility is an SMF property that AMQP publishers cannot set.

**Event mesh** - a network of event brokers that routes events between applications regardless of where they are deployed, addressed by topic, with the subscription set shared across the network. Solace's term since November 2018.

**Endpoint** - a store inside the broker for Guaranteed messages: a queue (multi-topic, configurable) or a topic endpoint (single topic, JMS).

**Event Portal** - the design, catalog and governance plane; the system of record for events, schemas, applications and event APIs.

**Guaranteed messaging** - persistent delivery: acknowledged, retained for the endpoint until consumed, not lost once the broker has acknowledged it.

**HA redundancy group** - three broker instances: primary, backup, and a monitoring node acting as tie-breaker. Quorum rule: a node must see at least one other node to hold activity.

**Insights** - the observability product: dashboards, monitors and logs, backend powered by Datadog; 30-day retention (90 days on request).

**Message VPN** - the isolation unit on a broker: its own topic space, clients, authentication, ACLs, bridges, replication state and replay configuration. One per Solace Cloud service; five on Enterprise software; one on Standard.

**Micro-Integration** - Solace's connector and processor package for moving events between the mesh and an external system (IBM MQ, TIBCO EMS, JMS, SQS, Salesforce, databases, files).

**Nisshi** - the acquired open-source, Apache 2.0, Apache Kafka API-compatible diskless streaming engine that writes to object storage; formerly named Tansu.

**PCU (Platform Capacity Unit)** - the billing unit for consumption/drawdown licensing; hourly usage is 1/8760th of the annual PCU rate.

**Replay log** - a size-limited store of Guaranteed messages that a client can request again, per message VPN, filtered by topic, evicted oldest-first when full, and not replicated to a DR site.

**SMF (Solace Message Format)** - the native wire protocol; the hub format into which every open protocol's messages are translated and out of which they are translated again.

**SolOS / SolAdmin** - SolOS is the real-time operating system of the appliance (through the 2014 period); SolAdmin is the legacy on-premises management GUI that the vendor now describes as in maintenance mode and that Mission Control is replacing.

**Subscription** - the expression of interest that drives routing: a topic pattern on a client (Direct) or on an endpoint (Guaranteed), with `*` for one level and `>` for the rest.

**Sovereign Home Cloud** - the 2026 capability bringing Mission Control (and the intent, over time, the rest of the platform) to self-managed and air-gapped estates.

**Spool** - the persistent store for Guaranteed messages: 800 GB Standard, 6 TB Enterprise, 25 GB to 1,000 GB per cloud service class.

### Cross-references

- [kafka_alternatives_guide.md](kafka_alternatives_guide.md) - the platform-alternatives landscape this guide extends and does not rewrite. It covers Redpanda, Pulsar, RabbitMQ, Kinesis, NATS, RocketMQ, Redis Streams and Google Cloud Pub/Sub in 903 lines and mentions Solace zero times: the gap Section 1 measures and Section 11 fills.
- [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) - integration architecture, the integration mesh and the event plane as a pattern. Its line 431 is the only mention of "Solace-class" in the repository's integration writing.
- [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) - failure domains, blast radius, the silo/pool/bridge models and per-tenant SLOs. Section 8 applies its argument to a Message VPN; the argument itself is owned there.
- [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) - queue-manager and channel state, log and backup, broker recovery. The QMgr-side counterpart to Section 7.
- [dds_guide.md](dds_guide.md) - the data-centric pub/sub model that competes with Solace for the trading-floor latency budget, with no broker in the data path.
- [capital_markets_architecture_guide.md](../banking/capital_markets_architecture_guide.md) - lines 513 and 530 place Solace in the capital-markets backbone as a passing claim; Section 10 quotes and qualifies them.
- [financial_infrastructure_guide.md](../banking/financial_infrastructure_guide.md) - line 607 describes low-latency middleware in the settlement core; Section 10 notes that no payments-specific Solace deployment was verified.
- [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) - the delivery-guarantee trade-offs that decide whether a settlement instruction may be lost; the risk-engine direct-subscription design in Section 15 is one case of that trade.

### The Close

The argument, in order.

Solace's bet is routing, and the documentation supports the claim that routing is what the product is: "Topics are central to how Solace event brokers move events from publishers to subscribers." Everything else in the platform - queues, replay, the mesh, the protocols, the appliance - is an elaboration of that one choice. It is not a marketing slogan; it is an architecture, and it is a different architecture from a log.

The decision it forces is not speed. It is: are these events a **record** or a **message**? A record wants retention, partition order and replay, and Kafka makes all three structural. A message wants a destination, a delivery guarantee and a path, and Solace makes `*` and `>` the routing table and lets the subscription - not the producer - decide who gets a copy. The two can be made to do each other's job, and the honest assessment of both is that they do it imperfectly: Solace's replay log is a size-evicted, VPN-scoped convenience that is explicitly not replicated to a DR site, and Kafka's routing is a regex over flat topic names resolved by a coordinator. Neither is the other's equal at the other's primary job, and that is the only claim in this guide that has to be true for the comparison to be worth making.

Then the cost. The mesh is also the bill. Three brokers per HA site, four to six per DR pair, full-mesh internal links that grow quadratically, a 15-service ceiling in the cloud, remote subscriptions charged against licensed limits, every platform feature charged against those limits too, a certificate and pre-shared key on every pair, and a bi-weekly release train. The failure mode is silence - a subscription that never propagates, a new service with DMR off by default, a link down that nobody sees because the publisher reported success. A team coming from a log will look for an error and find none.

And the case against is strong enough to print. The mesh is a fleet problem masquerading as an integration solution; Kafka is adding queues, tiered storage and server-side pattern resolution while Solace buys a Kafka-API-compatible storage engine, so the categories are converging from both ends; hierarchical topics are not a moat because IBM MQ has had them since MQ 7; the open protocols are lossier than the proprietary one, so "no lock-in" is a claim about licences, not about behaviour; and the only verified latency figures belong to a 2U appliance in a roadmap that has moved on to agents and cloud. What survives all five objections is narrower and more useful than the marketing: for one event that must reach three differently-guaranteed consumers across a mainframe, two clouds and a trading floor, the alternative to a router is three integrations, and three integrations is the thing a bank actually cannot afford to build and keep.

The worked example is where this guide takes its own stand. One trade at `cymbal/trades/equity/sg/executed/acct4471`, three endpoints, one Direct subscription and two durable queues, one micro-integration to the mainframe - and two places where a reasonable design fails: the shared queue that turns two consumers into competitors and makes the books diverge quietly, and the replay-based recovery plan that assumes the replay log followed the messages to the standby site. Both failures are catchable at design time from documentation that says so out loud. Catching them is what an architect is for.

The guide does not declare a correct option, because the correct option is a decision about which property is first-class in *this* bank, made with the cost of each on the table. What it does declare is that the question "Solace or Kafka" is the wrong question, and the right one is one sentence longer: **for these events, which must be true first - that they survive in order to be read again, or that they reach a destination across a path the infrastructure computes?**

**routing is not storage, and the event mesh is not free: the decision is which property you cannot afford to make second-class.**

---

— Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore
