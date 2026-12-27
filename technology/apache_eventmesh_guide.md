# Apache EventMesh: The Broker as a Write-Ahead Log

> **Author:** Jack Liu Shurui, Solution Architect
> **Context:** Technology Architecture — event middleware, the semantics layer in front of a broker, regulated-enterprise operations
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Facts checked against primary sources:** 27 December 2026 (UTC). Every date, count, port, version and quotation below was read at source during this pass and is dated. Where a page would not load or a figure is not published, §17 says so rather than filling the gap. Where the project's own pages disagree with each other, both sides are printed and neither is silently corrected.

**Table of Contents**

1. [Overview: The Gap, the Boundary and the Thesis](#1-overview-the-gap-the-boundary-and-the-thesis)
2. [What EventMesh Is: The Broker as a Write-Ahead Log](#2-what-eventmesh-is-the-broker-as-a-write-ahead-log)
3. [The Lineage: From 2019 to a 2.0 That Has Not Shipped](#3-the-lineage-from-2019-to-a-20-that-has-not-shipped)
4. [Architecture: Three Planes, One Deployable, Several Stores](#4-architecture-three-planes-one-deployable-several-stores)
5. [Delivery Semantics: Subscriptions, Offsets, Retries and the DLQ](#5-delivery-semantics-subscriptions-offsets-retries-and-the-dlq)
6. [The Storage SPI: Memory, RocketMQ and Kafka as Interchangeable WALs](#6-the-storage-spi-memory-rocketmq-and-kafka-as-interchangeable-wals)
7. [The Connector Model and the Runtime Boundary](#7-the-connector-model-and-the-runtime-boundary)
8. [Protocols, Clients and the SDKs](#8-protocols-clients-and-the-sdks)
9. [Deployment, Operations and the Multi-Instance Question](#9-deployment-operations-and-the-multi-instance-question)
10. [Orchestration, Catalog and Workflow](#10-orchestration-catalog-and-workflow)
11. [The Agent Turn: A2A, LLM Streaming and the 2.0 Documentation](#11-the-agent-turn-a2a-llm-streaming-and-the-20-documentation)
12. [The Project and Its People: Governance, PMC and Cadence](#12-the-project-and-its-people-governance-pmc-and-cadence)
13. [The Decision Table: EventMesh Against a Broker, a Mesh and an ESB](#13-the-decision-table-eventmesh-against-a-broker-a-mesh-and-an-esb)
14. [A Bank's Eye View](#14-a-banks-eye-view)
15. [The Case Against the Thesis](#15-the-case-against-the-thesis)
16. [The Cymbal Bank Worked Example](#16-the-cymbal-bank-worked-example)
17. [The Claims Audit, What Could Not Be Verified, the Glossary, the Cross-References and the Close](#17-the-claims-audit-what-could-not-be-verified-the-glossary-the-cross-references-and-the-close)

---

## 1. Overview: The Gap, the Boundary and the Thesis

The thesis is one sentence: **EventMesh inverts the broker — the broker becomes a write-ahead log and the mesh becomes the thing that owns delivery — and that inversion is the product, bought at the price of a new stateful failure domain in the delivery path.**

That is not a marketing restatement. It is what the project says about itself, in its own documentation, in the first paragraph a reader meets:

> "The defining design decision: **the broker is used purely as a write-ahead log (WAL)**. EventMesh itself owns every delivery semantic — subscriptions, offsets, retries, dead-lettering, load balancing." — [Introduction](https://eventmesh.apache.org/docs/introduction), docs set `Version: v2.0.0`, read 2026-12-27

Read that sentence twice, because everything else in this guide follows from it and so does the argument against it. If the broker only appends, then subscription bookkeeping, offset bookkeeping, retry timers, dead-letter records and load-balancing decisions all live somewhere else — in the mesh. The mesh is therefore not a proxy. It is a stateful component that sits between an application and its broker and holds the answers to "has this been delivered, to whom, and how many times". A layer that holds those answers is a layer a bank must fund, staff on-call, back up and fail over.

### The gap this guide fills, measured

On 2026-12-27, in this pass, from the repository root:

| Check | Command | Result |
|---|---|---|
| Markdown files in repo | `find . -name '*.md' -not -path './.git/*'` | **732** |
| Files mentioning `eventmesh` (case-insensitive) | `grep -ril 'eventmesh' --include='*.md' .` | **0** |
| Files mentioning the phrase `event mesh` | `grep -ril 'event mesh' --include='*.md' .` | **5** |

The five files are [solace_platform_guide.md](solace_platform_guide.md), [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md), [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md), [architecture/enterprise_architecture_guide.md](architecture/enterprise_architecture_guide.md) and [control_m_guide.md](control_m_guide.md). In all five, "event mesh" is a category noun — Solace's routing fabric, or the pattern row in an integration taxonomy — not the Apache project. So the repo has 732 files, an event-mesh vocabulary in five of them, and **zero mentions of the Apache project that calls itself an event mesh**. The topic is not covered elsewhere; this is the first pass at it.

### The boundary, declared by name and not crossed

"Event mesh" names two different things, and this is the only place this guide says so at length:

- **Solace's event mesh** is a vendor's dynamic message routing fabric. It is owned by [solace_platform_guide.md](solace_platform_guide.md) §6, "The Event Mesh: Dynamic Message Routing" (verified: that section begins on line 258 of an 858-line guide). This guide does not re-teach Solace's model, and nothing here should be read as a description of Solace's DMR.
- **Apache EventMesh** is an Apache Software Foundation top-level project: an application-layer runtime that sits in front of a broker and owns semantics. That is what this guide owns.

| Guide | Owns | This guide does not |
|---|---|---|
| [solace_platform_guide.md](solace_platform_guide.md) §6 | Solace's event mesh (dynamic message routing) | Describe, compare or re-derive Solace's routing fabric |
| [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) §10 "The Event Mesh Without Solace" (line 403) | Alternatives to Solace's mesh | Re-rank those alternatives |
| [kafka_alternatives_guide.md](kafka_alternatives_guide.md) | The broker-alternatives landscape (903 lines) | Re-survey the broker alternatives; §13 links to it instead |
| [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §5.6 "Service Mesh vs Integration Mesh vs Event Mesh" (line 423) | The mesh taxonomy | Re-teach the taxonomy; §13 uses its vocabulary |
| [event_stream_processing_guide.md](event_stream_processing_guide.md) | Stream processing | Reframe EventMesh as a stream processor — it is not one |
| [apache_flink_guide.md](apache_flink_guide.md) | Apache Flink | Restate Flink's state, checkpointing or exactly-once machinery |
| [banking/kafka_guide.md](../banking/kafka_guide.md) | Kafka in a bank | Re-teach Kafka's log, ISR or replication model |
| [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) | Messaging-tier DR mechanics | Re-derive queue-manager recovery; §9 asks only what EventMesh's own state does on failover |

### The thesis, stated so it can be tested

**The inversion buys two things.** *Protocol freedom*: an application needs an HTTP client and a CloudEvent, not an MQ client library, not broker credentials, not a consumer group id. *Backend freedom*: the project states "Switching RocketMQ ↔ Kafka is a runtime configuration change; the client API and semantics do not move" (Introduction, read 2026-12-27). Both are real, and both are properties a bare broker cannot give you — a Kafka application is written against Kafka's client, its offsets and its semantics, and moving it is a rewrite.

**The inversion costs one thing, and it is large.** The delivery semantics have to live somewhere, and they now live in EventMesh. That means a control plane with a meta store, a local RocksDB offset store, a delivery-state store, a dead-letter ledger and a fencing-epoch protocol, all of which must be operated by the bank that adopted it. The question for Cymbal Bank is not "is EventMesh faster than Kafka". EventMesh is not a broker, so that question is malformed and §6 is where it is answered honestly by omission of any such number. The question is: **do I want a routing-and-semantics layer I must operate, in front of brokers I already operate, and who maintains it when it breaks at 3am?**

That question is not rhetorical and this guide does not answer it for the reader. §14 states the criteria, §15 prints the case against as strongly as the evidence allows, §16 works it at illustrative numbers, and §17 audits every claim including the ones on the project's own home page.

### The answer a banker would accept, in one paragraph

Apache EventMesh is an Apache-licensed Java runtime that presents an HTTP + CloudEvents 1.0 API to applications and a pluggable write-ahead-log interface to brokers, so that a RocketMQ or Kafka cluster can be swapped without touching application code, and so that subscriptions, offsets, retries and dead-lettering behave the same way regardless of which broker is behind it. It reached Apache top-level-project status by board resolution on 2023-03-22, had its most recent release (v1.12.0) published on 2025-12-29 per the project's download page, has 16 PMC members and 54 committers per its own 2026-11-18 board report, and ships 23 source/sink connectors none of which is IBM MQ, JMS or MQTT. Its documentation describes a v2.0.0 generation — three planes, a security gate, an A2A agent gateway, a rewritten storage SPI — that no release and no tag contains; the newest tag is v1.12.0. It is complementary to a broker, not a substitute for one, and adopting it adds a stateful control plane to the delivery path.

---

## 2. What EventMesh Is: The Broker as a Write-Ahead Log

### The inversion in the project's own words

Four quotations, each read at source on 2026-12-27:

1. "Apache EventMesh is an **application-layer event mesh** that sits between your applications and your messaging backends (Apache RocketMQ, Apache Kafka, …). Applications talk to EventMesh over plain **HTTP using the CloudEvents 1.0 format**; EventMesh talks to the broker on their behalf." — [Introduction](https://eventmesh.apache.org/docs/introduction)
2. "The defining design decision: **the broker is used purely as a write-ahead log (WAL)**. EventMesh itself owns every delivery semantic — subscriptions, offsets, retries, dead-lettering, load balancing." — Introduction
3. "A `202 Accepted` means the event is durably in the backend WAL. The broker is a pure write-ahead log — **all subscription semantics live in the EventMesh runtime**, not the broker." — [Publish & Subscribe](https://eventmesh.apache.org/docs/feature/pubsub)
4. "EventMesh is a **stateless application-layer event mesh** for cloud-native, serverless, and AI-agent workloads: it connects applications to messaging backends (RocketMQ, Kafka, …) through an HTTP + CloudEvents API while owning subscription, offset, and delivery semantics itself — the broker is used purely as a write-ahead log." — [Documentation map](https://eventmesh.apache.org/docs/documentation-map)

There is a tension inside those four sentences, and it is worth naming now because §4 returns to it: (4) calls the mesh **stateless**, and (2) says it **owns every delivery semantic**. Both can be true only in a specific sense — the runtime holds no delivery state *in process memory*; the state lives in a meta store and a local RocksDB (Introduction, "Elastic scale": "The runtime is stateless with respect to delivery — cluster state lives in a meta store and local RocksDB"). That is statelessness in the sense a stateless web tier is stateless because the session store is elsewhere. **It is not statelessness in the sense a bank means when it asks what fails over.** The state is in the deployment; it has just moved out of the JVM heap and into two other systems.

### What EventMesh owns, and what the broker still does

| Concern | Owner after the inversion | Where the docs say so |
|---|---|---|
| Subscription registry (clientId + topic + mode) | EventMesh (`SubscriptionStore`, L2, meta store) | Architecture overview §3; pub/sub |
| Offset tracking per (topic, clientId) | EventMesh (`OffsetStore`, RocksDB local by default) | Architecture overview §3; delivery-reliability |
| Retry schedule and attempt budget | EventMesh (`ReliableDispatcher`) | delivery-reliability |
| Dead-letter ledger | EventMesh (`DeadLetterStore`; meta-backed when clustered) | delivery-reliability; architecture overview §3 |
| Which instance consumes which partition | EventMesh (`PARTITION_OWNED_PULL`, meta CAS + fencing) | architecture overview §3; deployment |
| Load balancing between subscribers | EventMesh | Introduction table; pub/sub distribution modes |
| **Durability of the bytes** | **The broker** | pub/sub: "durably in the backend WAL" |
| **Retention of the log** | **The broker** (the docs never state a retention model of their own) | §6 and §17.6 |

The last two rows are the load-bearing ones. The broker keeps the bytes and — per the broker's own configuration — how long it keeps them. What EventMesh took away from the broker is not storage. It is *semantics*, and semantics are where an operator's knowledge of a system lives.

### The four-layer picture the home page draws

The home page's Architecture block says: "Four decoupled layers — each independently scalable and replaceable. Mix and match connectors, protocols, and event stores to fit your infrastructure." (eventmesh.apache.org, read 2026-12-27.)

Note what the prose actually names: **connectors, protocols, event stores**. That is three. The fourth layer exists only inside the diagram (`/images/diagrams/architecture.svg`), which this pass did not parse as text. The documentation's own structural answer is different again: the Introduction calls the planes **data, control and agent**, and the architecture page repeats those three. So the site's home page advertises four layers and its documentation organises three planes, and the mapping between the marketing diagram and the three-plane model is not written down anywhere I could reach. That is §17.5, flagged rather than reconciled.

What is consistent across both is the fourth thing in the list — the **event store**, i.e. the broker, sitting at the bottom as a replaceable dependency.

### What is genuinely not there

The absence is the design. On the application side there is **no broker protocol at all**:

- No Kafka client library. The quickstart on the home page publishes with `curl -X POST "http://localhost:10105/events/publish?topic=orders"` and a `Content-Type: application/cloudevents+json` header.
- No consumer group. The home page's quickstart says so in a code comment: "# Subscribe — clientId + topic + mode (no consumer groups: # EventMesh tracks offsets itself)".
- No broker credentials in application space. The Introduction's client-simplicity row: "An app only needs an HTTP client and CloudEvents. No MQ client libraries, consumer groups, or broker credentials in application space."
- No broker wire format. Internally every event is converted into a single frame type, `EventMeshFrame`; the pub/sub page: "Internally the runtime converts every event into a single frame type (`EventMeshFrame`, `eventmesh-common/.../wire/`) that flows through the whole pipeline".

A bank's integration architect should feel two ways about this at once. The application team stops needing to know what a broker is, which is genuinely valuable for a 240-service estate with mixed skills. And the platform team now owns a component whose failure modes (offsets, retries, fencing, DLQ) are the failure modes it used to inherit from the broker's implementation, which were at least documented in one place by one vendor for a decade. §5 and §9 are where those failure modes are enumerated.
## 3. The Lineage: From 2019 to a 2.0 That Has Not Shipped

The project's life has four phases that are worth keeping apart, because the marketing site blurs them: a pre-Apache repository, an incubation that lasted two years, a top-level project that released on a roughly annual cadence, and a documented v2.0.0 generation that exists in documentation only.

### The dated timeline

Every date below was read at source during this pass; where sources disagree, all of them are printed.

| Date (source) | Event | Source read 2026-12-27 |
|---|---|---|
| 2019-09-16 | Repository `apache/eventmesh` created on GitHub | GitHub REST API `repos/apache/eventmesh` (`created_at: 2019-09-16T03:04:56Z`) |
| 2020-08-20 | GitHub release page `v1.0.0` (pre-incubation; not on the ASF download page) | GitHub releases API |
| 2020-09-16 / 2020-11-11 | GitHub release pages `v1.1.0`, `v1.1.1` | GitHub releases API |
| **2021-02-18** | **Project enters incubation** — the podling status page's news entry reads "2021-02-18 Project enters incubation." | incubator.apache.org/projects/eventmesh.html |
| 2021-08-10 · 2021-08-11 · 2021-07-08 | **v1.2.0-incubating** — incubation page · download page · ASF releases feed | three sources, three dates |
| 2021-12-27 · 2021-12-28 · 2021-12-29 | **v1.3.0-incubating** | incubation page · download page · ASF releases feed |
| 2022-03-19 · 2022-03-20 · 2022-03-30 | **v1.4.0-incubating** | incubation page · download page · ASF releases feed |
| 2022-07-03 · 2022-07-04 · 2022-06-25 | **v1.5.0-incubating** | incubation page · download page · ASF releases feed |
| 2022-08-31 · 2022-09-01 · 2022-08-31 | **v1.6.0-incubating** | incubation page · download page · ASF releases feed |
| 2022-12-05 · 2022-12-04 · 2022-11-19 | **v1.7.0-incubating** | incubation page · download page · ASF releases feed |
| 2023-01-30 · 2023-01-29 · 2023-01-29 | **v1.8.0-incubating** | incubation page · download page · ASF releases feed |
| **2023-03-22** | **Board resolution: "Establish the Apache EventMesh Project"**, Special Order 7C, "approved by Unanimous Vote of the directors present" | apache.org/foundation/board/minutes/EventMesh.html, 22 Mar 2023 entry |
| 2023-04-19 | First TLP board report: "founded 2023-03-22 (21 days ago) There are currently 42 committers and 14 PMC members" | same minutes index, 19 Apr 2023 entry |
| 2023-07-04 | **v1.9.0** — first release with no `-incubating` suffix | download page; ASF releases feed agrees |
| 2023-12-25 · 2023-12-24 | **v1.10.0** | download page · ASF releases feed |
| 2024-12-30 | **v1.11.0** | download page; ASF releases feed agrees (GitHub release page says 2024-12-23) |
| 2025-12-29 · 2025-12-30 | **v1.12.0**, the latest release | download page · ASF releases feed and GitHub releases API |
| — | **No v2.0.0 release and no v2.0.0 tag.** Newest tag: `v1.12.0` (tags API returns `v1.12.0`, `v1.12.0-rc2`, `v1.12.0-rc1`, `v1.11.0`, `v1.11.0-rc1`) | GitHub tags API |

### The graduation: the resolution text is verifiable, and it is dated 2023-03-22

This pass found the resolution. The board-minutes index that the brief pointed at (`whimsy.apache.org/board/minutes/eventmesh.html`) 301-redirects to `apache.org/foundation/board/minutes/eventmesh.html`, and the lowercase path returns 404 — the page is served as **`EventMesh.html`**, capital E and M. That is worth recording because it is the kind of thing that makes a citation uncheckable for the next reader.

The resolution's operative clauses, quoted from the 22 Mar 2023 entry:

> "WHEREAS, the Board of Directors deems it to be in the best interests of the Foundation and consistent with the Foundation's purpose to establish a Project Management Committee charged with the creation and maintenance of open-source software … related to a fully serverless platform used to build distributed event-driven applications;
> …
> RESOLVED, that all responsibilities pertaining to the Apache Incubator EventMesh podling encumbered upon the Apache Incubator PMC are hereafter discharged.
> Special Order 7C, Establish the Apache EventMesh Project, was approved by Unanimous Vote of the directors present."

The resolution appoints 14 initial PMC members — "Eason Chen, Junping Du, Von Gosling, Du Heng, XiaoShuang Li, Weiqiang Liang, Alex Luo, Justin Mclean, Jean-Baptiste Onofré, Francois Papon, Wenjun Ruan, ShannonDing, Xue Weiming, Yuwei Zhu" — and nominates Eason Chen as Vice President, Apache EventMesh. Those 14 names are the same 14 accounts the ASF committees feed dates 2023-03-22, which is a clean cross-check; the feed's other two members were added later (§12).

The committee was therefore established on **2023-03-22**, not "March 2023" as a month-only reading would suggest, and the incubator's own page dates the podling to 2021-02-18. Incubation to graduation: 2021-02-18 → 2023-03-22, **2 years 32 days**.

### The one-day discrepancies, and the ones that are worse than one day

| Release | Download page | Incubation status page | ASF releases feed | Spread |
|---|---|---|---|---|
| 1.2.0-incubating | 2021-08-11 | 2021-08-10 | 2021-07-08 | **34 days** |
| 1.3.0-incubating | 2021-12-28 | 2021-12-27 | 2021-12-29 | 2 days |
| 1.4.0-incubating | 2022-03-20 | 2022-03-19 | 2022-03-30 | 11 days |
| 1.5.0-incubating | 2022-07-04 | 2022-07-03 | 2022-06-25 | 9 days |
| 1.6.0-incubating | 2022-09-01 | 2022-08-31 | 2022-08-31 | 1 day |
| 1.7.0-incubating | 2022-12-04 | 2022-12-05 | 2022-11-19 | 16 days |
| 1.8.0-incubating | 2023-01-29 | 2023-01-30 | 2023-01-29 | 1 day |
| 1.9.0 | 2023-07-04 | — | 2023-07-04 | 0 |
| 1.10.0 | 2023-12-25 | — | 2023-12-24 | 1 day |
| 1.11.0 | 2024-12-30 | — | 2024-12-30 | 0 (GitHub release page: 2024-12-23) |
| 1.12.0 | 2025-12-29 | — | 2025-12-30 | 1 day |

The brief for this pass flagged two one-day discrepancies (1.12.0 download 2025-12-29 vs source feed 2025-12-30; 1.8.0 download 2023-01-29 vs incubation page 2023-01-30). Both reproduce. The wider finding is that **the three sources never agree for the incubating releases**, with a worst case of 34 days on 1.2.0-incubating, and the incubation status page's dates are consistently the *earliest* of the three except for 1.7.0. The plausible explanation — release vote date, artifact publication date, and ASF-recorded release date are three different events — is **not stated anywhere on any of the pages**, so it stays a hypothesis. What an auditor can rely on is the download page, which is the project's own published release table; what a project-planning document should not do is quote the ASF feed and the download page in the same table without a footnote.

### Cadence, measured

Using the download page dates: 2023-07-04 (1.9.0) → 2023-12-25 (1.10.0) = 174 days; → 2024-12-30 (1.11.0) = 371 days; → 2025-12-29 (1.12.0) = 364 days. From 1.7.0 (2022-12-04) to 1.12.0 (2025-12-29) is 1,121 days over 5 releases, an average of **224 days**. The last three intervals are 174, 371 and 364 days: the project has settled into **one release a year**, published in the last week of December, three years running. For a bank this matters less as a criticism than as a planning input: if a defect is fixed on the branch and not backported, the next chance to consume the fix through a supported artifact may be eleven months away.

---

## 4. Architecture: Three Planes, One Deployable, Several Stores

All of this section is from the [Architecture overview](https://eventmesh.apache.org/docs/architecture/overview) and the [Introduction](https://eventmesh.apache.org/docs/introduction), both docs set `Version: v2.0.0`, read 2026-12-27.

### The three planes

| Plane | What lives there | Where the state is |
|---|---|---|
| **Data plane** | publish, subscribe, poll, ACK, push (long-poll / SSE / WebSocket), request-reply; implemented in `eventmesh-runtime` around "a single internal frame type (`EventMeshFrame`)" | none in the plane itself — offsets in the offset store |
| **Control plane** | "everything stateful: subscriptions, sessions, offsets, dead-letter and A2A task records, each behind a typed store (L1 local / L2 cluster-shared / L3 durable)" | meta store (Nacos today) + local RocksDB |
| **Agent plane** | the A2A gateway: a task lifecycle `submitted → working → completed \| failed \| canceled` mapped onto the same pub/sub substrate | `TaskStore` (L3), `AgentCardRegistry` (L2) |

The architecture page adds the sentence that closes the loop on §2's stateless/stateful tension: "The runtime keeps no delivery state in memory. Every piece of cluster-visible state lives behind one of the storage SPI interfaces." Then it classifies those stores:

| Level | Purpose | Examples | Stores |
|---|---|---|---|
| **L1 — local-only** | per-instance delivery hints, cheap to recompute | `OffsetStore` (RocksDB or local KV) | Local file / memory |
| **L2 — cluster-shared** | subscriptions, sessions, agent cards | `SubscriptionStore`, `SessionStore`, `AgentCardRegistry` | Meta store (Nacos; "Consul/ETCD/ZK are SPI work") |
| **L3 — durable-egress** | dead-letter, task records | `DeadLetterStore`, `TaskStore` | Meta store with CAS + fencing epoch |

Read the Store column of that table again: **L3 is described as "durable-egress" and it is stored in the meta store.** The dead-letter ledger of a clustered deployment is therefore held in the same system as the subscription registry. §16 does the arithmetic on what that means when a subscriber is down for an hour at peak; the design point is that the meta store in a clustered EventMesh is not a configuration store in the ordinary sense — it is on the record path.

### One process, three ports

| Port | Server | Notes (deployment page) |
|---|---|---|
| **10105** | Traffic HTTP | `/events/*`, `/session/*`, `/agent/*`, legacy `/eventmesh/*` |
| **10106** | Admin HTTP | `/admin/*` + `/metrics` (Prometheus); token-guarded, fail-closed |
| **10107** | WebSocket, **opt-in** | `-Deventmesh.ws.port=10107`; disabled by default (`eventmesh.ws.port` default `-1` per the pub/sub page) |

"**One process per instance**, launched by `bin/start.sh` or the Docker image; traffic and admin HTTP are on separate ports so data and management never interfere." (Introduction.) The connector runtime is a **separate** process — `eventmesh-connector-runtime` — and "talk[s] to the runtime over the same HTTP + CloudEvents contract — a misbehaving connector cannot poison the data plane" (Introduction; repeated verbatim in substance on the architecture page).

### Multi-instance: opt-in, and fenced

The default is single-instance. From the deployment page:

| Mode | Default | What it does | Requires |
|---|---|---|---|
| `LOCAL_STICKY_PULL` | **Yes** | "Every instance polls every partition of every subscribed topic" | Nothing — "the single-instance default" |
| `PARTITION_OWNED_PULL` | No | "Each instance owns a strict subset of partitions (Meta CAS + fencing); no duplicate consumption" | A meta store |

Two sentences from the two pages that an operator should keep side by side. The architecture page: "For partition-owned delivery, the runtime implements the `PARTITION_OWNED_PULL` topology (`#5309`): each topic partition is owned by exactly one runtime, the owner drives the offset, and ownership transfers are epoch-protected. The owner drives the offset because the storage SPI itself does not know what is consumed." The deployment page adds the failure discipline: "An **unknown meta type fails fast at boot** in cluster mode (no silent in-memory isolation)."

And the coordination mechanism, stated plainly as a rejection of consensus software: "State changes propagate through a **prefix-watch** pattern on the meta store … That keeps the cluster eventually consistent without inventing a Raft implementation." (Architecture overview §3.) That is an honest, economical design choice, and it also tells the reader what the failure domain is: consistency is eventual, evented through Nacos watches, and the fencing epochs are the correction mechanism when two owners briefly believe they own a partition. The deployment page's known-limitations list already concedes the shape of the problem: "Nacos watch timing can fluctuate under churn; multi-instance watch-suite runs are occasionally flaky (timing, not correctness)."

### The security gate: opt-in, and off by default

The home page advertises "mTLS, OAuth2, and RBAC built-in" plus "audit logging, and rate limiting". The architecture page describes the actual mechanism, and the words matter:

> "Until 2026 the runtime had no consistent multi-tenant gate. ACL was per-filter and easy to miss, rate limits were topic-only, and there was no audit trail. Issue **#5304** added an **opt-in unified gate** that you can wire to the three ingress points (HTTP, A2A HTTP, Connector admin)."

The gate's own flow diagram contains the line that decides the question: "QuotaManager (per-tenant) … resources: CONNECTIONS | SUBSCRIPTIONS | THROUGHPUT | BACKLOG … **per-tenant counter; default = UnlimitedQuotaManager (no enforcement)**". And the design point is stated as a policy in bold: "**Opt-in, not opt-out.** A `null` gate is a legacy behaviour. New deployments are expected to install a `TenantQuotaManager` and a custom `AuditSink`."

So the correct reading of the home page's security row is: the *components* exist — a filter chain (TokenAuth, Signature, AclFilter), a per-tenant quota manager over four resources, an audit sink with `LoggingAuditSink` as the default — and the *enforcement* does not, until an operator installs it and wires it at three call sites (`UniHttpServer#withSecurityGate`, `A2AGatewayHttpHandler#withSecurityGate`, `ConnectorScheduler#withSecurityGate`). The deployment page's production checklist says the same thing as an unchecked box: "Install a `SecurityGate` (auth tokens + ACL + quota + audit) for the traffic plane". "Built-in" is a fair word for the code; "enforced" would not be.

### The agent plane's maturity mark, which is three different things

The same capability carries three different status words on three pages of the same documentation set, all read on 2026-12-27:

| Page | Mark |
|---|---|
| Introduction, "The three planes" | A2A gateway **"(Beta)"** |
| Architecture overview §5 | "The protocol is **Experimental** (see capability status table)" |
| Protocols page, wire-protocol table | A2A (Agent-to-Agent) — **Experimental** |
| README capability status table (the page that calls itself the single source of truth) | A2A / Agent Gateway — **Beta** |

Two Beta marks, two Experimental marks, and the document that both the documentation map and the protocols page designate as "the single source of truth" says Beta while the architecture page — the same page family as the documentation map — says Experimental. This is recorded as a contradiction in §17.4 and not resolved here, because resolving it would mean picking a side the project has not picked.

### The module list, and the one name that is a repo that does not exist

The architecture page's repository tree lists, among others: `eventmesh-runtime`, `eventmesh-storage-plugin/` (`eventmesh-storage-api` plus backends), `eventmesh-connector-plugin/`, `eventmesh-connector-runtime`, `eventmesh-protocol-plugin/` (`eventmesh-protocol-api`, `cloudevents`, `meshmessage`, `grpc`, `a2a`), `eventmesh-spi`, `eventmesh-common`, `eventmesh-sdks`, `eventmesh-examples`, `eventmesh-architecture-guard`, `eventmesh-agent`. The GitHub contents API on the default branch (`develop`, read 2026-12-27) confirms those names and adds `eventmesh-agent-plugin`, `eventmesh-agent-runtime`, `connector-ha-drill`, `deploy`, `docs`, `docker`, `resources`, `tools`. The `eventmesh-agent-plugin` and `eventmesh-agent-runtime` modules are in the repo and were not in the architecture page's tree — a small sign of how fast the documentation is moving relative to the code.

One sentence on the architecture page does not survive a check: "The `eventmesh-connector-plugin` repo contains 24 plugin implementations". There is no `eventmesh-connector-plugin` repository in the ASF repositories feed (`/tmp/asf_repositories.json`, read 2026-12-27, lists `eventmesh`, `eventmesh-catalog`, `eventmesh-dashboard`, `eventmesh-go`, `eventmesh-site`, `eventmesh-workflow`), and `eventmesh-connector-plugin` is a **module inside the monorepo**. The count is also wrong: see §7.
## 5. Delivery Semantics: Subscriptions, Offsets, Retries and the DLQ

### The subscription is the unit, and there is no consumer group

From the [Publish & Subscribe](https://eventmesh.apache.org/docs/feature/pubsub) page (read 2026-12-27): "A subscription binds a **clientId** to a **topic** with a **distribution mode**. There are **no consumer groups** — EventMesh tracks offsets per (topic, clientId) itself."

Three sources agree on this, including the home page, which prints it inside a `curl` example as a comment: "# Subscribe — clientId + topic + mode (no consumer groups: # EventMesh tracks offsets itself)". Verified because the brief asked whether the docs contradict the home page here: **they do not.** The absence of consumer groups is stated on the home page and on the pub/sub page in the same words.

The v2.0.0 distribution modes, quoted from the pub/sub table:

| Mode | Semantics | When to use (project's words) |
|---|---|---|
| `LOAD_BALANCE` | "Each message goes to exactly **one** subscriber, round-robin" | "Queue-like work distribution" |
| `BROADCAST` | "**Every** subscriber receives every event" | "Cache invalidation, config fan-out" |
| `MULTICAST` | "Per-subscriber `CloudEventFilter` predicates decide delivery" | "Selective interest within one clientId group" |

Mode constants live at `org.apache.eventmesh.runtime.subscription.DistributionMode`. The brief for this pass named four modes — BROADCAST / UNICAST / LOAD_BALANCE / CLUSTERING. The v2.0.0 pub/sub page lists **three** — LOAD_BALANCE, BROADCAST, MULTICAST — and I did not find `UNICAST` or `CLUSTERING` on any page reached in this pass. Recorded as such in §17.6; this guide does not assert that the older names existed, only that they are not in the current documentation it could read.

`LOAD_BALANCE_STICKY` appears once, in the delivery-reliability page, as an ordering hint: "subscribers must be idempotent (dedupe on event id, or use `LOAD_BALANCE_STICKY`-style ordering per key and business-level idempotency keys)". It is not in the mode table. Another instance of the same documentation-set drift.

### The contract: at-least-once, with the offset as the only progress marker

The delivery-reliability page opens with the heading "The contract: at-least-once" and a four-step description that is worth reproducing nearly whole because it is the mechanism:

> "1. The runtime dispatches an event to a subscriber and records an **in-flight delivery** (persisted in a `DeliveryStateStore`, RocksDB by default).
> 2. The subscriber processes it, then **ACKs** (`POST /events/ack` with the `deliveryId`, or auto-ACK by returning from an SDK handler).
> 3. The ACK advances the subscriber's offset — **the only thing that ever advances it**.
> 4. No ACK within the timeout → the runtime **retries** with exponential backoff (+ jitter); after the attempt budget the event goes to the **dead-letter queue (DLQ)**."

The rules that follow are unusually precise for a marketing-adjacent project, and they are the reason this guide treats the implementation as serious engineering:

- `POST /events/ack` returns `200 {"status":"acked"}` or **`404` for an unknown or already-acked id**.
- "The offset advances on ACK **exactly once**; double-ACK is a no-op."
- "The backend broker is ACKed only after the subscriber ACKs (RocketMQ 5.x POP 'deferred broker ACK'), so a crash between poll and ACK is covered by broker-side redelivery — not message loss."

The default retry policy is stated with its constants: "**Backoff**: exponential from 1 s, capped at 16 s, ±20 % jitter … **Attempt budget**: 6 attempts (initial + 5 retries) by default." Terminal failure writes to the DLQ ledger (`DeadLetterStore`, "meta-backed when clustered") and "the delivery retired". Operators reach it through `GET /admin/dlq/browse?topic=…&max=…` and `POST /admin/dlq/replay?topic=…&max=…`.

Crash recovery is described with the method names, which is the kind of citation that survives a code review: "On boot the runtime replays the persisted in-flight records (`UniRuntime.alignPullOffsetsToAck` + `ReliableDispatcher.recover())`". The three rules: a decodable record is re-dispatched with its attempt counter preserved; an undecodable (legacy/corrupt) record is retired *without* advancing the offset and "backend redelivery bounds it"; recovery is idempotent. Then the sentence that is the honest part:

> "The one thing recovery never does is _pretend the absent client ACKed_: that would convert an unacknowledged delivery into acknowledged progress and skip the event (the bug class fixed by issue #5379)."

A project that documents its own worst bug class by issue number is a project whose failure modes have been thought about. It is also a project whose failure modes have been *found in production-shaped conditions* — which is the same fact seen from the other side.

### Fencing: what happens when ownership moves mid-delivery

"When several instances run with a meta store, each topic partition is owned by exactly one instance (`PARTITION_OWNED_PULL`). If ownership moves while a delivery is in flight, the old owner's ACK is fenced: it raises `StaleOwnerException`, writes nothing, and the broker redelivers to the new owner." (delivery-reliability, "Multi-instance fencing".)

That is the correct design. It is also the fourth mechanism in this guide that a bank has to be able to explain to an auditor: a stale owner that receives an ACK and *declines to write it* because its epoch is behind. It works only if the meta store's CAS behaves, and the failure matrix already tells you what happens when it does not: "Meta unreachable during DLQ record → store throws; dispatcher keeps delivery in flight → WARN logs → Retry succeeds once Meta heals; records are idempotent."

### The delivery failure matrix, and what an operator is expected to do about it

| Scenario | Behaviour (project's words) | Visible signal | Recovery |
|---|---|---|---|
| Local disk full (RocksDB offset/state write fails) | "write returns `false` / throws" | `offsetWriteFailures` counter; `pendingDeliveries` stops dropping | "Free disk; deliveries stay in flight and retry" |
| Meta unreachable during DLQ record | "store throws; dispatcher keeps delivery in flight" | WARN logs | "Retry succeeds once Meta heals" |
| Push write failure (SSE/WS) | "connection pump **nacks** the dispatcher" | re-delivery counter | "Event re-dispatched immediately" |
| Process `kill -9` | "WAL + persisted delivery state survive" | — | "Boot recovery re-dispatches in-flight records" |

Read the first row as an operator: **disk full on the runtime does not fail a publish and does not drop a message — it stops progress.** That is the right choice and it converts a data-loss incident into a capacity incident. It also means the runway is measured in the size of the in-flight window, which is the number §16 computes.

### The home page's three-way guarantee claim, tested

The home page states: "**At-least-once, at-most-once, and exactly-once** delivery semantics. Event store with retry, dead letter queue, and transaction support." Four claims in two sentences, and they do not all survive:

| Claim | Evidence found | Verdict |
|---|---|---|
| **At-least-once** | The contract, stated as a heading, with ACK tracking, retries, DLQ and boot recovery | **Supported** |
| **At-most-once** | Documented, but only for one feature: request-reply. "Late replies are dropped, so at-most-once per request — do not use it where at-least-once is required." (pub/sub page). No other at-most-once path is documented | **Supported for request-reply only**; the home page's placement implies a general mode |
| **Exactly-once** | **Not found.** The word "exactly" appears in delivery-reliability only as "The offset advances on ACK **exactly once**; double-ACK is a no-op" — which is idempotence of an offset write, not end-to-end exactly-once delivery. No idempotent-producer, transactional-consumer, or two-phase mechanism appears on any page read (introduction, architecture, delivery-reliability, pub/sub, streaming, protocols, storage-spi, deployment, documentation map, README capability table) | **Unsupported by the documentation** |
| **"transaction support"** | No transaction mechanism found in any page read. No XA, no exactly-once sink, no transactional producer documented | **Unsupported by the documentation** |

**The guide says this flatly: the documentation's own contract is at-least-once, and it requires subscribers to be idempotent. There is no exactly-once mechanism documented anywhere I could reach, and this guide will not invent one.** A bank that buys EventMesh expecting Kafka-style "exactly-once from producer to consumer" will not find it; what it will find is a runtime that will redeliver until someone ACKs, which is the correct primitive to build idempotent consumption on and is not the same thing.

---

## 6. The Storage SPI: Memory, RocketMQ and Kafka as Interchangeable WALs

This section tests the thesis where it is most load-bearing. "The broker is a write-ahead log" is a claim about an interface, and the interface is `MeshStoragePlugin`.

### The SPI and the TCK

From the [Storage SPI](https://eventmesh.apache.org/docs/feature/storage-spi) page (read 2026-12-27):

- "`MeshStoragePlugin` (in `org.apache.eventmesh.api.storage`) is the unified storage SPI every backend implements. The 7 capabilities are sub-interfaces of `StorageCapabilities` (same package). A plugin **declares** a capability by listing it in its `implements` clause. A caller **detects** a capability with `instanceof`."
- Three capabilities are **universal** and mandatory: `TopicManagement`, `PartitionAssignment`, `ExplicitOffsetCommit`. Four are optional: `EndOffsetQuery`, `AlignPullOffset`, `DeferredPopAck`, `LiteTopic`.
- There is no load-time capability declaration: "`StorageCapabilities` is a **marker interface system**, not a Java SPI attribute." A plugin simply implements the sub-interface; the TCK checks it. The page files a load-time gate under future work (issue #5342).
- "The `MeshStoragePluginTCK` (JUnit 5 abstract base class) verifies the plugin actually implements every capability its test class declares in `expectedCapabilities()`", and each backend "ships a `*MeshStoragePluginTCKTest` class".

This is a well-specified SPI contract with a conformance suite, and the capability matrix is the single most useful page in the whole documentation set:

| Capability | Universal? | Kafka | RocketMQ 4.x | RocketMQ 5.x | Memory |
|---|---|---|---|---|---|
| TopicManagement | yes (U) | Y | Y | Y | Y |
| PartitionAssignment | yes (U) | Y | Y | Y | Y |
| ExplicitOffsetCommit | yes (U) | Y | Y | Y | Y |
| EndOffsetQuery | no (Kafka) | Y | N | N | Y |
| AlignPullOffset | mixed | Y | Y | N | Y |
| DeferredPopAck | R5 only | N | N | Y | Y |
| LiteTopic | R5 only | N | N | Y | Y |

Two things follow for a bank that evaluates "switch RocketMQ for Kafka as a configuration change":

1. **The swap is real at the API layer and asymmetric at the capability layer.** `LiteTopic` and `DeferredPopAck` are RocketMQ 5.x-only; `EndOffsetQuery` is Kafka-only. The at-least-once mechanism the delivery-reliability page relies on ("broker-side redelivery" via POP deferred ACK) is a RocketMQ 5.x capability that Kafka does not have — on Kafka the runtime relies on `AlignPullOffset` plus its own offset store instead. So the guarantee holds across both, but **by different mechanisms with different failure windows**, and an incident runbook cannot copy across backends.
2. **The Memory backend advertises all seven capabilities** — it is the only one that does. That is a useful fact when reading the home page's "a zero-dependency in-memory WAL by default": the default is the most capable on paper and the least durable in practice.

### The backends that exist

The architecture page names three: "backends: `eventmesh-storage-rocketmq`, `eventmesh-storage-rocketmq5`, `eventmesh-storage-kafka`". The capability matrix adds a fourth, **Memory**, and the README's capability table names it too: "Memory storage (default) | **Beta** | Zero-dependency dev/CI/quick-start backend (`docker run apache/eventmesh` with no broker); **state is process-local — not for production** | Switch `EVENTMESH_STORAGE_TYPE` to kafka / rocketmq / rocketmq5".

That row is the most important line in the README for anyone reading the home page. The home page headlines "a zero-dependency in-memory WAL by default, with Apache RocketMQ (4.x / 5.x) and Apache Kafka backends for production" — the word "for production" is doing exactly the work the README makes explicit. Default is not production. The home page and README agree in substance; the home page's "High-Throughput Eventing" heading is what makes the sentence read as an endorsement of the default.

Backend selection is an environment variable: `EVENTMESH_STORAGE_TYPE=kafka | rocketmq | rocketmq5`, with `EVENTMESH_KAFKA_NAMESRV` as the Kafka address. The architecture page adds the classpath rule: "The runtime boots a backend only if its class is on the classpath", and per-backend settings are isolated ("`eventmesh.storage.rocketmq.namesrvAddr` is **not** visible to a Kafka backend"). The deployment page's runbook has the corresponding failure: "Boot: `no MeshStoragePlugin for '<type>'` → Storage type / plugin jar → Set correct `EVENTMESH_STORAGE_TYPE`; ensure the storage plugin jar is on the classpath".

### What an operator must know when switching — and what the docs do not say

What the docs answer:

| Question | Answer | Source |
|---|---|---|
| How do I select a backend? | `EVENTMESH_STORAGE_TYPE` + backend address env vars, or `-D` properties | deployment page |
| What happens if the backend class is missing? | Boot error `no MeshStoragePlugin for '<type>'` | deployment runbook |
| What if the topic does not exist? | Boot error `topic not exist` (CODE 17), fix: "Pre-create the topic (4+ queues)" when `autoCreateTopicEnable=false` | deployment runbook |
| Do offsets persist across restart? | Yes, local RocksDB at `eventmesh.offset.path`; "Offsets persist (RocksDB) and in-flight deliveries re-dispatch on boot (at-least-once) — no lost window" | deployment, upgrade/rollback |
| Is there a remote offset tier? | Opt-in: "`-Deventmesh.offset.meta=true` … local RocksDB is the default deliver/ack progress layer because the rocketmq5 backend gets broker-side at-least-once via POP"; `-Deventmesh.offset.meta=true` is described as "opt-in remote offset tier" | deployment |
| Does a patch upgrade change the offset format? | "the RocksDB offset/state format is unchanged across patch releases" | deployment, upgrade/rollback |

What the docs do not answer, and this guide will not invent:

- **Retention.** No page states a retention period, a retention configuration key, or a default for the WAL. Retention is delegated to the broker and configured there, but no page says so in those words. A bank designing a replay window for a dispute or a reconciliation will not find the answer in the EventMesh docs; it must get it from the broker's own documentation and then ask whether EventMesh's offset semantics let it use it. (Recorded in §17 as an open item.)
- **Consumer-side replay / rewind.** The only replay documented is DLQ replay (`POST /admin/dlq/replay`). I did not find any documented "seek to offset N", "reset consumer group", or "replay the last 24 hours" facility for a subscriber. Since offsets are keyed per (topic, clientId) and "the ACK … is the only thing that ever advances it", the rewind primitive — if one exists — is not on the pages read.
- **Topic/namespace mapping.** No page describes how an EventMesh topic name maps to a Kafka topic or a RocketMQ topic beyond the topic string itself (the runbook's "Pre-create the topic (4+ queues)" implies a 1:1 name mapping and no prefix scheme). No naming convention, no tenant prefix, no per-environment namespace is documented.
- **Disaster recovery of the WAL.** Nothing on these pages describes cross-site replication of the log, whether the brokers' own replication is sufficient, or what RPO that implies. That question is the brokers' — §13 links [kafka_alternatives_guide.md](kafka_alternatives_guide.md) and §9 links [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) rather than re-deriving it — but a reader who bought the "the broker is only a WAL" framing might reasonably assume the mesh had something to say about the log's survival. It does not.

The honest summary of §6: **the WAL abstraction is real, tested by a TCK, and asymmetric in a way that matters at 3am.** Swapping RocketMQ for Kafka is a configuration change for the *application* and a re-derivation of the failure matrix for the *operator*. That is a genuine achievement and it is not "no change".

---

## 7. The Connector Model and the Runtime Boundary

### What a connector is, in the project's words

"A connector is a long-running process that copies events between EventMesh and an external system (Kafka topic, Slack channel, MySQL table, S3 bucket, HTTP endpoint, MCP tool, ChatGPT prompt, …)." (architecture overview §6, read 2026-12-27.)

The model is source/sink, described by an immutable, validated descriptor: "`ConnectorDef` is the immutable, validated description of one connector: `id`, `className`, `mode` (`source` / `sink` / `source-sink`), `topic`, `clientId`, `sinkClass`. New fields are added via the `ConnectorDef.Builder` — never by setter injection." Lifecycle is owned by `ConnectorScheduler` ("`init → start → stop`") and it "registers each connector against the SecurityGate. A misconfigured connector is rejected **before** the JAR is loaded, so a plugin bug cannot take down the runtime." Definitions are managed through `/admin/connectors` (CRUD).

The process boundary is stated twice, identically in substance:

- Introduction: connectors "run in a _separate_ process (`eventmesh-connector-runtime`) and talk to the runtime over the same HTTP + CloudEvents contract — a misbehaving connector cannot poison the data plane."
- Architecture §6: "Connectors talk to the runtime over **HTTP + CloudEvents**, never in-process. They can be deployed, scaled, and restarted independently."
- And the architecture guard enforces it: "`eventmesh-connector-plugin/*` plugins may not depend on `eventmesh-runtime`; they only see the CloudEvents HTTP contract." (architecture overview §7).

This is the best-argued design decision in the project after the SQL inversion itself. A connector that talks HTTP+CloudEvents is a normal service: it fails, restarts, and loses nothing the mesh's at-least-once machinery does not already re-deliver. The deployment page's separate-existence proof is a container: `docker run -e EVENTMESH_RUNTIME_URL=http://runtime:10105 eventmesh-connector:uni`.

### The actual inventory, verified two ways

The docs' own connector matrix (raw `docs/feature/connectors/README.md` from the `develop` branch, read 2026-12-27) lists **23 plugins**, every one source **and** sink:

Kafka · RocketMQ 4.x · RabbitMQ · Pulsar · Pravega · HTTP · Knative · OpenFunction · Spring · JDBC · Canal (MySQL CDC) · MongoDB · Amazon S3 · File · Redis · Prometheus · ChatGPT (OpenAI) · MCP · DingTalk · Lark/Feishu · Slack · WeChat Official Account · WeCom

The GitHub contents API on `eventmesh-connector-plugin` (default branch `develop`, read 2026-12-27) returns **24 directories**: the 23 above plus `eventmesh-connector-api`, which is the source/sink SPI module, not a plugin:

`eventmesh-connector-api` · `canal` · `chatgpt` · `dingtalk` · `file` · `http` · `jdbc` · `kafka` · `knative` · `lark` · `mcp` · `mongodb` · `openfunction` · `pravega` · `prometheus` · `pulsar` · `rabbitmq` · `redis` · `rocketmq` · `s3` · `slack` · `spring` · `wechat` · `wecom`

**The count discrepancy reconciles exactly, and here it is:**

| Source | Figure | Read 2026-12-27 |
|---|---|---|
| Home page | "20+" connectors | eventmesh.apache.org |
| Introduction, feature table | "23 source/sink plugins in a separate process" | docs/introduction |
| Deployment page | "Connectors (23 source/sink plugins: Kafka, JDBC, MongoDB, S3, DingTalk, Slack, WeChat, Lark, ChatGPT, MCP, Prometheus, …)" | docs/feature/deployment |
| Documentation map | "a per-plugin guide for all 23 shipped plugins" | docs/documentation-map |
| Connector matrix (docs) | 23 rows | docs/feature/connectors/README.md |
| Repo module list | 24 directories, 23 of them plugins | GitHub contents API |
| Architecture page | "`eventmesh-connector-plugin/ // 24+ source/sink connector plugins`" and "contains 24 plugin implementations" | docs/architecture/overview |

**23 plugins plus one `eventmesh-connector-api` module = 24 directories.** The architecture page's "24" is the directory count, not the plugin count; its "24+" is the same error with a plus sign. The home page's "20+" is not wrong, it is stale — and it is the only number a casual reader ever sees. §17.2 records this as an inconsistency, which it is: one documentation set should not publish two different plugin counts on three of its own pages.

### What the inventory does not contain — the finding that matters

Three absences, each verified against both the module list and the docs matrix:

| Absent connector | Why it matters |
|---|---|
| **No IBM MQ connector** | There is no `eventmesh-connector-ibm-mq`, no `…-websphere`, no `…-wmq` module and no row in the matrix. The single most common legacy broker in a large bank's estate has no shipped connector. |
| **No JMS connector** | No JMS/Jakarta Messaging/ZMQ module or row. "Any JMS provider" was never on the list, and no other connector provides a JMS bridge. |
| **No MQTT connector** | No MQTT module or row, which also means no IoT/OT edge path off the shelf. |

Also absent, for completeness: no NATS, no Amazon SQS or Kinesis, no Azure Event Hubs or Service Bus, no Google Cloud Pub/Sub. The matrix's `Client dependency` column shows what each plugin pulls in — `kafka-clients 3.9.0`, `amqp-client 5.22.0` (RabbitMQ), `pulsar-client`, `pravega-client 0.11.0`, `canal.client 1.1.7`, `mongodb-driver-sync 4.11.0`, `redisson`, `aws-sdk-s3`, `rocketmq-client`. So the connector runtime is a JVM process with whatever each plugin's client library drags in: a rabbitmq plugin brings an AMQP client, and one of the three published CVEs (§14) is in that plugin.

Two further notes on the inventory. **RocketMQ appears as the `4.x` connector only** — the matrix row is "RocketMQ 4.x" with `rocketmq-client`; there is no RocketMQ 5.x connector row even though `eventmesh-storage-rocketmq5` exists as a storage backend. And **the connector taxonomy is broad in a different direction**: chat and AI platforms (ChatGPT, MCP, DingTalk, Lark, Slack, WeChat, WeCom) outnumber messaging platforms (Kafka, RocketMQ, RabbitMQ, Pulsar) four to one. That is a statement of where the project's contributors find the interesting work, and it is the same story §11 tells about the 2.0 docs.

### The connector runtime's own maturity mark, which is also contradictory

Two pages of the same documentation tree disagree about both the status and the test coverage. The README's capability table says "Connector Runtime — **Beta** … all 23 plugins fully implemented (no template stubs) with data-loss hardening, and **unit tests covering every plugin**; multi-worker HA via `connector-statefulset-ha.yaml` … verified by the nightly Connector HA drill". The deployment page's Connectors section says "Status: **Experimental** — **only 4 of 23 plugins carry unit tests today**."

Two claims that cannot both be true, in the same documentation tree, on the same day. Either the README's "unit tests covering every plugin" is aspirational while the deployment page's "only 4 of 23" is the count, or one page is stale. This guide does not resolve it; §17.4 prints both. What a bank should take from it either way is that **20 of 23 connector plugins may have no unit test**. That is the number to carry into a design review, and it is the project's own number from its own deployment page. A connector is the component that touches an external system, holds credentials, and runs code written by whoever contributed that plugin. "Bridging to Slack" and "bridging into the core payments ledger" are not the same risk, and the maturity mark does not distinguish them.

The generation-fencing improvement is real and worth a sentence: "Connector definitions … are scheduled by the runtime's `ConnectorScheduler` with **generation fencing** (#5382): every (re)assignment bumps a per-connector generation, and a stale delayed start can never take over a connector running a newer generation." A `connector-statefulset-ha.yaml` exists in `deploy/kubernetes/` (contents API, read 2026-12-27) alongside `connector-configmap.yaml` and `connector-deployment.yaml`, so there are two documented connector topologies: a Deployment and an HA StatefulSet.
## 8. Protocols, Clients and the SDKs

The canonical inventory is the [Protocols & SDKs](https://eventmesh.apache.org/docs/feature/protocols) page, which says of itself that "The canonical inventory of protocols, server-side plugins, and client SDKs, with GA / Beta / Experimental / Legacy status (README table is authoritative)". Read 2026-12-27.

### The wire protocols and their status

| Protocol | Status | Wire format | Replacement |
|---|---|---|---|
| **CloudEvents 1.0 over HTTP** | **GA** | CloudEvents JSON (binary-mode optional) | — |
| **EventMeshFrame** (internal) | **GA** | `org.apache.eventmesh.common.wire.EventMeshFrame` | — |
| A2A (Agent-to-Agent) | **Experimental** | A2A JSON-RPC + SSE | — |
| MeshMessage TCP | **Legacy** | length-prefixed `MeshMessage` bytes | CloudEvents HTTP, or A2A for agent workloads |
| gRPC (CloudEvents + EventMeshMessage) | **Beta** | protobuf over HTTP/2 | CloudEvents HTTP for new clients |
| OpenMessaging API (TCP) | **Legacy** | OMA spec, used by the legacy TCP client only | CloudEvents HTTP client |

The policy summarised on the architecture page (§9) is the cleanest statement of the project's position: "The modern **HTTP + CloudEvents + EventMeshFrame** path is the only path that downstream code should depend on. It is GA. Legacy **TCP** (MeshMessage, OpenMessaging) and the legacy HTTP codec are still supported for backward compatibility but are explicitly marked Legacy and receive only critical bug fixes. gRPC framing is **Beta**: stable, but the API surface may shift."

Two practical consequences a bank should absorb:

1. **gRPC is Beta, not GA.** The v1.12.0 documentation's own feature list says "Rapidly extensible language sdk around **gRPC** protocols" (v1.12.0 docs, read 2026-12-27), and every non-Java SDK is a Beta gRPC-era artefact or a Beta HTTP+CloudEvents artefact. So an estate on the shipped version is, according to the current docs, on a Beta path — for whichever SDK it uses other than Java.
2. **Legacy is being removed, with a horizon.** "Legacy TCP support continues for at least one more minor release. A deprecation warning is logged on every legacy client construction; removal is planned for the next major version (see #5341 follow-up)." If a bank has TCP clients, the removal is scheduled for 2.x, and 2.x is the version that has not shipped.

### The transports that carry the same contract

The [Streaming & Push Transports](https://eventmesh.apache.org/docs/feature/streaming) page (read 2026-12-27) is explicit that transport choice is not a semantic choice:

| Transport | Endpoint | Direction | Port |
|---|---|---|---|
| **HTTP long-poll** | `GET /events/poll` | client-driven | 10105 |
| **SSE** | `GET /events/stream` | server push (one-way) | 10105 |
| **WebSocket** | WS upgrade on the dedicated port | server push, bi-directional | 10107 (opt-in) |

"All three deliver identical CloudEvent payloads and share the same ACK / retry / quota machinery — the only difference is the push direction." The WebSocket client must be configured with `wsUrl` separately — "pointing it at the HTTP port fails the handshake" — which is the sort of detail that costs an afternoon in a lab. Request-reply rides the same pipe: "`POST /events/request` (blocking, returns the reply event or 408) and `POST /events/reply` (correlates on the `emcorrelationid` extension)", and it is the one at-most-once path in the product.

### The SDKs, checked against the repository

| SDK | Path (protocols page) | Status | Verified in repo |
|---|---|---|---|
| Java (CloudEvents) | `eventmesh-sdks/eventmesh-sdk-java/client/cloudevents` | **GA** — "The only modern SDK client" | `eventmesh-sdk-java` present |
| Java (gRPC) | `eventmesh-sdks/eventmesh-sdk-java/client/grpc` | **Beta** | same module |
| Java (TCP) | `eventmesh-sdks/eventmesh-sdk-java/client/tcp` | **Legacy** — "Includes the `openmessage`, `cloudevent`, and `eventmeshmessage` impls" | same module |
| C | `eventmesh-sdks/eventmesh-sdk-c` | **Beta** | `eventmesh-sdk-c` present |
| Go | `eventmesh-sdks/eventmesh-sdk-go` | **Beta** | `eventmesh-sdk-go` present |
| Rust | `eventmesh-sdks/eventmesh-sdk-rust` | **Beta** | `eventmesh-sdk-rust` present |

Verified by the GitHub contents API on `eventmesh-sdks` (default branch `develop`, read 2026-12-27): `build.gradle`, `eventmesh-sdk-c`, `eventmesh-sdk-go`, `eventmesh-sdk-java`, `eventmesh-sdk-rust`, `gradle.properties`. The Introduction's claim — "language SDKs under `eventmesh-sdks/` (Java, Go, C, Rust)" — is confirmed, and the SDKs are **in the monorepo**, not separate repositories, which is worth knowing because `eventmesh-go` exists as a separate ASF repository and is **not** the SDK (it is absent from the protocols page and the SDK directory; its identity is not documented on the pages read, and §17 records it as an unverified repo).

The Java SDK's public surface is deliberately narrowed, and it is a disciplined piece of work: "the Java SDK's public API surface … is restricted to `org.apache.eventmesh.client.cloudevents.CloudEventsClient` … and `org.apache.eventmesh.client.grpc.*`. Anything under `org.apache.eventmesh.client.tcp.*` is marked **Legacy**", and the `io.openmessaging:openmessaging-api` dependency is demoted from `api` to `implementation` "so that modern users (who only depend on the CloudEvents client) do not see OMA types in their classpath". An ArchUnit rule enforces that the modern ingress path does not import legacy wire types.

### "No MQ client libraries in application space" — examined

The claim is true and it is narrower than it sounds. What an application still has to know, all from the pages read:

| The application must still know | Source |
|---|---|
| The **topic name** — a string in the URL: `?topic=orders` | home page quickstart |
| Its **clientId**, which is the identity that owns offsets: "EventMesh tracks offsets per (topic, clientId)" | pub/sub |
| The **distribution mode** — `LOAD_BALANCE`, `BROADCAST` or `MULTICAST` — because it changes who receives the event | pub/sub |
| That **ACK is mandatory** for progress: "the ACK advances the subscriber's offset — the only thing that ever advances it", and that an SDK handler auto-ACKs on return | delivery-reliability |
| That it **must be idempotent**: "subscribers must be idempotent (dedupe on event id … and business-level idempotency keys)" | delivery-reliability |
| The **retry and DLQ contract** — 6 attempts, 1 s→16 s backoff, then DLQ, because that is the budget after which a message stops arriving | delivery-reliability |
| The **payload ceiling** — "Payloads above the frame limit are rejected with `413` up front (no auto-sharding — route large payloads through external storage and event the reference)" | pub/sub |
| Which **instance** to pin polls to, in a cluster: the subscribe response returns `instanceUrl`, "the instance the subscriber should pin subsequent polls to … it is empty when no advertised address is configured" | pub/sub |
| In a clustered deployment, that a `404` from `/events/ack` means "unknown/already-acked" and not "error" | delivery-reliability |

That list is the honest answer to "what does the abstraction actually abstract". It abstracts the *broker*. It does not abstract the *delivery contract*, and the delivery contract is more of an application-level concern than a broker library is: an idempotency key on the event id is a design decision in the application, not a library import. In one respect the abstraction is a real relief — no broker credentials in application space, which is the finding a bank's security function will like most, because it removes a whole class of secret-sprawl. In another respect it moves work: the team that used to write `consumer.poll()` and trust the library now writes an ACK loop and owns its idempotency. That is a fair trade and it is not free, and no page of the documentation admits it is a trade at all.

---

## 9. Deployment, Operations and the Multi-Instance Question

### The three ways to run it

**Docker, one command.** With in-memory storage (home page quickstart): `docker run -d -p 10105:10105 -p 10106:10106 apache/eventmesh`, then `curl http://localhost:10106/admin/health` → `{"status":"UP"}`. With a broker (Introduction, deployment page), the same command plus `-e EVENTMESH_STORAGE_TYPE=kafka -e EVENTMESH_KAFKA_NAMESRV=YOUR_KAFKA:9092` and the tag `apache/eventmesh:latest`.

The image is documented as "a two-stage build (Gradle 8.5 + JDK 21 builder → Temurin 21 JRE runtime, non-root)", and "Storage/protocol plugins are discovered from `./plugin/` by the SPI class loader". From source: `./gradlew :eventmesh-runtime:clean :eventmesh-runtime:dist`, then `bash bin/start.sh`.

**Three deployment modes**, from the deployment page, and the middle one is a real limitation:

| Mode | How to start | What it includes |
|---|---|---|
| **Core Runtime** *(default)* | `bin/start.sh`, Docker image, `EventMeshApplication.main()` | Traffic HTTP, admin plane, WebSocket push (opt-in), connector scheduling. "**A2A gateway and v2 streaming sessions are NOT wired.**" |
| **Session/streaming Runtime** | "Embedder builds the session layer via builders (`withAgentRegistrar` / `withMatchmaker` / `withSessionRouter`) before `start()`" | Everything in core, plus `/session/*` |
| **A2A Gateway** | "Separate launcher wiring `A2AGatewayServer` _(Experimental)_" | `/a2a/tasks*` on their own port |

So the headline "Agent Era" capabilities — A2A and the LLM streaming session layer — **are not started by the default distribution**. The page says it plainly: "The A2A _quota classification_, _auth/ACL/quota gate_ and _HTTP handler_ live in the core module and are exercised by tests, but the default distribution does not start the A2A listener." A reader who reads the home page and then deploys the Docker image will not have an agent gateway. That is §17.7.

**Kubernetes**: verified. GitHub contents API on `deploy/` returns exactly `kubernetes`, and `deploy/kubernetes` returns `README.md`, `connector-configmap.yaml`, `connector-deployment.yaml`, `connector-statefulset-ha.yaml`, `kustomization.yaml`, `namespace.yaml`, `runtime-configmap.yaml`, `runtime-secret.yaml`, `runtime-service.yaml`, `runtime-statefulset.yaml` (read 2026-12-27). The deployment page's description: "Plain manifests live in `deploy/kubernetes/` — runtime **StatefulSet** (PVC-backed RocksDB offsets, `/admin/health` probes, non-root) + connector-runtime **Deployment**, kustomize-ready: `kubectl apply -k deploy/kubernetes`". Edit `runtime-configmap.yaml` and `runtime-secret.yaml` first; "Scaling to `PARTITION_OWNED_PULL` requires the meta keys in `JAVA_OPTS`". **There is no Helm chart**: "A Helm chart and a decision on the legacy operator path (#3327) are planned follow-ups." For a bank whose platform standard is a Helm chart in an internal repository, that is a piece of work, not a configuration.

### Where the state lives, and what fails over

This is the question a bank asks, so it gets a table rather than a paragraph.

| State | Where (documented) | Survives instance kill? | Survives node loss? | Depends on |
|---|---|---|---|---|
| Subscriptions, sessions, agent cards (L2) | **Meta store** (Nacos today) | Yes | Only if the meta store survived | Meta store availability |
| Dead-letter ledger, task records (L3) | **Meta store with CAS + fencing epoch** | Yes | Same | Meta store availability |
| Offsets (L1) | **Local RocksDB**, `eventmesh.offset.path` | Yes, on disk | **Only if that disk does** — PVC in the StatefulSet | The PV |
| In-flight delivery state | **RocksDB** (`DeliveryStateStore`) | Yes ("Process kill -9 → WAL + persisted delivery state survive → Boot recovery re-dispatches in-flight records") | Only if that disk does | The PV |
| Meta-backed offset tier | Meta store, **opt-in** (`eventmesh.offset.meta=true`) | Yes | Yes | Meta store |
| The events themselves | **The broker** | Yes | Depends on the broker's own replication | The broker |

The honest answer to "where does the state live" is therefore: **in three places at once** — a meta store for subscriptions and the dead-letter ledger, a local disk per instance for offsets and in-flight deliveries, and the broker for the bytes. Every one of those three is a dependency of the delivery path.

**What happens if the meta store dies**, as far as the documentation supports:

- Deliveries do not stop. "Meta unreachable during DLQ record → store throws; dispatcher keeps delivery in flight → WARN logs → Retry succeeds once Meta heals; records are idempotent" (delivery failure matrix).
- Progress does continue against local RocksDB, because "local RocksDB is the default deliver/ack progress layer".
- **Ownership cannot move.** `PARTITION_OWNED_PULL` "requires a meta store", and ownership transfer is "epoch-protected" via "Meta CAS". So while the meta store is unavailable, an instance that dies takes its partitions out of consumption until the meta store returns. That sentence is my reading of three documented sentences and not a quotation — it is labelled as an inference here because the docs do not state the composite case. It is the composite case a bank's DR test will exercise first.
- No documented multi-site meta topology. The docs say "point every instance at the same meta store" and "-Deventmesh.meta.type=nacos # cluster mode; currently: nacos". They do not describe how Nacos itself is made highly available, whether it can be stretched across two data centres, or what the CAS guarantees are across a WAN link. An estate that intends a two-site active/active EventMesh needs a meta store that is itself two-site consistent, and nothing in this documentation addresses that.
- **The single-instance default has no meta store at all** ("`-Deventmesh.meta.type` … in-memory single-instance" per the storage list in the architecture page). That is the escape hatch: one instance, no meta store, local disk only, and a cold standby. It is also a design that gives up the "elastic scale" property the Introduction advertises.

### Observability, and what an on-call engineer gets

Documented surfaces:

- **Prometheus metrics** on the admin port: "`10106` | Admin HTTP | `/admin/*` + `/metrics` (Prometheus); token-guarded", with the architecture page specifying the metric families: "Prometheus metrics under `org.apache.eventmesh.metrics.*` cover the gate (allowed/denied counts per Operation, per Resource), the runtime (publish/subscribe rate, queue depth), and the connectors (per-connector throughput, error rate)".
- **Traces**: "Trace context (`RequestContext.traceContext`) propagates through every plane so a single `traceId` follows an event from the client SDK to the storage backend and back out to the subscriber." The home page claims "OpenTelemetry-native tracing across the entire agent communication chain" for A2A.
- **Health**: `GET /admin/health` → `{"status":"UP"}`, used as the Kubernetes probe.
- **SLOs / alert rules**: the documentation map points at an Observability page that is described as covering "metrics (Prometheus + JSON), traces, health checks, SLOs and alert rules". (That page was not opened in this pass; it is cited from the map, and §17 says so.)
- **The failure counters an on-call engineer will actually page on**, named in the runbook: `pendingDeliveries`, `offsetWriteFailures`, `rateLimited`, plus `/admin/subscriptions`, `/admin/connections`, `/admin/dlq/browse`, `/admin/ratelimit`. There is a documented admin token requirement and a fail-closed default: "**Set `-Deventmesh.admin.token`** — without it the admin API is fail-closed (503) by design", and "Boot: `admin_locked` on admin calls | No admin token set".

That is a credible operational surface for a component at this maturity: it has counters where it needs counters, a fail-closed admin plane, and a runbook table with one row per failure a first operator is likely to see. What it does not have is a documented SLO, an error budget, or a published load test. The home page's "millions of events per second with sub-millisecond latency" is exactly the number an operator would want to see a test for, and §17.8 records that no test, no hardware, no message size and no attribution accompany it anywhere I could reach.

### The dashboard subproject

The Introduction lists "EventMesh-dashboard (operations console)" as a separate repository. Verified: `apache/eventmesh-dashboard` exists (created 2023-03-28, last push 2026-11-01, 27 stars, Apache-2.0, default branch `main`, GitHub API read 2026-12-27). It is **not** part of the monorepo (`eventmesh-dashboard` does not appear in the root contents listing, which does list `eventmesh-runtime`, `eventmesh-sdks`, `deploy` and the rest). So the operations console is a separate deployable with its own release history, and nothing on the pages read states which EventMesh version it is compatible with.

### The testing limitation the project volunteers

Worth quoting because it is the project being candid about what its CI does not do: "**Container-dependent test suites** (Testcontainers E2E, broker-failover chaos, rolling-upgrade drills) require a Docker environment; they are tracked as deferred coverage, not as passing guarantees." And: "Integration tests use Testcontainers (Nacos, RocketMQ) — not embedded servers — to catch backend-version drift." So the broker-failover chaos test exists as a suite, is deferred, and is explicitly "not a passing guarantee". For a bank, the broker-failover behaviour is the one thing about this architecture it cannot verify for itself without building the lab, and the project says it has not pinned it either.
## 10. Orchestration, Catalog and Workflow

Three subprojects are named in the Introduction as "separate repositories": `EventMesh-workflow` "(serverless workflow orchestration)", `EventMesh-dashboard` "(operations console)" and `EventMesh-catalog` "(event schema catalog using AsyncAPI)". All three exist as ASF repositories and none of them is a module of the monorepo. Read on 2026-12-27.

| Repository | First created | Last push | Stars | Licence | In the monorepo? | In the ASF repositories feed? |
|---|---|---|---|---|---|---|
| `apache/eventmesh-workflow` | 2023-03-28 | 2026-07-02 | 32 | Apache-2.0 | No | Yes (`eventmesh-workflow`) |
| `apache/eventmesh-catalog` | 2023-03-28 | **2023-07-05** | 8 | Apache-2.0 | No | Yes (`eventmesh-catalog`) |
| `apache/eventmesh-dashboard` | 2023-03-28 | 2026-11-01 | 27 | Apache-2.0 | No | Yes (`eventmesh-dashboard`) |

All figures from the GitHub REST API; presence in the feed from `/tmp/asf_repositories.json` (which lists exactly six `eventmesh*` repositories: `eventmesh`, `eventmesh-catalog`, `eventmesh-dashboard`, `eventmesh-go`, `eventmesh-site`, `eventmesh-workflow`).

The dates are the finding. The three subprojects were all created on the same day — **2023-03-28**, six days after the project graduated — which reads as a deliberate split-out of ecosystem code at TLP establishment. Six years on, `eventmesh-catalog` has not been pushed to since **2023-07-05**, i.e. **1,271 days** before the date of this pass (2026-12-27 minus 2023-07-05). An AsyncAPI schema catalog that has not received a commit in three and a half years is the weakest item in the ecosystem, and the schema registry is precisely the thing a bank's governance function asks for (§ the home page's "Event schema registry" in its Security & Governance row). `eventmesh-workflow` is alive (last push 2026-07-02) and `eventmesh-dashboard` is alive (2026-11-01).

### "Built-in", and why the word does not survive the repository layout

The home page's Event Orchestration panel reads: "**Built-in event workflow engine** based on Serverless Workflow. Define complex event choreography with declarative YAML." The v1.12.0 documentation's feature list says "Powerful event orchestration by [Serverless workflow](https://serverlessworkflow.io/) engine".

What the artefacts show instead:

- `eventmesh-workflow` is a **separate repository**, created 2023-03-28, not a module of the monorepo (the root contents listing of the default branch returns `eventmesh-runtime`, `eventmesh-sdks`, `eventmesh-storage-plugin`, `eventmesh-connector-runtime`, `deploy`, `docs` and the rest — no workflow module, no catalog module, no dashboard module).
- The v1.12.0 release notes (read 2026-12-27) contain seven items — three features (#5202 A2A, #5204 AgentMesh, #5208 MCP), three enhancements (#5164, #5185, #5214) and one bug (#5177). None concerns workflow, catalog or dashboard.
- The **v2.0.0 documentation map has no orchestrator, workflow or catalog page at all**. Read it: the feature guides are pub/sub, reliable delivery, streaming, lite topic, A2A, agent tools, connectors, then internals and reference pages. There is no workflow page and no catalog page in the documentation set that describes the current product.

So the words "built-in" (home page) and "powerful event orchestration" (v1.12.0 docs) describe a capability whose code lives in another repository, whose documentation page does not exist in the current documentation set, and whose release does not appear in the 1.12.0 notes. That is not proof the engine cannot be used — the v1.12.0 binary distribution **may** bundle a workflow runtime, and this pass did not unpack the artefact to check. It is proof that a reader cannot verify the claim from the project's own current documentation, and §17.9 records it as flagged rather than rejected. What event orchestration means, in the product's words, is Serverless Workflow YAML: "Define complex event choreography with declarative YAML" (home page). The blog index at `/blog` in this pass resolved to a Serverless Workflow article that describes the specification as "a vendor-neutral, open-source, and fully community-driven ecosystem for defining and running DSL-based workflows that target the Serverless technology domain", composed of a specification, SDKs, workflow runtimes and tooling, and states that CNCF Serverless Workflow "was approved as a Cloud Native Sandbox level project on July 14, 2020" (eventmesh.apache.org/blog, read 2026-12-27). Whether EventMesh's engine implements which revision of the CNCF specification is not stated on any page reached.

**The honest summary of this section**: the ecosystem repositories are real and two of three are maintained; "built-in" is a marketing word the repository layout contradicts; and the schema catalog — the governance feature — is dormant. A bank should treat workflow and catalog as separate adoption decisions with separate maintenance risk, not as features of the runtime.

---

## 11. The Agent Turn: A2A, LLM Streaming and the 2.0 Documentation

### What shipped in v1.12.0

The complete release notes for v1.12.0 (read 2026-12-27) are seven issues:

| Type | Issue | Title (verbatim) |
|---|---|---|
| Feature | #5202 | "implement A2A protocol" |
| Feature | #5204 | "Beyond A2A protocol adapter, any thoughs about building AgentMesh infra" |
| Feature | #5208 | "develop mcp protocol" |
| Enhancement | #5164 | "Migrate Build Scan publication to develocity.apache.org" |
| Enhancement | #5185 | "Enhancement for http server and tcp server" |
| Enhancement | #5214 | "Incomplete StatefulSet configuration and concurrency risks in EventMesh Operator" |
| Bug | #5177 | "Incorrect attribute assignment in BROADCAST strategy of AbstractHttpSinkHandler" |

Three features, three enhancements, one bug fix — **seven issues in an annual release**. That count is the single most objective thing on this page. Whatever else is true about the project, the released delta between 1.11.0 (2024-12-30) and 1.12.0 (2025-12-29) is documented as seven issues, and one of the three "features" (#5204) is an issue about an idea — "any thoughs about building AgentMesh infra" — rather than a feature specification. The A2A work is real (#5202 merged, per the 2026-02-18 board report: "Implement A2A (Agent-to-Agent) protocol pr has been merged"), and #5204 being counted as a feature is the kind of inflation a claims audit exists to notice.

### The A2A capability and its four maturity marks

A2A ("Agent-to-Agent") is described as "an HTTP/JSON contract for invoking a remote agent as if it were a local function, with a **task** lifecycle (`submitted → working → completed | failed | canceled`) that maps cleanly onto a durable `TaskStore`" (architecture overview §5). The A2A page itself says "With the release of v2.0, A2A adopts the **MCP (Model Context Protocol)** architecture, transforming EventMesh into a robust **Agent Collaboration Bus**. It bridges the gap between synchronous LLM-based tool calls (JSON-RPC 2.0) and asynchronous Event-Driven Architectures (EDA)".

The maturity marks are contradictory (see §4 and §17.4): Introduction "(Beta)", architecture page "Experimental", protocols page "Experimental", README capability table "Beta". The A2A page's own header says "**Beta**". Two of five say Beta and three say Experimental, or the other way round depending on which page you count first; the point is that the documentation set does not agree, and the document it designates as the single source of truth says Beta.

Two implementation facts that matter more than the label:

- The endpoint surface is real and specified: `POST /a2a/tasks?mode=sync|async`, `GET /a2a/tasks/{taskId}`, `DELETE /a2a/tasks/{taskId}`, `GET /a2a/tasks/{taskId}/wait`, `GET /a2a/tasks/{taskId}/stream` (SSE). Task mutations are "epoch-protected: a stale write with a `taskEpoch` different from the create value is rejected".
- **The default distribution does not start the A2A listener.** "A2A gateway and v2 streaming sessions are NOT wired" in Core Runtime; A2A is "a separate launcher wiring `A2AGatewayServer` _(Experimental)_". The task registry is described as "in-memory task lifecycle state machine with TTL auto-cleanup" with a default 5-minute TTL, in the same documentation that elsewhere describes a durable `TaskStore` in the L3 meta tier. In-memory and durable are different claims about the same component; §17 records that too, since a bank asked to trust a "durable agent task bus" would want to know which one the running code does.

### LLM streaming, Mode 1 and Mode 2

The streaming page defines two patterns "for LLM-style workloads — token chunks flowing back, multi-turn conversation context — built on the session layer (`eventmesh-runtime/.../session/`, `SessionRouter`)":

| Mode | Use case | Direction | Entry |
|---|---|---|---|
| **Mode 1** — streaming call | "client → agent (LLM), agent streams tokens back" | request/response with push | `client.streaming().openSession(...)` |
| **Mode 2** — session pub/sub | "producer writes chunks; consumers read via SSE" | publish/subscribe | `client.subscribeSession(sessionId)` / `openSessionPublisher(sessionId)` |

With the same limitation as A2A: "The v2 streaming session layer is **not auto-wired** into the default bootstrap: an embedder builds it via the session builders (`withAgentRegistrar` / `withMatchmaker` / `withSessionRouter`) before `start()`". Session load balancing uses a "**sticky recommendation** model: the runtime's `LoadMeter` self-reports load and `/session/recommend` pins a client to an instance; instances never forward each other's session traffic."

There is no benchmark, no throughput figure and no statement of what happens to a streaming session when the pinned instance dies. The last of those is the one a bank will ask about, because a pinned session is a session with an instance-affinity failure domain, and the docs say only that instances do not forward each other's traffic.

### Connectors in the agent story

The agent-facing connector list is real, verified in §7: **ChatGPT (OpenAI)** and **MCP (Model Context Protocol)** as AI connectors, plus the chat platforms **DingTalk, Lark/Feishu, Slack, WeChat Official Account, WeCom**. A separate capability, "Agent tools & event triggers", is marked **Experimental** in the README and described on the documentation map as "LLM streaming agent extension points: connector-backed tools, SPI agent plugins (`eventmesh-agent-plugin/`), event-driven triggers". The `eventmesh-agent-plugin` and `eventmesh-agent-runtime` modules exist in the repository and were not in the architecture page's module tree — the agent work is where the repository is ahead of the architecture documentation.

### The documentation state: 2.0 is documented and not released

This is the fact a reader must not miss, and it is verifiable in one command per page:

| Check | Result (2026-12-27) |
|---|---|
| `eventmesh.apache.org/docs/introduction` | serves a docs set with banner **`Version: v2.0.0`** |
| `eventmesh.apache.org/docs/next/introduction` | HTTP 200, banner **`Version: Next`** |
| `eventmesh.apache.org/docs/v1.12.0/introduction` | HTTP 200, banner `Version: v1.12.0`, and the page's own notice: "This is documentation for Apache EventMesh **v1.12.0**, which is no longer actively maintained. For up-to-date documentation, see the **latest version** (v2.0.0)." |
| Version selector values seen on the docs page | `v1.0.0` … `v1.12.0`, `v2.0.0`, `Next` |
| Latest release (ASF download page, ASF releases feed, GitHub releases API) | **v1.12.0** |
| Latest tag (GitHub tags API) | **v1.12.0** |
| Any `v2.0.0` tag or release | **None** |

So the documentation site publishes **released** documentation for v1.0.0 through v1.12.0, an unreleased **v2.0.0** documentation set, and a **Next** tree — and it labels the shipped release "no longer actively maintained" while pointing at a version that has no artefact. The pages in that v2.0.0 set describe a security gate "added in 2026" (issue #5304), an architecture review dated 2026-09-07 (#5296), change numbers in the 5100–5435 range, and the board report of 2026-11-18 records PRs #5422–#5435 merged or open in October 2026. So the v2.0 work is live on the default branch in late 2026; it is simply not in a release, and by the cadence measured in §3 the next release slot is the end of December 2026 — which is the week of this pass.

**What this means for a reader, stated plainly.** If you adopt EventMesh today you install v1.12.0, and the documentation that describes it is the v1.12.0 set, which the project itself marks as no longer actively maintained. The documentation you will find first — the introduction, the architecture overview, the delivery-reliability contract, the storage SPI capability matrix, the connector list, the security gate — describes v2.0.0, which you cannot install. The three-plane architecture, the L1/L2/L3 store classification, `PARTITION_OWNED_PULL`, the security gate, `MeshStoragePlugin`'s seven capabilities and the 23-plugin connector runtime are all v2.0.0 documentation. Some of them clearly exist partly in 1.12.0 (the 23 plugins are in the 1.12.0 docs too; the A2A merge is in 1.12.0 by issue number), but the guide you are reading has no way to tell which paragraph is shipped and which is a plan, because the project does not mark them. **Every capability in this guide, including the ones quoted from the v2.0.0 docs, should be read as "documented"; only the items with a release-note issue number in §11 above should be read as "in v1.12.0".**

Two specific regressions between the two documentation sets are worth flagging, because they narrow what the shipped version claims rather than broaden it:

- The v1.12.0 introduction lists "Rapidly extensible controller such as **Consul, Nacos, ETCD and Zookeeper**". The v2.0.0 architecture page says the meta store is "Nacos today; Consul/ETCD/ZK are SPI work" and the deployment runbook says "Boot: `unsupported eventmesh.meta.type` → Use `nacos` (or drop cluster mode)". Four meta stores documented in the shipped set, one in the next one.
- The v1.12.0 introduction says simply "**Guaranteed at-least-once delivery**". Both sets agree there. Neither set documents exactly-once, which is the claim only the home page makes (§5).
## 12. The Project and Its People: Governance, PMC and Cadence

### The committee record

From the ASF committees feed (`/tmp/eventmesh_asf_committee.json`, projects.apache.org, read 2026-12-27), quoted where it is a quotation:

| Field | Value |
|---|---|
| `group` / `id` | `eventmesh` |
| `name` | Apache EventMesh |
| `chair` | **`chenguangsheng`** — "Eason Chen" in the same feed's roster |
| `established` | `2023-03` |
| `charter` | "The mission of Apache EventMesh is the creation and maintenance of software related to a fully serverless platform used to build distributed event-driven applications" |
| `shortdesc` | "a fully serverless platform used to build distributed event-driven applications" |
| `reporting` | `2` — **undecoded; see below** |
| `homepage` | https://eventmesh.apache.org |

The charter is the same sentence the board resolution uses, verbatim except for the trailing full stop — the resolution says "…related to a fully serverless platform used to build distributed event-driven applications;" and the charter says the same with no punctuation. Worth noting that the charter says **"fully serverless platform"** and the current home page says **"application-layer event mesh"**: the charter is thirteen words about serverless platforms and the product's own self-description no longer uses the phrase. The mission statement has not been amended to match the repositioning (§11). That is a governance observation, not a criticism — but for a bank's due-diligence file, the charter is what a legal review will read, and it does not describe the thing the vendor's home page describes.

Whimsy's `committee-info.json` (fetched 2026-12-27) agrees on the establishment month (`03/2023`) and the chair, and adds the roster count of **16**. The board resolution dates the establishment to **2023-03-22** (§3), and every board report since opens "Apache EventMesh was founded 2023-03-22".

### The 16 PMC members, as the feed gives them

The roster, grouped by the date the ASF committees feed attaches to each account:

- **2023-03-22 — 14 members**: Eason Chen (`chenguangsheng`, chair since the 2023-03-22 resolution), Junping Du, Von Gosling, Du Heng, XiaoShuang Li, Weiqiang Liang, Alex Luo, Justin Mclean, Jean-Baptiste Onofré, Francois Papon, Wenjun Ruan, ShannonDing, Xue Weiming, Yuwei Zhu.
- **2023-07-18 — 1 member**: Ronghua Liang (`lrhkobe`).
- **2024-01-05 — 1 member**: Jianbo Liu (`mxsm`).

**16 members: 14 at 2023-03-22, one at 2023-07-18, one at 2024-01-05.** The brief for this pass described the roster as "16 PMC members, 2023-03-22 cohort, one addition 2024-01-05"; the feed shows two later additions, and the board minutes confirm the earlier one: "Ronghua Liang was added to the PMC on 2023-07-18" (16 Aug 2023 report). The 14 dated 2023-03-22 are exactly the 14 the board resolution appointed (§3) — a clean cross-check between two independent ASF sources.

The consequence of that roster history is the number a bank should write down: **no PMC member has been added in 2 years and 11 months** (last: 2024-01-05, to 2026-12-27 = 1,087 days). The board minutes say so in the project's own words, twice: the 2026-11-18 report reads "No new PMC members. Last addition was Jianbo Liu on 2024-01-05. No new committers. Last addition was Zikang Chen on 2025-01-28." Committer growth has therefore also been static for **698 days** (2025-01-28 to 2026-12-27, counted). A healthy project does not have to add a committer every year; a project that has added none in nearly three years is not growing its succession. Four of the 16 — Justin Mclean, Jean-Baptiste Onofré, Francois Papon, Junping Du — are well-known ASF-wide participants (mentors of the podling, by the podling's own mentor list line "Subscribe all Mentors on the pmc and general lists" in the incubation checklist), which means the count of 16 overstates the depth of a contributor bench inside the product's own user base.

### Membership, as the board records it

The 19 Apr 2023 report reads "There are currently 42 committers and 14 PMC members in this project. The Committer-to-PMC ratio is 3:1"; the reports of 18 Feb 2026 and 18 Nov 2026 both read "There are currently 54 committers and 16 PMC members in this project. The Committer-to-PMC ratio is roughly 7:2" (54:16 = 3.4:1; the ratio is the project's own). So committers went 42 → 54 between April 2023 and February 2026, and the PMC went 14 → 16.

Alongside this, a contributor count from GitHub: the contributors API paginates to **349** pages at `per_page=1` for named contributors (`link: … page=349; rel="last"`), and to **394** pages with `anon=true`, which includes commits whose author email does not map to a GitHub account. Read 2026-12-27. So **394 is the anonymous-inclusive contributor count** and **349 is the named-account count**; the home page's "300+" is below both and its "2.1k+ GitHub Stars" is above the actual 1,765 (`stargazers_count`, read 2026-12-27). §17.1 prints both.

### `reporting: 2` — undecodable, and here is what the two sources say

This pass could not decode the field, and it will not guess:

- The ASF committees feed (`committees.json`, projects.apache.org) gives `"reporting": 2` for eventmesh. The site's own About page describes the source of the committee fields as "chairs, rosters, charters, **reporting schedules**, established and retired dates" derived from "Whimsy (`committee-info.json`) and the PMC data files in `data/committees/`".
- **Whimsy's `committee-info.json` gives `reporting: null` for eventmesh** and instead carries a `report` array: **`["February", "May", "August", "November"]`** (fetched 2026-12-27). Those are the four months in the ASF board calendar that correspond to quarterly reporting.
- The board minutes index shows EventMesh filed **20 reports since graduation** (5 in 2023 after March, 4 in 2024, 5 in 2025, 6 in 2026 to 18 Nov), with extra reports in the months that Whimsy's schedule does not name — 2025-09-24, 2026-09-16, 2026-10-21 — i.e. **monthly reporting in August–November 2026**.

So: the schedule source (Whimsy) says February/May/August/November and has no `reporting` field; the derived feed says `reporting: 2` and gives no definition. `2` is not "two reports a year" (the project filed six in 2026) and it is not "every two months" (the schedule is four-monthly). **It is reported here as undecoded, and §17 records that the definition could not be found at source.** Anyone needing EventMesh's reporting schedule should cite the Whimsy `report` array, not the number.

### Mailing lists

The live community page (eventmesh.apache.org/community/how-to-subscribe, read 2026-12-27) lists **four** lists, all with `lists.apache.org` archives:

| List | Description |
|---|---|
| `users@eventmesh.apache.org` | User discussion |
| `dev@eventmesh.apache.org` | Development discussion (Design Documents, Issues, etc.) |
| `commits@eventmesh.apache.org` | Commits to related repositories |
| `issues@eventmesh.apache.org` | Issues or PRs comments and reviews |

The README's table is the same four, with `users@` and `dev@` identical. The **incubation status page**, which is a podling-era artefact and was not updated after graduation, lists a different set: `user@eventmesh.apache.org` (with the parenthetical "not request"), `commits@`, `issues@`, `private@`. The `user@` versus `users@` difference is one character and probably a typo in a stale page, but it is the sort of thing that costs an engineer an hour, and the fact that the podling page's list is the one a search engine surfaces for "eventmesh mailing list" is worth knowing. The board report of 2023-04-19 records the creation of the `issues@` list in the project's first month as a TLP: "someone from the community requested a proposal, and then PMC created issues@eventmesh.apache.org and send Git-related information to it", with the `lists.apache.org` thread cited in the report. There is no `private@` list on the live community page; the board's own private list for PMC business is `private@eventmesh.apache.org` by ASF convention, which the podling page names and the live page omits.

### The community meeting, as the repository states it

From `README.md` on the default branch (`develop`, fetched 2026-12-27), lines 147–149: "Bi-weekly meeting : [#Tencent meeting](https://meeting.tencent.com/dm/wes6Erb9ioVV) : **346-6926-0133**" and "Bi-weekly meeting record : [bilibili](https://space.bilibili.com/1057662180)". Stated here as a fact about how the project runs its community call, without editorial comment: the meeting host is a Chinese commercial conferencing service with a published dial-in id, and the recordings are on a Chinese video platform. For a bank's due diligence that is a fact about where engineering discussion happens — an institution whose staff cannot join a Tencent Meeting or watch bilibili has no practical route into the working discussion, whatever the mailing-list archives say.

### Licence and release cadence

**Apache License 2.0** — GitHub API `license.spdx_id = "Apache-2.0"`, README "Apache EventMesh is licensed under the [Apache License, Version 2.0]", and the download page's verification instructions point at `KEYS` and SHA-512 checksums for every artefact.

Cadence, from §3: **annual**, published in the last week of December for three consecutive years (2023-12-25, 2024-12-30, 2025-12-29), with an average interval of 224 days across the five releases since 1.7.0. The tag list also carries release candidates (`v1.12.0-rc1`, `v1.12.0-rc2`).

### What the board's own reporting says about activity

The most recent report on the minutes index (18 Nov 2026) carries the project's own monthly metrics for October 2026, and this is the single most useful paragraph in the whole corpus for anyone assessing momentum:

> "Monthly Metrics (October 2026): Commits merged to the default branch: **4**; Pull requests opened: **9** (4 merged, 5 still open at month end); Issues opened: **14**; issues closed: **11**; Active contributors: Eason Chen (qqeasonchen), Lyin-OTTF, mytang0, sharanggupta, f497196689 (bug reporter)"

**Four commits merged to the default branch in a month, and five named active contributors, one of whom is listed only as "bug reporter".** The report calls October "a stabilization month" and the previous quarter's report said "The new features were under designing or developing, so the commits and PR activity seems decrease." A bank evaluating a platform bet should hold that against the home page's "300+ Contributors" and against "millions of events per second". The same report also records the delivery-path defects fixed that month — "Kafka storage message loss when one instance owns multiple topics", "partition-ownership deadlock after scale-out", "fencing-token boot-order freeze", "cluster-wide subscription discovery exposing a single subscriber" (all in PR #5422, closing #5413–#5421), and a poll-returns-an-unackable-event window (#5426) — plus two open bug reports "from an external production user": "clustered HTTP ACK returning 404 without advancing offsets (#5432)" and "pending deliveries after single-node restart replay ACKs (#5433)".

That paragraph does three things at once, and a reader should let it: it shows a project **actively fixing delivery-path correctness defects**, it shows those defects were **found in 2026** in the clustered path (message loss on a specific ownership pattern, ACK returning 404 without advancing offsets), and it shows the only named production-user evidence in the corpus is **two bug reports from an unnamed external user**. §14 and §15 rest on exactly that.

---

## 13. The Decision Table: EventMesh Against a Broker, a Mesh and an ESB

The axes are chosen because they are the ones that decide an architecture review: what the thing is, who owns semantics, who owns storage, what the application speaks, whether the broker can be swapped, what state you must operate, and the maturity signal you are underwriting.

| | **Apache EventMesh** | **Apache Kafka** (a broker) | **Apache RocketMQ** (a broker) | **Solace's event mesh (DMR)** | **An ESB** |
|---|---|---|---|---|---|
| **What the product is** | An application-layer runtime that sits in front of a broker; HTTP+CloudEvents in, WAL out | A distributed log: partitions, replication, a consumer API | A broker with queues and topics, RocketMQ 5.x adds POP and lite topics | A broker vendor's routing fabric across brokers, sites and clouds — **owned by [solace_platform_guide.md](solace_platform_guide.md) §6; this cell is not a specification** | An integration platform that mediates between systems — **owned by [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md); this cell is not a specification** |
| **Who owns delivery semantics** | **EventMesh**: subscriptions, offsets, retries, dead-lettering, load balancing (Introduction, verbatim) | The broker and the client library together: the consumer's position is the client's | The broker: consumer offsets, retry topics, DLQ (as the broker documents) | The mesh, per its vendor's documentation (see §6 of that guide) | The bus: mediation, transformation, routing rules |
| **Who owns storage** | The broker — "used purely as a write-ahead log"; EventMesh names no retention of its own | Kafka | RocketMQ | The vendor's spool/replay log (per that guide) | Usually the bus's own persistent store |
| **Protocol on the application side** | HTTP + CloudEvents 1.0 (GA); gRPC (Beta); WebSocket/SSE/long-poll; TCP/OpenMessaging (Legacy) | Kafka wire protocol + client libraries | RocketMQ remoting/gRPC + client libraries | AMQP/MQTT/JMS/REST per that guide | SOAP/HTTP, JMS, adapter-specific |
| **Can the broker be swapped without touching the app?** | **Yes — documented**: "Switching RocketMQ ↔ Kafka is a runtime configuration change" — with the capability asymmetries of §6 | No. The client library and the offset model are the API | No | Partly — the mesh is the vendor's, and the brokers under it are bridged | No — the bus is the integration |
| **State you must operate** | Meta store (Nacos today) for subscriptions, sessions, DLQ ledger and agent cards; RocksDB per instance for offsets and in-flight deliveries; the broker for bytes | The cluster: its log, its replicas, its controllers | Nameservers, brokers, the commitlog | The vendor's brokers and mesh fabric (per that guide) | The bus's configuration, adapters and store |
| **Maturity signal** | 16 PMC, 54 committers, annual releases, 23 connectors, no MQ/JMS/MQTT connector, three published CVEs, v2.0 documented and unreleased, 4 commits merged in Oct 2026 | Kafka is the incumbent; see [kafka_alternatives_guide.md](kafka_alternatives_guide.md) and [banking/kafka_guide.md](../banking/kafka_guide.md) | An ASF TLP; see [kafka_alternatives_guide.md](kafka_alternatives_guide.md) | A commercial product; see [solace_platform_guide.md](solace_platform_guide.md) | Legacy estate; see [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) |

**EventMesh is complementary to a broker, not a substitute for one, and the project's own documentation says so twice.** The Introduction: EventMesh "sits between your applications and your messaging backends". The architecture page: the top-level decomposition has `eventmesh-storage-plugin/` with backends "RocketMQ 4.x/5.x, Kafka". You do not replace Kafka with EventMesh; you put EventMesh in front of Kafka (or in front of both, if you have both). Any comparison framed as "EventMesh or Kafka" is a category error, and the correct framing is "Kafka alone, or Kafka plus a semantics layer".

**Two situations where the layer adds something a bare broker does not.** These are the only two the evidence supports, and they are the whole case for the thesis:

1. **Heterogeneous brokers behind one API.** An estate with two Kafka clusters, a RocketMQ cluster and a legacy MQ in different parts of the business cannot present one contract to applications with a bare broker, because each broker's client library and semantics are different. EventMesh gives one contract: clientId + topic + mode + ACK, with at-least-once, retry and DLQ identical across every backend ("Uniform reliability — ACK-tracked at-least-once delivery, exponential-backoff retries, and a dead-letter queue — **identical across every backend**", Introduction). This is genuine and no broker does it, because no broker bridges its competitors honestly.
2. **A protocol-agnostic edge for applications that must not carry MQ libraries.** The Introduction's client-simplicity claim is a security claim as much as a simplicity claim: "No MQ client libraries, consumer groups, or broker credentials in application space." For a bank with 240 services and an estate of 40 Kafka topics, the operational saving is not the code — it is that no application holds a broker credential and no team needs a broker client version in a dependency tree. That is a real, auditable control.

**And one situation where it adds nothing.** If you have exactly one broker, and your applications already use its client library competently, and you have no need to swap it and no need to keep credentials out of application space, then EventMesh adds a stateful component in the delivery path and buys you an API you did not ask for. §14 and §15 are the honest examination of which side of that line a bank sits on.
## 14. A Bank's Eye View

The criteria below are the ones a bank applies before it spends the first hour of a proof of concept, in the order a design authority would ask them.

### Criterion 1 — the connector inventory against the bank's legacy brokers

This is where the evaluation ends for most large banks, and the answer is in §7: **there is no IBM MQ connector, no JMS connector and no MQTT connector** in the 23 shipped plugins, verified against both the documentation's connector matrix and the `eventmesh-connector-plugin` module listing on 2026-12-27.

The consequence has to be stated carefully, because the mesh's entire proposition is bridging. An estate with an IBM MQ backbone on the payments side and Kafka on the digital side is exactly the "heterogeneous brokers behind one API" case §13 identifies as EventMesh's strongest suit — and the shipped product cannot connect to the MQ half. The options are:

1. **Write a connector.** The `eventmesh-connector-api` SPI exists, the docs describe how to add a plugin ("Implement `SourceConnector` / `SinkConnector` from `eventmesh-connector-api` in a new `eventmesh-connector-plugin/eventmesh-connector-<name>` module, register the module in `settings.gradle`, and model the implementation on an existing plugin of the same style"), and 23 examples exist. This is a bespoke integration the bank builds and maintains against a moving SPI, for a project whose October 2026 merged-commit count was four. It also has to be kept compatible across an annual release cadence with a v2.0 rewrite pending.
2. **Bridge through something that already exists on both sides.** That is a design answer (MQ → Kafka bridge, then EventMesh → Kafka), and it doubles the moving parts and the latency hops. It also means the bank's message travelled through a broker that was supposed to be interchangeable.
3. **Leave the MQ estate out.** Then EventMesh covers only the Kafka half, where the argument for it is weaker (one broker, applications that already speak it) — §13's "adds nothing" case.

**Note what the absence is not.** It is not evidence that EventMesh *cannot* bridge MQ; a connector is a module. It is evidence that nobody has shipped one, in a project that has shipped 23 connectors and chose five of them for chat platforms and one for ChatGPT. The priority ordering is visible in the inventory, and a bank's MQ estate is not on it. For a bank with IBM MQ, that is the finding. (Messaging-tier recovery mechanics for that estate are [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md)'s; the evaluation of a Kafka backbone is [banking/kafka_guide.md](../banking/kafka_guide.md)'s.)

### Criterion 2 — who else runs it in production

**This pass found no independently verifiable production user of Apache EventMesh**, and that is the honest answer rather than a placeholder. What was checked:

| Source checked (2026-12-27) | What it contains on production users |
|---|---|
| The v2.0.0 documentation set (introduction, architecture, delivery-reliability, pub/sub, protocols, storage-spi, deployment, streaming, documentation map) | No user list, no case study, no named adopter anywhere |
| The home page | "Join 300+ contributors"; no customer or adopter named |
| The blog index | Resolved in this pass to a Serverless Workflow article; no case study |
| The ASF board reports (27 entries, 2021–2026) | **"Two new bug reports from an external production user are pending triage"** and "two detailed bug reports from an external production user — a healthy signal of real-world adoption" (report of 18 Nov 2026 for October 2026), and "Two new bug reports from an external production user" again with issue numbers #5432 and #5433 |

So the only production-user evidence in the corpus is the project's own filing of two bug reports from an unnamed external user in October 2026. That is a data point, not a reference. A bank's due diligence cannot write "confirmed production deployments: none found" and then proceed on the home page's "300+ contributors" instead; it has to write "no named production reference was findable, and the project's own most recent activity metrics (4 commits merged in a month; 5 named active contributors) are consistent with a small core rather than a broad user base".

**Limitation recorded:** web search was unavailable on this host during the pass (it returns empty), so no third-party search for adopters was possible. This is recorded in §17 as a limitation and **not** as evidence of absence of production users. A bank's own research should search vendor-neutral sources — conference talks, user-group posts, job postings, published architecture blogs — which this pass could not do.

### Criterion 3 — community depth and contributor concentration

| Measure | Value | Source, date |
|---|---|---|
| PMC members | **16** (14 at 2023-03-22, 1 at 2023-07-18, 1 at 2024-01-05) | ASF committees feed; identified list in §12 |
| Committers | **54** | Board report 2026-11-18 |
| Last PMC addition | 2024-01-05 (1,087 days before this pass) | Board report 2026-11-18 |
| Last committer addition | 2025-01-28 (698 days) | Board report 2026-11-18 |
| Active contributors, October 2026 | **5**, named in the board report | Board report 2026-11-18 |
| Commits merged to default branch, October 2026 | **4** | Board report 2026-11-18 |
| Named contributors (GitHub, anonymous excluded) | **349** | GitHub API pagination, 2026-12-27 |
| Contributors including anonymous email-matched | **394** | GitHub API `anon=true`, 2026-12-27 |
| Committer-to-PMC ratio (project's own) | "roughly 7:2" | Board report 2026-11-18 |
| Releases per year, last three years | 1 | §3 |
| Published CVEs | **3** | NVD, 2026-12-27 |
| Module count in the monorepo (root dirs) | 12 `eventmesh-*` modules plus `deploy`, `docker`, `docs`, `tools`, `connector-ha-drill`, `gradle` | GitHub contents API, 2026-12-27 |

The CVEs deserve their own line because a bank's vulnerability-management function will find them regardless. All three from NVD keyword search for "eventmesh", read 2026-12-27:

| CVE | Published | Class | Component | Fixed in |
|---|---|---|---|---|
| **CVE-2023-26512** | 2023-07-17 | CWE-502 deserialization of untrusted data | "rabbitmq-connector plugin module … V1.7.0\V1.8.0" — "allows attackers to send controlled message and remote code execute via rabbitmq messages" | master branch; "we will release the new version as soon as possible" |
| **CVE-2024-56180** | 2025-02-14 | CWE-502 deserialization of untrusted data | "eventmesh-meta-raft plugin module … master branch without release version" — RCE "via hessian deserialization rpc protocol" | "the code under the master branch in project repo or version 1.11.0" |
| **CVE-2024-39954** | 2025-08-20 | CWE-918 server-side request forgery | "eventmesh-runtime module in WebhookUtil.java" — "allows the attacker can abuse functionality on the server to read or update internal resources" | "upgrade to version 1.12.0 or use the master branch" (CVSS 3.1 base 6.3, MEDIUM, AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L/A:L) |

Two of the three are **remote-code-execution class deserialization defects**, one in a connector and one in a meta plugin, and both were fixed only on the master branch first — CVE-2023-26512's record says "we will release the new version as soon as possible" and CVE-2024-56180's says "master branch … **without release version**". For a bank, the pattern is the finding: **defects in this project have been published ahead of a release that contains the fix**, which under an annual cadence can mean a fix is public before there is a supported artefact. That is not unique to EventMesh; it is the direct consequence of the cadence measured in §3, and it is a reason a bank would need either a backport policy of its own or a branch build pipeline.

### Criterion 4 — the stateful control plane in the delivery path

Restated for the design authority, because §4 and §9 are long: adopting EventMesh puts **four stateful things** in the path between an application and its broker — the meta store (subscriptions, sessions, DLQ ledger, agent cards, and the CAS that decides partition ownership), the per-instance RocksDB offset store, the per-instance RocksDB delivery-state store, and, if enabled, the opt-in meta-backed offset tier — plus the broker itself. Each has its own failure mode, its own disk, its own backup story, and its own restore procedure. The deployment page documents a failure matrix for the first three and a runbook with nine rows. That is a well-run component. It is still **a new on-call surface with three new stores**, and a bank that adopts it should expect the platform team to spend its first quarter learning offset-write-failure drill rather than writing new features.

The mitigation the project offers is worth knowing: the failures are mostly **stalls, not losses** (disk full → deliveries stay in flight; meta down → deliveries stay in flight; process kill → in-flight records replayed). A stall is the right failure for a bank. It is also the failure that wakes up whoever is on call.

### Criterion 5 — the exit question

What does leaving cost? Stated as the documentation supports it:

- **The events stay in the broker.** EventMesh's WAL is the broker's log, and the broker is a standard Kafka or RocketMQ. Whatever was published to it remains there, subject to the broker's own retention. That is a real de-risking: the data is not hostage. (The exact record layout the runtime writes into the broker — headers, keying, whether the payload is the CloudEvent JSON verbatim — is **not documented** on the pages read, so "the data stays" is supported and "the data is trivially re-readable by a standard consumer" is not; §17.10 flags this.)
- **The applications have to be rewritten for whichever broker remains.** This is the asymmetry that matters. The application knows only HTTP + CloudEvents + clientId + topic + mode + ACK. It does not know Kafka. So the exit from EventMesh is not "point the app at the broker"; it is "write a Kafka consumer and re-implement the idempotency that the mesh's at-least-once contract made necessary". Every benefit described in §2 is an exit cost here: protocol freedom for the application is protocol dependence on meshes.
- **The offsets and the DLQ do not travel.** Offsets are per (topic, clientId) in RocksDB. A successor broker consumer starts at a policy the bank chooses; the in-flight and DLQ ledger (`DeadLetterStore`, meta-backed) is EventMesh's own, and any un-replayed DLQ content is lost when the mesh is decommissioned. A bank should require the DLQ to be drained before any decommission, and the documentation's `/admin/dlq/replay` is the only tool for that.
- **The v2.0 rewrite is an exit cost too.** The v2.0 documentation describes a different deployment shape (three planes, L1/L2/L3 stores, `PARTITION_OWNED_PULL`, a security gate, a rebuilt storage SPI with seven capabilities and a TCK). A bank that adopts v1.12.0 today is adopting an architecture that the project's own documentation has already superseded, and the migration path from one to the other is not documented on any page read. That is the largest single item in the exit analysis and it belongs in the business case, not in the footnotes.

### What a bank should take from this section

EventMesh is not disqualified. It is disqualified **for the MQ half of a mixed estate** today, and it is a defensible bet for a Kafka-only edge that wants HTTP+CloudEvents in front of applications — subject to: the absence of a production reference it can call, a two-and-a-half-year PMC succession gap, an annual release cadence carrying a v2.0 rewrite, and the willingness to operate three new stateful stores. A design authority should be able to say all four sentences out loud in one meeting without contradicting itself, and that is what this section is for.

---

## 15. The Case Against the Thesis

Print it as strongly as the evidence allows, with no hedging.

**1. A layer that adds a stateful control plane in front of a broker is a second thing to page at 3am.** The Introduction's "the runtime is stateless with respect to delivery" is true in the JVM and false in the deployment. Between the application's `curl` and the broker's log there is now a meta store holding subscriptions, sessions, dead-letter records and agent cards; per-instance RocksDB holding offsets; per-instance RocksDB holding in-flight deliveries; a partition-ownership protocol built on CAS and fencing epochs; and a connector runtime process with its own admin surface. If the meta store goes, ownership cannot move and the DLQ cannot record. If the disk goes, offsets stop advancing and deliveries stay in flight until someone frees it. Each of those is a documented failure with a documented runbook row, and each of them is a failure that a broker-only estate never has. The bank did not buy a simpler system; it bought a distributed-systems dependency whose correctness is the bank's to operate.

**2. "CloudEvents over HTTP is a fine idea that every other vendor also has."** It is. CloudEvents is a CNCF specification, not an EventMesh invention, and HTTP is not a moat. The 23 connectors include five chat platforms and one ChatGPT, which tells you where the project thinks its differentiation puzzle is; none of those is a moat either — every iPaaS and every chatbot vendor has a Slack connector. The only genuinely differentiated claim in the product is the *semantic* one, that delivery semantics are identical across backends. That is a real claim and it is engine work. But "we speak CloudEvents" is not a reason to adopt anything, and the home page leads with "CloudEvents Native" as though it were.

**3. A 16-person PMC and annual releases is not a platform bet for a bank.** Sixteen PMC members, of whom four are ASF-wide participants, with no new PMC member since 2024-01-05 and no new committer since 2025-01-28. Five active contributors and four commits merged to the default branch in October 2026, per the project's own board report. Seven issues between 1.11.0 and 1.12.0. One release a year, published in the last week of December. A bank's platform bet means "I will have an engineer on this for ten years"; the evidence here is a small core team with an annual release rhythm and a v2.0 rewrite in flight. The repository has been populated by 349 named contributors over seven years — that is a contributor count for a *library-ish* project, and contributors are not the same as a maintainer bench. If the two or three people currently merging commits stop, the 23-connector inventory does not get updated to connector 24, and the CVE response for a 2027 vulnerability comes from whoever is left.

**4. The documentation describes a 2.0 that has not shipped.** This is the sharpest objection because it is a current, checkable fact and not a forecast. The site serves a docs set for `v2.0.0` and a `Next` tree; the latest release and the newest tag are `v1.12.0`; there is no v2.0.0 artefact. The docs label the shipped release "no longer actively maintained" and call the unshipped one "the latest version". Three of the guide's most consequential mechanisms — the three-plane architecture and its L1/L2/L3 store classification, `PARTITION_OWNED_PULL`, and the opt-in security gate — are documented at v2.0.0 and cannot be installed today. A bank cannot run a proof of concept on documentation. It can run it on 1.12.0, and the documentation for 1.12.0 is the documentation the project has told it to stop reading. That is a governance and comprehension failure, not just a versioning nit: the reader who follows the site ends up with a design (three planes, a gate wired at three ingress points) that the artefact they downloaded does not implement.

**5. The broker-as-WAL inversion does not remove the broker — it removes the broker's semantics, which is where the operational knowledge lives.** This is the deepest objection and it survives everything in this guide. A bank's Kafka team knows Kafka's failure modes: under-replicated partitions, broker rolls, the rebalance, the difference between `acks=all` and `acks=1`, how long a consumer's session timeout should be. A bank's MQ team knows MQ's: channels, queue-manager logs, in-doubt transactions. That knowledge is hard-won, expensive, and earned during incidents. The inversion moves exactly the semantics that generated that knowledge — offsets, retries, DLQ, ordering, consumer-group behaviour — out of the broker and into a component **that the bank's people have no operational history with**, while the broker's remaining role ("append bytes, keep them for N days") is the part that is easy. So the bank keeps the brokers, keeps its brokers' costs, and adds a layer whose semantics nobody in the building has paged on before. The Introduction's five-row table ("Client simplicity, Backend freedom, Elastic scale, Uniform reliability, Event-driven agents") lists what the bank gains; none of the five rows is "the runbook your team already knows".

### The counter-argument, printed as fairly

None of the five survives contact with the two situations in §13 without being narrowed, and the narrowing matters:

- **It is the only Apache-licensed runtime this repository's research has found that makes broker swapping a configuration change.** Not a bridge, not a migration tool, not a mirroring pair: one API, one semantics contract, one set of distribution modes, and a storage SPI with a conformance suite so that "which broker" is an environment variable and a capability matrix rather than a rewrite. The project says it plainly — "Switching RocketMQ ↔ Kafka is a runtime configuration change; the client API and semantics do not move" — and the capability matrix in §6 shows exactly which capabilities differ per backend, which is more honesty than a vendor normally offers. In a bank that has been through at least one broker migration that cost more than the broker, that is worth something specific and large.
- **The inversion is a real engineering decision, and it is implemented as one.** A single internal frame type, an ArchUnit-enforced module boundary that fails CI on violation, a `MeshStoragePluginTCK` that every backend must pass, fencing epochs on ownership transfer, an idempotent offset advance, and the documented statement that boot recovery will "never … pretend the absent client ACKed" (issue #5379). Those are not the behaviours of a project that bolted a proxy onto two brokers. The at-least-once contract is honest, the idempotency requirement is stated, the failure matrix is published, the deferred tests are labelled deferred rather than passing. Judged strictly as *thinking*, this is a well-designed component and its design is worth reading whether or not you adopt it.

**This guide does not declare a winner**, because there is not one. The case against is strong and the case for is specific: EventMesh is right for a mixed-broker estate that can use it, and wrong for a single-broker estate that cannot, and the deciding evidence — who runs it in production, what the 2.0 release contains, whether a 16-member PMC can hold a four-year commitment — is mostly not yet in the record. §16 shows what the arithmetic does when a fictional bank puts numbers on it.
## 16. The Cymbal Bank Worked Example

> **Everything in this section is ILLUSTRATIVE.** Cymbal Bank is a fictional institution used across these guides; the estate, the volumes, the service counts and the effort figures below are *derived illustrations*, not measurements of any real bank and not figures published by the Apache EventMesh project. Every number shows its arithmetic. The product facts it rests on — the connector inventory, the retry constants, the store layout, the one-process-per-instance model — are the verified facts of §4, §5, §6, §7 and §9, cited where used. **No real bank, vendor or person is named.**

### The estate, as proposed

Cymbal Bank, Singapore-incorporated, has an estate that looks like most banks of its size: a legacy IBM MQ backbone (6 queue managers) carrying payments and core-banking traffic; two Kafka clusters, one in each of two data centres; and 240 microservices of which **138 produce events** (18 core services, 120 edge services — 18 + 120 = 138; the other 102 neither consume nor produce an event). A platform team proposes putting EventMesh at the edge so that no application holds a broker client or a broker credential, and so that the two Kafka clusters plus the MQ estate present one API.

### The size of the event fabric, derived

| Quantity | Arithmetic | Result |
|---|---|---|
| Events per day | 18 core services × 2,500,000 + 120 edge services × 40,000 | 45,000,000 + 4,800,000 = **49,800,000/day** |
| Average rate | 49,800,000 ÷ 86,400 s | **576.4 events/s** |
| Peak rate (assumed 5× average) | 576.4 × 5 | **2,882 events/s** |
| Peak per minute | 2,882 × 60 | **172,916 events/min** |
| Raw payload per day (assumed mean 2 KB per event) | 49,800,000 × 2 KB = 99,600,000 KB ÷ 1,048,576 | **94.99 GB/day** |
| Topics | assumed 180 | 180 |
| Subscriptions (assumed mean 4 per topic) | 180 × 4 | **720** |

### The state Cymbal Bank would have to operate

**Offsets (local RocksDB, per instance).** 720 subscriptions × ~200 bytes per record (topic + clientId key, 8-byte offset, engine overhead) = 144,000 bytes = **141 KB**. This is not the problem. Offsets are trivially small; the reason to write the number down is that the storage cost is not what an operator sizes for — the *durability* is.

**Subscriptions (meta store, L2).** 720 records × ~1 KB = **0.70 MB**. Also trivial.

**In-flight delivery state (local RocksDB, `DeliveryStateStore`).** This is the first number that is not trivial, and it is derived from the project's own retry constants: 6 attempts, exponential backoff from 1 s capped at 16 s, i.e. a worst-case time-to-DLQ of 1 + 2 + 4 + 8 + 16 = **31 seconds** of retry window per event. Take one subscriber offline at peak:

| Step | Arithmetic | Result |
|---|---|---|
| In-flight records at 31 s of unacked peak traffic | 2,882 × 31 | **89,340 records** |
| Payload held | 89,340 × 2 KB | **174.5 MB** |
| RocksDB state with write-ahead log and compaction headroom (assumed 2.5×) | 174.5 × 2.5 | **436 MB per instance** |
| Across a 6-instance deployment (3 per data centre) | 436 × 6 | **2,556 MB ≈ 2.5 GB** |

So: the in-flight window costs about **436 MB of local disk per instance** and must be a persistent volume (`eventmesh.offset.path` on persistent storage is an unchecked box on the project's own production checklist, and the Kubernetes manifest is a StatefulSet "PVC-backed RocksDB offsets" precisely for this reason). Small. Survivable. On the deployment checklist.

**The dead-letter ledger (meta store, L3) — the number that decides it.** The delivery-reliability page says terminal failure "is written to the DLQ _ledger_ (`DeadLetterStore`, meta-backed when clustered)", and the architecture page classifies L3 as "durable-egress … Meta store with CAS + fencing epoch", stored in the same meta store that holds subscriptions. Now compute a one-hour consumer outage at peak:

| Step | Arithmetic | Result |
|---|---|---|
| Events retired to the DLQ in one hour at peak | 2,882 × 3,600 | **10,375,000 records** |
| Bytes, if a DLQ record carries the event body at 2 KB | 10,375,000 × 2 KB = 20,750,000 KB ÷ 1,048,576 | **19.8 GB** |
| Same, for a bounded pilot at 5% of peak (one cluster, 12 services) | 2,882 × 0.05 × 3,600 = 518,749 records × 2 KB | **0.99 GB** |

Two caveats, printed because they matter: **the documentation does not state whether a `DeadLetterStore` record carries the event body or a reference to it**, so the 19.8 GB is an upper-bound illustration and the 2 KB-per-record assumption is mine; and the meta store's own replication factor is not documented on the pages read either (so the *replicated* footprint could be that number times the replication factor). What the documentation does say is enough to make the point: **the meta store is on the record path, and it is sized in this deployment for records of 10⁷ magnitude and gigabytes, not for the 0.70 MB of subscriptions a reader would expect a "config store" to hold.** A Nacos cluster sized for configuration (a 1 GB heap deployment is a common shape) is not a store you want on the hook for 19.8 GB of dead-letter records. The infrastructure ask changes from "a Nacos cluster" to "a replicated, quota-managed datastore that is a new tier-1 dependency of the payments path", and the bank has to be able to back it up and restore it.

This is the number that decided the proposal. Not latency. Not throughput. **19.8 GB in one hour**: the stateful control plane at Cymbal Bank's peak is a twenty-gigabyte write burst into the component that is supposed to be high availability config. The proposal went back to the platform team to be re-scoped, and it came back **smaller**.

### The connector gap, quantified

The proposal's whole justification is "one API for two Kafka clusters *and* the MQ estate". The connector inventory (verified §7) has **23 plugins and none of them is IBM MQ, JMS or MQTT**. So the 6 queue managers — carrying what the proposal assumes is roughly **38% of Cymbal Bank's event volume** (illustrative assumption: MQ is the payments and core-banking path) — cannot be bridged by a shipped connector. Three ways to close the gap, and what each costs (effort figures illustrative):

| Option | What it costs | What it leaves |
|---|---|---|
| Write a connector against `eventmesh-connector-api` | ~8–12 weeks to build and certify (the SPI is documented and 23 examples exist), plus ~4 weeks a year to keep it compatible across an annual release cadence and a pending v2.0 rewrite; plus a permanent maintenance owner | A bespoke connector the bank owns, in a project whose October 2026 merged-commit count was four |
| Bridge MQ → Kafka with an existing bridge, then EventMesh → Kafka | One more hop, one more product, one more failure mode; the proposal's "the broker is interchangeable" property is undermined by the hop | The MQ estate reachable, through a broker that is not interchangeable |
| Leave MQ out | Zero build | EventMesh covers the Kafka half only — 62% of volume, and 0% of the proposal's justification |

**The arithmetic on the proposal's promise**: with the MQ half out of scope, "one API for the estate" delivers for 62% of the events and 0% of the 38% that matters most. With a custom connector, the bank becomes the maintainer of the integration it adopted a platform to avoid. Either way the sentence on the slide — "no rip-and-replace" — is true of the brokers and false of the estate.

### Failover, worked

Six runtime instances, three per data centre, `PARTITION_OWNED_PULL`, shared meta store (the mode "requires a meta store", an unknown type "fails fast at boot"). What Cymbal Bank can and cannot claim:

| Failure | What the documentation supports | Residual risk |
|---|---|---|
| One instance killed | "offsets persist (RocksDB) and in-flight deliveries re-dispatch on boot (at-least-once) — no lost window"; ownership moves as "epoch-protected"; a stale owner's ACK "raises `StaleOwnerException`, writes nothing, and the broker redelivers to the new owner" | None documented. This is the case the design handles well |
| Instance's disk full | "deliveries stay in flight and retry"; `offsetWriteFailures` counter; runbook says "Free disk". Delivery stalls rather than lost | Needs disk-pressure alerting on the PVC; the stall is silent until someone reads the counter |
| Meta store unavailable | "store throws; dispatcher keeps delivery in flight … Retry succeeds once Meta heals" | Ownership cannot transfer (CAS is the mechanism), so an instance death during a meta outage leaves its partitions unconsumed until meta returns. **This composite case is my reading of three documented sentences, not a quotation** |
| **One data centre lost** | Both local RocksDB stores (offsets, in-flight) were on PVCs in that DC. The documentation states no RPO/RTO for this, no cross-site replication of the RocksDB state, and no multi-site meta topology: it says "point every instance at the same meta store" and the only meta type is `nacos` | **The unstated case.** The offsets and the DLQ ledger in the lost DC are gone unless the meta store was stretched across DCs, which is not documented as supported. The recovery point becomes whatever the broker can redeliver (§6: how far the broker will redeliver is a broker retention question the EventMesh docs do not address) |
| Meta store lost entirely | Not documented | Rebuilding subscriptions is a configuration restore; the dead-letter ledger content is lost unless backed up. The bank must treat the meta store as a backup-bearing datastore |

The honest summary of the failover table: **instance failures are handled well and documented; site failures are not documented, and the state that is lost in a site failure is exactly the state the mesh invented.** That is the price of the inversion, written in a table.

### The go/no-go

**Recommendation: NO-GO on the estate-wide build as proposed. CONDITIONAL GO on a bounded pilot** — one Kafka cluster, 12 services that produce none of the payments traffic, no MQ in scope, 5% of peak volume (0.99 GB of DLQ worst case in an hour, 44 MB of in-flight state per instance at 5% of peak).

Conditions attached to the pilot, each traceable to a section of this guide:

1. **Pin to v1.12.0 and use the v1.12.0 documentation.** Do not design to the v2.0.0 docs' `PARTITION_OWNED_PULL` or security gate unless the artefact is in hand; the tag list stops at v1.12.0 (§11).
2. **No MQ, no JMS, no MQTT in scope.** There is no connector, and this guide will not count a plan against a module that does not exist (§7).
3. **Add the meta store to the tier-1 dependency register** with a restore procedure, an RPO, and a size that is derived from the DLQ arithmetic rather than from a config-store template (§9, §16).
4. **Two named engineers own it**, and the runbook in the deployment page (9 rows) is rehearsed — including the disk-full stall and the DLQ replay (§9).
5. **The security gate is installed and configured**, not assumed: the default quota manager is `UnlimitedQuotaManager` (no enforcement) and the gate is opt-in (§4); the admin token is set, since the admin API is fail-closed 503 without it (§9).
6. **A v2.0 budget line.** The documentation the project publishes describes an architecture the shipped artefact does not implement; the migration cost from one to the other is not documented and must be estimated by Cymbal Bank, not by the vendor's website (§15.4).
7. **A stated exit plan**: the DLQ drained before any decommission, and an acknowledgement in the business case that the application code does not move to the next broker — it is rewritten (§14).

**And the number that decided it, one more time, for the file:** 19.8 GB of dead-letter records in a one-hour consumer outage at peak, into the meta store. Not a latency figure, not a throughput figure, not a feature count — the arithmetic of the stateful control plane, at Cymbal Bank's own volumes, on a Saturday night when the payments subscriber is down.

---

## 17. The Claims Audit, What Could Not Be Verified, the Glossary, the Cross-References and the Close

### 17.1 The claims audit

Read at source 2026-12-27. "Verified" means a primary source states it as quoted; "flagged" means the source exists but the claim as worded is not supported by it; "rejected" means a primary source contradicts it.

| # | Claim | Where claimed | Verdict | Evidence |
|---|---|---|---|---|
| 1 | "v1.12.0 Latest Release" | home page | **Verified** | ASF download page (2025-12-29), ASF releases feed (2025-12-30), GitHub releases API (2025-12-30), tags API (latest tag `v1.12.0`) |
| 2 | "2.1k+ GitHub Stars" | home page | **Rejected** | GitHub API `stargazers_count` = **1,765** on 2026-12-27. Nothing on the page attributes a date to the figure |
| 3 | "300+ Contributors" | home page, and "Join 300+ contributors" | **Flagged** | GitHub contributors API: **349** named accounts, **394** including anonymous (`anon=true`), both above 300 — so 300+ is technically true but understates the count while the star figure overstates; the page attributes neither to a date |
| 4 | "20+ Connectors" | home page | **Flagged (stale)** | 23 plugins per the docs connector matrix and the module listing; "20+" is true and inconsistent with the project's own "23" on three other pages |
| 5 | "24+ source/sink connector plugins" and "contains 24 plugin implementations" | architecture overview | **Rejected as a plugin count** | The repo has **24 directories**, of which one is `eventmesh-connector-api` (the SPI, not a plugin): **23 plugins**. The count includes the API module, and there is no `eventmesh-connector-plugin` repository |
| 6 | "23 source/sink plugins" | Introduction, deployment page, documentation map, connector matrix | **Verified** | Module listing and matrix both give 23 |
| 7 | "The broker is used purely as a write-ahead log … EventMesh itself owns every delivery semantic" | Introduction | **Verified as a statement of design** | Repeated on the pub/sub page and the documentation map; consistent with the L1/L2/L3 store tables |
| 8 | "At-least-once, at-most-once, and exactly-once delivery semantics" | home page | **At-least-once verified; at-most-once verified for request-reply only; exactly-once REJECTED as unsupported** | delivery-reliability's contract is at-least-once and requires idempotent subscribers; the only "exactly once" in the docs is an offset write ("the offset advances on ACK exactly once"); no exactly-once mechanism appears on any page read |
| 9 | "Event store with retry, dead letter queue, and transaction support" | home page | **Retry and DLQ verified; "transaction support" flagged** | No transaction mechanism, XA, or transactional producer is documented on any page read |
| 10 | "Millions of events per second with sub-millisecond latency" | home page | **Flagged — unattributed benchmark** | No test, hardware, payload size, duration or source accompanies the figure on the home page or on any page read. The claim sits four words away from "zero-dependency in-memory WAL by default", which the README marks "not for production" |
| 11 | "a zero-dependency in-memory WAL by default, with Apache RocketMQ (4.x / 5.x) and Apache Kafka backends for production" | home page | **Verified, and consistent with** README "Memory storage (default) \| Beta … state is process-local — not for production" | Two sources agree on the substance; the home page's placement inside a throughput claim is what misleads |
| 12 | "mTLS, OAuth2, and RBAC built-in" | home page | **Flagged** | Components exist (`FilterChain` with TokenAuth, Signature, AclFilter; TLS keystore config; admin token) but the unified gate is **opt-in**, and its default quota manager is "UnlimitedQuotaManager (no enforcement)". "Built-in" is defensible for code, not for enforcement |
| 13 | "audit logging, and rate limiting" | home page | **Flagged** | `AuditSink` defaults to `LoggingAuditSink`; rate limits are per-topic and the quota manager defaults to no enforcement; the deployment checklist lists "Per-topic rate limits for known hot topics" as something the operator must configure |
| 14 | "Event schema registry" | home page | **Flagged — the component is dormant** | `eventmesh-catalog` (AsyncAPI schema catalog) last pushed **2023-07-05**, 8 stars; no catalog page in the v2.0.0 documentation map |
| 15 | "Built-in event workflow engine based on Serverless Workflow" | home page | **Flagged** | `eventmesh-workflow` is a separate repository (created 2023-03-28); no workflow page in the v2.0.0 documentation map; nothing in the v1.12.0 release notes |
| 16 | "HTTP, gRPC, TCP, and WebSocket protocols unified into one event mesh" | home page | **Verified with status caveats** | HTTP+CloudEvents GA, gRPC Beta, TCP Legacy, WebSocket opt-in (port 10107, off by default). "Unified" is accurate; the statuses are not printed on the home page |
| 17 | "First-class support for CNCF CloudEvents specification" | home page | **Verified** | CloudEvents 1.0 over HTTP is GA and is the only path "downstream code should depend on" |
| 18 | "stateless application-layer event mesh" | architecture page, documentation map | **Flagged as a reading hazard** | Qualified twice on the same pages ("stateless with respect to delivery; cluster state lives in a meta store and local RocksDB"). The unqualified sentence is the one a reader quotes |
| 19 | Licence Apache-2.0 | README, GitHub | **Verified** | GitHub API `license.spdx_id` = "Apache-2.0"; README; download page signature/checksum instructions |
| 20 | "One process per instance … 10105 traffic / 10106 admin / 10107 WebSocket (opt-in)" | Introduction, deployment page | **Verified** | Both pages agree; `eventmesh.ws.port` default `-1` |
| 21 | "Reports every quarter" | (not claimed anywhere; derived) | **Verified differently** | Whimsy `report`: February, May, August, November; the minutes index shows 20 TLP-era reports and monthly reporting Aug–Nov 2026 |
| 22 | "23 plugins" with "unit tests covering every plugin" | README capability table | **Contradicted by the same project** | The deployment page's Connectors section says "Status: **Experimental** — only 4 of 23 plugins carry unit tests today" |
| 23 | A2A is Beta / Experimental | Introduction (Beta), README (Beta), A2A page header (Beta), architecture page (Experimental), protocols page (Experimental) | **Contradiction, recorded** | §4, §11 |

### 17.2 The four inconsistencies the brief asked about

1. **Stars: home page "2.1k+" vs GitHub 1,765.** Rejected. 2,100 is 19% above the measured 1,765. Nothing reconciles them; the page carries no date. The contributor figure moves in the other direction (300+ against 349/394), which is the tell that neither figure is maintained.
2. **Connectors: "20+" (home) vs "23" (Introduction, deployment, documentation map, matrix) vs "24+" (architecture page).** Reconciled exactly: **23 plugins + 1 `eventmesh-connector-api` module = 24 directories**; the architecture page counts directories and calls them plugins, the home page is stale.
3. **Release date: 2025-12-29 (download page) vs 2025-12-30 (ASF releases feed, GitHub releases API).** Reproduces. The download page — the project's own release table — says 2025-12-29; the ASF feed and GitHub say 2025-12-30. The same one-day split exists for 1.8.0 (download 2023-01-29 vs incubation page 2023-01-30) and, worse, up to 34 days across the three sources for 1.2.0-incubating (§3).
4. **v2.0.0 documentation with no v2.0.0 release or tag.** Confirmed. `/docs/introduction` serves `Version: v2.0.0`; `/docs/next/introduction` serves `Version: Next`; `/docs/v1.12.0/introduction` serves v1.12.0 with a banner declaring it "no longer actively maintained" and pointing at "the latest version (v2.0.0)"; latest release and newest tag are v1.12.0. **Documented, not released.**

### 17.3 The claims that could not be resolved at all

Beyond the four above: the A2A Beta/Experimental split (§17.1 row 23); the exactly-once claim (row 8); the "RBAC / rate limiting built in" vs `UnlimitedQuotaManager` default (rows 12–13); the "sub-millisecond latency / millions of events per second" figure with no attribution (row 10); the connector unit-test count claimed as 23 and as 4 in the same documentation tree (row 22). And one more that belongs here rather than above: the **Publish & Subscribe page's request-reply section is the only at-most-once path in the product**, and the documentation does not say how many other paths silently behave at-most-once when a push fails. It says SSE/WS write failures nack the dispatcher; it does not say the same for every transport.

### What Could Not Be Verified

Eleven items, each with what would close it.

1. **The board resolution text on the exact graduation wording.** *Resolved during the pass, then re-opened:* the resolution **was** found and quoted in §3 — but only after discovering that the cited URL `whimsy.apache.org/board/minutes/eventmesh.html` 301-redirects to `apache.org/foundation/board/minutes/eventmesh.html`, which returns **404**; the page is published as `EventMesh.html` (capital E, capital M). A reader following the brief's URL gets a 404, which is why this entry stays here: **the citation as it was handed to this pass does not resolve.** Verified content from `apache.org/foundation/board/minutes/EventMesh.html` and from a Wayback snapshot (2026-06-17).
2. **The definition of the `reporting: 2` field.** projects.apache.org's `committees.json` gives `"reporting": 2` for eventmesh; Whimsy's `committee-info.json` (the field's documented source) gives `reporting: null` plus a `report` array of February/May/August/November; and the project filed six reports in 2026. `2` is not "two per year" and not "every two months". No definition of the field was found at source. **Leave undecoded; cite the Whimsy `report` array instead.**
3. **Any named production deployment.** Because web search returns empty on this host, no third-party search for adopters could be run. The only production-user evidence anywhere in the corpus is the board report of 2026-11-18 referring to "an external production user" who filed #5432 and #5433. Recorded as a limitation of the pass, **not** as evidence that no bank runs it.
4. **Whether a DLQ record carries the event body.** Needed to size the meta store honestly; §16 therefore gives 19.8 GB as an upper bound with the assumption stated. The `DeadLetterStore` record layout is not documented on any page read.
5. **Retention, replay and DR of the WAL.** No retention period, retention key, consumer rewind facility, or cross-site log policy is documented on any page read. §6 lists these as open questions rather than answering them.
6. **The exact record layout EventMesh writes into the broker** (keying, headers, whether the value is the CloudEvent JSON verbatim). Necessary to answer "can we read the log with a standard consumer after decommission". Not documented on the pages read, so §14's exit analysis says the data stays but does not claim it is trivially re-readable.
7. **The integration path from v1.12.0 to the v2.0.0 architecture.** No migration guide, no compatibility statement, no statement of what data must be migrated (offsets? DLQ? subscriptions?) was found. The v1.12.0 docs say legacy TCP "removal is planned for the next major version"; nothing says how a running deployment gets there.
8. **The fourth layer of the home page's "four decoupled layers".** The prose names connectors, protocols and event stores; the fourth exists only inside `images/diagrams/architecture.svg`, which this pass did not parse as text. The documentation's own model is three planes (data, control, agent), and the mapping between the marketing diagram and the three-plane model is not written down.
9. **A frame-size limit for payloads.** The pub/sub page says payloads above "the frame limit" get `413` with "no auto-sharding", but no number is published. An application team sizing messages cannot get it from the docs.
10. **The Observability page, the Control-plane page, the offset-management page, the load-balancing page and the redesign/HA design records** are cited from the documentation map and the architecture page and were **not opened** in this pass. Every claim in this guide that touches them is attributed to the page that mentions them, not to the page itself. Likewise the machine-readable README capability table was read from the repository (`develop`), not from the rendered site.
11. **The deployment's default branch is `develop`, not `main`.** All repository facts in this guide were read from the default branch as returned by the GitHub API (`develop`); the `main` branch was not inspected, and a `raw.githubusercontent.com/.../main/README.md` fetch returned 404, which is how the branch was discovered. Counts of modules or connectors on `main` may differ. `eventmesh-go`, which appears in the ASF repositories feed and in no SDK listing, is also undecoded and is named nowhere else in this guide.

### Glossary

| Term | Meaning in this guide |
|---|---|
| **A2A** | Agent-to-Agent protocol: an HTTP/JSON (JSON-RPC 2.0) task contract with a lifecycle `submitted → working → completed \| failed \| canceled`. EventMesh implements it as an agent plane over the same pub/sub substrate. Marked Beta on some pages and Experimental on others (§4) |
| **ACK** | The subscriber's acknowledgement, `POST /events/ack` with a `deliveryId`. The only thing that advances an offset |
| **ClientId** | The subscriber identity that owns offsets. Subscriptions are per (clientId, topic, mode); there is no consumer group |
| **CloudEvents 1.0** | The CNCF event envelope spec. The only application-facing contract on the GA path |
| **DLQ** | Dead-letter queue: `DeadLetterStore`, meta-backed when clustered (L3), with `/admin/dlq/browse` and `/admin/dlq/replay` |
| **EventMeshFrame** | The single internal frame type every event is converted into |
| **Fencing / epoch** | The mechanism that stops a stale owner writing after ownership moves. A stale ACK "raises `StaleOwnerException`, writes nothing" |
| **L1 / L2 / L3** | Store classification: local-only (offsets), cluster-shared (subscriptions, sessions, agent cards), durable-egress (dead-letter, task records, in the meta store with CAS) |
| **WAL** | Write-ahead log. Here, the broker's role after the inversion: append and retain, own no semantics |
| **Meta store** | The shared coordination store. "Nacos today; in-memory single-instance"; Consul/ETCD/ZK are future SPI work in the v2.0.0 docs, and were documented as supported in the v1.12.0 docs |
| **`MeshStoragePlugin` / `StorageCapabilities`** | The storage SPI (7 capabilities, 3 universal) and its marker-interface system; conformance via `MeshStoragePluginTCK` |
| **`PARTITION_OWNED_PULL` / `LOCAL_STICKY_PULL`** | The two delivery topologies: partition ownership with meta CAS and fencing (requires a meta store), or every instance polling every partition (the single-instance default) |
| **SecurityGate** | The opt-in unified gate (issue #5304) wiring filter chain, quota manager and audit sink at HTTP, A2A and connector-admin ingress. Default quota manager: `UnlimitedQuotaManager` |
| **Cymbal Bank** | The fictional institution used in §16 and nowhere else. All figures labelled illustrative |

### The cross-references, and what each one owns

- [solace_platform_guide.md](solace_platform_guide.md) §6 — Solace's event mesh (dynamic message routing). The other meaning of "event mesh".
- [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) §10 — the event mesh without Solace.
- [kafka_alternatives_guide.md](kafka_alternatives_guide.md) — the broker-alternatives landscape; the correct place to answer "Kafka or something else", which §13 deliberately does not.
- [enterprise_middleware_integration_platform_guide.md](enterprise_middleware_integration_platform_guide.md) §5.6 — service mesh vs integration mesh vs event mesh.
- [event_stream_processing_guide.md](event_stream_processing_guide.md) — stream processing, which EventMesh is not.
- [apache_flink_guide.md](apache_flink_guide.md) — Flink; the stateful-streaming comparison this guide does not make.
- [ibm_mq_disaster_recovery_guide.md](ibm_mq_disaster_recovery_guide.md) — messaging-tier recovery; §9 asks what EventMesh's own state does on failover and stops there.
- [banking/kafka_guide.md](../banking/kafka_guide.md) — Kafka in a bank.
- [architecture/enterprise_architecture_guide.md](architecture/enterprise_architecture_guide.md) and [control_m_guide.md](control_m_guide.md) — the two other technology guides in this repository that use "event mesh" as a category term.

### The Close

EventMesh's thesis is better than its marketing, and its marketing is the reason a bank will be disappointed if it evaluates from the home page. The home page sells stars and connectors and an "Agent Era"; the documentation describes an inversion — the broker becomes a write-ahead log and the mesh owns semantics — with a conformance-tested storage SPI, fencing epochs, an offset store that only advances on a real ACK, and a published failure matrix that says out loud that recovery will never pretend an absent client acknowledged. That is serious engineering with a real answer to a real question: how does one application contract survive a broker migration.

The price is printed in the same documentation, if you read it in the right order: the state has to live somewhere, and it lives in a meta store holding subscriptions and dead-letter records that a one-hour outage at Cymbal Bank's peak would fill to 19.8 GB; in RocksDB on a per-instance disk; in a CAS protocol that makes the meta store a dependency of partition ownership. Add to that the things a bank's committee will read out loud: no IBM MQ, no JMS, no MQTT connector; no named production reference; no new PMC member since January 2024; four commits merged to the default branch in October 2026; one release a year; three published CVEs, two of them remote-code-execution class; and a documentation site that points at a version that does not exist.

The guide does not declare a winner. What it declares is that the question "EventMesh or Kafka" is malformed, because EventMesh is not a broker — and that the correct question is narrower and harder: **for these events, and for the four years you will be on call, am I prepared to own the layer that makes brokers interchangeable, or am I better served by the broker whose runbook my team already knows?**

**the broker as a write-ahead log is a real inversion, and the price of the inversion is that the semantics you removed from the broker are now the state you have to operate.**

---

— Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore
