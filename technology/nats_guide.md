# NATS and JetStream: The Subject Is the Primitive, and Storage Was an Addition

> **Author:** Jack Liu Shurui — Solution Architect at Cymbal Bank, Singapore  
> **Context:** Messaging and Event Streaming — NATS as an address space: subjects, queue groups, request-reply, the JetStream durability add-on, its operations and its honest limits  
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)  
> **Last Updated:** December 2026

---

## Table of Contents

1. [The Overview, the Gap, the Boundary and the Address Space](#1-the-overview-the-gap-the-boundary-and-the-address-space)
2. [The Project: Collison, Cloud Foundry, Synadia, the Licence and the CNCF Week](#2-the-project-collison-cloud-foundry-synadia-the-licence-and-the-cncf-week)
3. [The Subject Space: Addressing Without a Queue](#3-the-subject-space-addressing-without-a-queue)
4. [Core NATS Semantics: At-Most-Once, Read Carefully](#4-core-nats-semantics-at-most-once-read-carefully)
5. [Topology and Clustering: Routes, Gateways, Leaf Nodes](#5-topology-and-clustering-routes-gateways-leaf-nodes)
6. [JetStream: Durability Bolted Onto a Bus That Stores Nothing](#6-jetstream-durability-bolted-onto-a-bus-that-stores-nothing)
7. [Durability and Failure: What R3 Actually Promises](#7-durability-and-failure-what-r3-actually-promises)
8. [Security and Multi-tenancy: Accounts, NKeys and the Operator Model](#8-security-and-multi-tenancy-accounts-nkeys-and-the-operator-model)
9. [Operations: One Binary, One Monitoring Port, One On-Call Surface](#9-operations-one-binary-one-monitoring-port-one-on-call-surface)
10. [Where It Is Actually Used, and Eight Grep False Positives](#10-where-it-is-actually-used-and-eight-grep-false-positives)
11. [Comparison on the Axes That Matter](#11-comparison-on-the-axes-that-matter)
12. [Limits and Sharp Edges](#12-limits-and-sharp-edges)
13. [The Case Against the Thesis](#13-the-case-against-the-thesis)
14. [The Cymbal Bank Worked Example: A Timeout Is Not a Non-Delivery](#14-the-cymbal-bank-worked-example-a-timeout-is-not-a-non-delivery)
15. [The Claims Audit](#15-the-claims-audit)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [The Glossary, the Cross-References and the Close](#17-the-glossary-the-cross-references-and-the-close)

---

## 1. The Overview, the Gap, the Boundary and the Address Space

The thesis is one sentence: **NATS is an address space with a message bus underneath it, and almost everything that is superb about it and almost everything that is thin about it follows from the order in which the two halves arrived.**

The subject came first. A subject is a dot-separated name - `payments.instruction.created` - and the server's job is to resolve who has subscribed to a name at the moment a message arrives and deliver a copy to each of them. There is no queue in that model, no store, no acknowledgement, no cursor, and no partition. Because the primitive is the address rather than the queue, three things that other brokers sell as features are, in NATS, simple consequences of subscription syntax:

- **Request-reply is a subject.** The client subscribes to a private reply subject under the reserved `_INBOX` prefix, publishes the request with that reply subject attached, and the service publishes its answer there. No queue was created, no correlation identifier was invented, and nothing was stored ([docs.nats.io request-reply](https://docs.nats.io/nats-concepts/reqreply), read 2026-12-26).
- **Load balancing is a queue group.** Add a queue name to a subscription and the server hands each message to one randomly chosen member of that group. It is an attribute of the subscription, not a thing you configure on the server ([docs.nats.io queue groups](https://docs.nats.io/nats-concepts/queue), read 2026-12-26).
- **Durability is a separate add-on.** Messages survive the moment of publication only if a stream captures them; streams, consumers, sequence numbers and Raft replication arrived in JetStream, on top of a bus that was designed to store nothing ([docs.nats.io JetStream](https://docs.nats.io/nats-concepts/jetstream), read 2026-12-26).

That ordering explains both halves of the system. What NATS is superb at is a mesh of small services exchanging requests at low latency, with one binary to run, no ZooKeeper or etcd beside it, no separate coordination service, and a configuration file that fits on a screen. Where it is thin is exactly where storage was bolted on: retention, replay, exactly-once, per-key ordering, and the governance of a namespace that anyone with publish permission can extend by naming a new subject. JetStream's vocabulary - stream, consumer, sequence, retention, duplicate window - feels borrowed late from the log world rather than grown from NATS' own model, because that is precisely what happened.

The consequence is worth saying plainly, because it is the sentence that decides most architecture reviews: **the architecture you choose is the answer to whether your messages were ever meant to be stored.** If a message is superseded by the next one - a live price, a cache invalidation, a health ping - the bus that stores nothing is the correct bus, and adding a log to it is cost without benefit. If a message must be replayed next Tuesday to rebuild a projection, or must be read by a service that was down when it was sent, then the bus was never the product: the log was, and NATS becomes a front door with a JetStream stream behind it, or it becomes the wrong answer.

### What NATS is, in one paragraph

NATS is an open-source, Apache-2.0 messaging system in which applications connect to a `nats-server` and exchange messages by subject without knowing each other's network addresses: core NATS is at-most-once publish-subscribe with two subscriber wildcards (`*` and `>`), queue groups for random load balancing, first-class request-reply with a reserved `_INBOX` reply prefix, and an optional MQTT and WebSocket interface on the same process; JetStream, also in the same binary, adds streams that capture subjects to memory or disk, server-side consumers that track position, three retention policies, at-least-once delivery with a duplicate-detection window, and Raft replication up to five replicas; and the whole thing is one binary with one configuration file, one monitoring HTTP port, and no external coordination service ([nats.io/about](https://nats.io/about/), [docs.nats.io what-is-nats](https://docs.nats.io/nats-concepts/what-is-nats), read 2026-12-26).

### The key facts, dated

| Fact | Value | Source (read 2026-12-26) |
|---|---|---|
| Version this guide describes | **NATS Server 2.15.4**, released **15 December 2026**; the 2.15 line began with 2.15.0 on **17 September 2026** | [github.com/nats-io/nats-server releases](https://github.com/nats-io/nats-server/releases) |
| Documentation version label | `Version: 2.15 (latest)` on every reference page | docs.nats.io reference pages |
| Licence | **Apache 2.0**, server and clients; confirmed unchanged in December 2026 | [nats.io/about](https://nats.io/about/); [synadia.com 15 Dec 2026](https://synadia.com/blog/introducing-synadia-enterprise-for-nats) |
| Governance | CNCF **Incubating 15 March 2018**, **Graduated 2 November 2026** (announced 10 November 2026 at KubeCon NA) | [cncf.io/projects/nats](https://www.cncf.io/projects/nats/) |
| First commit | **30 October 2010** | CNCF project page, LFX Insights panel |
| Core delivery semantics | At-most-once; no storage, no acknowledgement, no broker queue | [docs.nats.io core NATS](https://docs.nats.io/learn/core-nats) |
| Default max payload | **1 MB** (configurable to 64 MB; documentation advises against exceeding 8 MB) | docs.nats.io configuration reference, `max_payload` |
| Default max pending per connection | **64 MB** | docs.nats.io configuration reference, `max_pending` |
| Default stream duplicate window | **2 minutes** (`Duplicate Window: 2m0s`) | [docs.nats.io your first stream](https://docs.nats.io/nats-concepts/jetstream/streams) |
| Default stream replication | **R=1**; production floor **R=3**; **R=5 is the maximum** | docs.nats.io JetStream reference (`num_replicas`, max 5) |
| Ports (conventions in the documentation) | 4222 client, 6222 route, 7222 gateway, 7422 leaf node, 8222 monitoring | docs.nats.io topologies, clustering and monitoring chapters |
| Monitoring endpoints | `/varz`, `/connz`, `/routez`, `/jsz`, `/healthz` on `http_port` | [docs.nats.io monitoring](https://docs.nats.io/running-a-nats-service/nats_admin/monitoring) |

### The boundary this guide does not cross

Three sibling guides already own parts of the surrounding landscape, and this one deliberately does not repeat them:

- **[kafka_alternatives_guide.md](kafka_alternatives_guide.md)** owns the Kafka-alternatives taxonomy. Its §3.5 is a 16-line Kafka-versus-NATS sub-section with a nine-dimension table; §11 here extends the axes that table does not cover (dedupe window mechanics, per-key ordering, ops count, the inbox pattern) and cites its verdict rather than re-ranking NATS against Redpanda, Pulsar, RabbitMQ or Kinesis.
- **[solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md)** owns the Solace-alternatives landscape, and its §7 ("NATS, RabbitMQ and the Lightweight Alternatives") already judges NATS as a Solace replacement candidate. This guide does not re-argue that judgement; it supplies the mechanics the §7 verdict rests on.
- **[solace_platform_guide.md](solace_platform_guide.md)** owns Solace itself - product family, DMR, VPN tenancy, connection-based licensing. Where Solace appears here it is a comparison row, with a cross-reference, never a description.

What this guide owns is **NATS itself**: the model, the semantics, the operations, and the honest limits. Every version number, default, limit, date and capability below was checked at source during this pass, and every table that carries numbers names the page it came from and is dated `read 2026-12-26`. Where a claim is a vendor claim rather than a documented mechanism, it is labelled. Where a page was gated or unavailable, it is recorded in §16 rather than filled from memory.

**Reading conventions.** ✅ = verified at source this pass (URL in §15). ⚠ = flagged: approximate, vendor-claimed, secondary-source, or an inference from a documented mechanism. A number is never "≈" unless the source itself gives a range or an approximation.

---

## 2. The Project: Collison, Cloud Foundry, Synadia, the Licence and the CNCF Week

NATS is fifteen years old and has changed hands once, in a week, and then again more quietly in December 2026. A guide that describes its semantics without the history would miss the reason a bank's legal team asks about it, so the dates come first.

### The timeline, dated

| Date | Event | Source (read 2026-12-26) |
|---|---|---|
| **30 October 2010** | First commit in the repository | CNCF project page (LFX Insights: "First commit October 30, 2010") |
| 2011 | First release; originally written in Ruby as the messaging control plane for Cloud Foundry, later ported to Go | [Wikipedia: NATS Messaging](https://en.wikipedia.org/wiki/NATS_Messaging) - secondary source, flagged ⚠ for the lineage detail |
| 2017 | Synadia founded by the creators and maintainers of NATS; investors named as Forgepoint Capital, True Ventures, Bold Capital Partners, LDVP, Singtel Innov8, Accenture, Samsung Next | [cncf.io announcement, 1 May 2025](https://www.cncf.io/announcements/2025/05/01/cncf-and-synadia-align-on-securing-the-future-of-the-nats-io-project/) (the "About Synadia" boilerplate) |
| **15 March 2018** | Accepted into the CNCF at the **Incubating** level | [cncf.io/projects/nats](https://www.cncf.io/projects/nats/) |
| 2019 | NATS 2.0: accounts, users, NKeys, the operator model | nats.io blog archive (2.0 material referenced by CNCF programme pages); ⚠ date not re-verified at a release page this pass |
| 2021 | JetStream: streams, consumers, Raft replication | [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §3 (same date claimed there); ⚠ not re-verified at a release page this pass |
| **March 2025** | Synadia-affiliated maintainers hold a private vote to "exit CNCF"; minutes and the exit proposal are published in the CNCF foundation repository | [CNCF blog, 1 May 2025](https://www.cncf.io/blog/2025/05/01/protecting-nats-and-the-integrity-of-open-source-cncfs-commitment-to-the-community/) |
| **Late April 2025** | CNCF publishes its account of the episode: Synadia had notified CNCF of an intention to withdraw the project and "adopt the Business Source License (BUSL) for the NATS.io server"; a legal letter demanded control of the nats.io domain and the nats-io GitHub repository "within two weeks"; BUSL would have kept the code under commercial restrictions for up to four years | CNCF blog, updated 28 April and 1 May 2025 |
| **1 May 2025** | Joint announcement: the project stays in the CNCF. Synadia agrees to assign its **two NATS trademark registrations to the Linux Foundation**; the NATS domain name and GitHub repositories continue to be held by CNCF; the project remains under **Apache-2.0**; Synadia remains a major contributor and may build commercially on NATS, and a fork would have to ship "under a new name" | [cncf.io/announcements 1 May 2025](https://www.cncf.io/announcements/2025/05/01/cncf-and-synadia-align-on-securing-the-future-of-the-nats-io-project/) |
| 22 September 2025 | NATS Server 2.12 released; the project states it has moved to a **six-month release cycle** | [nats.io blog: NATS Server 2.12](https://nats.io/blog/nats-server-2.12-release/) |
| April 2026 | NATS Server 2.14 released | [nats.io blog: NATS Server 2.15](https://nats.io/blog/nats-server-2.15-release/) ("2.14 in April of this year") |
| **17 September 2026** | NATS Server 2.15.0 released | [github.com release v2.15.0](https://github.com/nats-io/nats-server/releases/tag/v2.15.0) |
| **2 November 2026** | Project page records the move to **Graduated** | [cncf.io/projects/nats](https://www.cncf.io/projects/nats/) |
| **10 November 2026** | CNCF announces graduation at KubeCon + CloudNativeCon North America, Salt Lake City | [cncf.io announcement](https://www.cncf.io/announcements/2026/11/10/cncf-announces-nats-graduation-solidifying-a-production-ready-foundation-for-messaging-across-cloud-and-edge/) |
| **15 December 2026** | Two things on the same day: NATS Server **2.15.4** released, and **Synadia Enterprise for NATS** announced (N-1 patches; Enterprise Extended, N-3) alongside the notice that from **15 January 2027** public patches will only land on the current minor line | [GitHub releases](https://github.com/nats-io/nats-server/releases); [nats.io blog](https://nats.io/blog/nats-server-release-process-changes/); [synadia.com](https://synadia.com/blog/introducing-synadia-enterprise-for-nats) |

### The author and the lineage

Derek Collison is named by both the CNCF and the project as the creator of NATS and the CEO of Synadia; in the May 2025 joint announcement he describes NATS as "a labor of love of mine for nearly 15 years" ([cncf.io, 1 May 2025](https://www.cncf.io/announcements/2025/05/01/cncf-and-synadia-align-on-securing-the-future-of-the-nats-io-project/), read 2026-12-26). That "nearly 15 years" is consistent with a first commit on 30 October 2010 and a 2011 release; the CNCF project page's own metric is the first commit date, which is the date used here.

The **Cloud Foundry lineage** is the part that is usually asserted and rarely sourced. In this pass, the primary project sources - nats.io, docs.nats.io, the CNCF project page - do not open with the Cloud Foundry story at all; the lineage claim (NATS originated as Cloud Foundry's messaging control plane, was written in Ruby, and was later ported to Go) is documented in the [Wikipedia article](https://en.wikipedia.org/wiki/NATS_Messaging) (read 2026-12-26), which is a secondary source. Mark it ⚠: probably true, widely repeated, not verified here at a primary artefact. The architectural consequence is nonetheless visible in the code's shape and is verified on every documentation page: NATS is very small, has no external dependencies, and is configured from one file - what you would write if your first customer was a platform that needed a message bus it could start in a second and embed in its own control plane.

### The licence, and the 2025 week that mattered

The licence is **Apache 2.0**. That is stated on nats.io/about ("NATS server and its clients are open source under the Apache 2.0 license"), restated in the May 2025 settlement, and restated again on 15 December 2026 by Synadia when it announced its commercial plans: "The NATS server's license is not changing and no NATS server code is being made closed source. It all remains fully open source under Apache-2.0, and the current minor release, including all its patch releases, stays free and open for everyone." (read 2026-12-26).

What happened in between is worth reading in the project's own words, because it is the strongest available evidence about how durable "open source" is as a supply-chain argument. The sequence, per CNCF's published account ([cncf.io blog, updated 1 May 2025](https://www.cncf.io/blog/2025/05/01/protecting-nats-and-the-integrity-of-open-source-cncfs-commitment-to-the-community/)):

1. Synadia-affiliated maintainers held what CNCF describes as a private vote to exit the CNCF, with minutes and an exit proposal later published in the `cncf/foundation` repository (March 2025).
2. The proposal sought "complete and exclusive governance" over the project, sole ownership of the NATS trademark and intellectual property, the return of the domain registration and sole administrative control of the GitHub organisation; the proposal stated that on leaving, Synadia would adopt the BUSL for the NATS.io server, with Apache named as the change licence.
3. CNCF states its counsel received a written demand for full control of the domain and the GitHub repository within two weeks, and that the demand disputed the enforceability of CNCF's project and trademark policies.
4. CNCF answered publicly, citing its charter's rule that a project added to the CNCF must transfer ownership of its trademark and logo assets to the Linux Foundation, and noting that under a BUSL the code would not be open source until after a delay "which could be up to 4 years".
5. On **1 May 2025** the two parties published a joint announcement. Synadia assigned its two NATS trademark registrations to the Linux Foundation; the domain and repositories stayed with CNCF; the project stayed on Apache-2.0; and the announcement explicitly leaves Synadia free to pursue commercial interests on top of NATS, with any fork required to use a new name.

The agreement also records a **$10,000 reimbursement to Synadia for trademark legal expenses** (CNCF, updated 28 April 2025). That detail is small and worth keeping, because it is the kind of term a bank's vendor-risk questionnaire can actually point at: the settlement was negotiated, not merely declared.

**Why a messaging guide keeps this.** The engineering argument for a lightweight alternative is usually made on footprint and latency, and lately on the claim that open source is safer than a proprietary broker whose licence can be revisited. The 2025 episode is the counter-example to that claim being self-evident: a lightweight project with a single dominant corporate contributor came within days of a relicensing attempt, and what stopped it was a foundation's charter, a trademark assignment made seven years earlier, and a negotiating position - not the licence file. The 2026 graduation is the reassuring epilogue, not a rebuttal of the week.

### The December 2026 change that is not a licence change

On 15 December 2026 the project announced a change to the **patch** policy, and Synadia launched two commercial plans the same day ([nats.io](https://nats.io/blog/nats-server-release-process-changes/), [synadia.com](https://synadia.com/blog/introducing-synadia-enterprise-for-nats), read 2026-12-26):

| Change | Detail | Effective |
|---|---|---|
| Public patch scope | Today patches are published for the 2.15 (N) and 2.14 (N-1) lines; from 15 January 2027 patches are published **only** for the current minor line (N) | 15 January 2027 |
| Transition window | 30 days after each new minor release during which public patches still land for N and N-1 | From the next minor release |
| `Synadia Enterprise for NATS` | Access to **N-1** patches, production support SLA | Announced 15 December 2026 |
| `Synadia Enterprise Extended for NATS` | Patch access up to **N-3** | Announced 15 December 2026 |
| Licence impact | None. Apache-2.0, no code closed; existing binaries and images remain published | Stated 15 December 2026 |
| Cadence | Six-month minor cadence continues; **2.16.0 planned for March 2027** | Confirmed in both posts and in the CNCF graduation release |

This is a genuine operational fact and belongs in a bank's file even though it is not a licence change: a team that upgrades once a year will, from January 2027, be running a line that receives no public security patches after its successor's 30-day transition window, and the documented remedy is a commercial subscription. It is not a smoking gun; it is the ordinary commercialisation of an open-source project by its principal sponsor, and it should be recorded as such in the exit-strategy appendix rather than in the risk register as a licensing event.

### The version being described

Everything in this guide was checked against **NATS Server 2.15.4, released 15 December 2026**, on the reference documentation labelled `Version: 2.15 (latest)`. The 2.15 line brought the "desired state metalayer" rework of stream and consumer scaling, evacuate endpoints, stream backup/restore v2, and - materially for §12 - a **default limit of 1000 consumers per stream** ([2.15 upgrade guide](https://docs.nats.io/release-notes/upgrade-to-2.15), read 2026-12-26). The patch 2.15.4 added post-quantum support: operator, account and user JWTs can be signed with ML-DSA, clients and leaf nodes can authenticate with ML-DSA NKeys, and `ocsp.allowed_clockskew` defaults to **30 seconds** ([v2.15.4 changelog](https://github.com/nats-io/nats-server/releases/tag/v2.15.4), read 2026-12-26).

Two version-skew facts a rollout plan needs, both from source: the 2.15 upgrade guide **recommends upgrading from at least v2.14.7** before moving to 2.15.x "due to the desired state changes in the metalayer"; and Wikipedia's infobox still listed 2.15.3 (11 November 2026) as the stable release on the day this pass read it, one patch behind GitHub - a reminder that third-party version data lags the repository and should never be the source for a change record.

---

## 3. The Subject Space: Addressing Without a Queue

A subject is a string of characters that names a channel; publishers and subscribers find each other through it and through nothing else. The documentation's wording is precise and worth keeping verbatim in the design note: "A subject is a string of characters that forms a name which publishers and subscribers use to find each other. It acts as the address for message routing within NATS. Subjects are case-sensitive and can contain any UTF-8 characters except whitespace, tabs and line breaks." ([docs.nats.io subjects](https://docs.nats.io/nats-concepts/subjects), read 2026-12-26).

### Anatomy

- **Tokens** are separated by `.` (dot). `payments.instruction.created` has four tokens. The dot is the hierarchy: it enables grouping and it enables wildcards.
- **Recommended alphabet**: alphanumerics plus `-` (dash) and `_` (underscore). Other UTF-8 is technically permitted and is a bad idea, because it travels through every dashboard, log line and grep in the estate.
- **Reserved characters**: `.` (the hierarchy delimiter, cannot be part of a token), `*` and `>` (wildcards, cannot appear in a published subject name), whitespace (not allowed). Verified at the "Reserved Characters" section of the subjects page.
- **Reserved prefixes**: subjects beginning with `$` are reserved for system use - `$SYS` (system subjects), `$JS` (JetStream API subjects), `$KV` (key-value store), `$O` (object store), `$SRV` (service API) - and `_INBOX` is reserved for auto-generated reply subjects. Same page, "Reserved Prefixes" section.
- **Naming guidance from the documentation**: start general and get specific (`app.region.service.entity.action`), keep it to "~16 tokens and under 256 characters total", be consistent, and design with wildcards in mind. Same page, "Best Practices".

### The two wildcards, and the asymmetry

| Wildcard | Matches | Position | Example |
|---|---|---|---|
| `*` | Exactly **one** token | Any token position | `orders.*.placed` matches `orders.retail.placed` and `orders.wholesale.placed`, not `orders.retail.eu.placed` |
| `>` | **One or more** tokens | **Last** token only | `orders.>` matches `orders.created` and `orders.created.eu.1`; the docs state `>` "matches one or more tokens and can only appear at the end of a subject" |

The asymmetry that matters in migration and in design review is directional: **wildcards are subscriber-only.** "While publishers always send to a fully specified subject, subscribers can use wildcards to receive messages from multiple subjects" (subjects page, read 2026-12-26). A publisher cannot publish to `orders.*`. This is the same rule Solace applies to its topic tree, and it is the opposite of a name-pattern API where either side may pattern-match.

The second asymmetry is at the edge of the hierarchy, and it is a common source of off-by-one confusion in filters that came from AMQP or MQ-style `#` semantics: `>` is defined as *one or more* tokens, so a pattern like `audit.>` is not documented as matching the bare `audit` subject. The sibling guide records the same finding and contrasts it with RabbitMQ, where `#` matches zero or more segments ([solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) §7, read 2026-12-26 for that guide's claim). Design subject trees so that a leaf is never relied on to be matched by its parent's `>`.

### What subject addressing guarantees - and what it does not

Guaranteed, because the server resolves interest at delivery time ([docs.nats.io publish-subscribe](https://docs.nats.io/learn/core-nats/publish-subscribe), read 2026-12-26):

- **Location transparency**: the publisher holds no list of subscribers; it names a subject and the server resolves interest across the whole connected fabric, including routes to other servers, gateways to other clusters and leaf node links to the edge.
- **Fan-out without copying per subscriber at the publisher**: one publish, N copies, and the publisher's code does not change when N changes.
- **Dynamic membership**: subscribers join and leave the interest graph freely; a service that starts after the publisher's code was written still receives the next message.
- **Hierarchical filtering**: a subscriber can express "everything under `payments.`" without the publisher knowing that anyone is listening at that level.

Not guaranteed, and these are the properties no amount of subject design can buy:

- **No delivery.** A publish with no interest is a silent no-op: "The server finds no matching entry in the interest graph, so there's nothing to deliver to, and the message is discarded... The publisher can't tell 'delivered to three subscribers' from 'delivered to nobody' - both look like a successful publish" (publish-subscribe page, read 2026-12-26).
- **No ordering across subjects.** Ordering in core NATS is whatever the network and the per-connection delivery produced; there is no global sequence number, because there is nothing that stores one.
- **No de-duplication, no replay, no acknowledgement** - those live in JetStream, where a stream's *sequence number* is assigned on capture.
- **No namespace ownership.** Nothing in the core authorises "this team owns `payments.>`". Ownership is either a permission list in an account, or nothing. That gap is the substance of §13's governance objection, and the partial remedies are subject permissions (§8) and server-side subject mapping (`mappings` in the configuration reference, read 2026-12-26).

### Why there is no queue in the core

The word "queue" appears in NATS in exactly one place, and it is not a data structure. A **queue group** is a name attached to a subscription; the server's job is unchanged - resolve interest, deliver a copy - except that among the subscribers that share a queue name, only one copy is delivered to one randomly chosen member ([docs.nats.io queue groups](https://docs.nats.io/nats-concepts/queue), read 2026-12-26). There is no queue object to create, no depth to monitor, no message that sits in a queue waiting for a worker. If no worker is connected, the message is gone; if a worker takes a message and crashes, nothing redelivers it.

That is the design, and it is coherent: a queue is a store with a policy, and NATS core stores nothing. The cost is that the four things people usually mean by "a queue" - durability, redelivery, a dead-letter destination, and competing-consumer safety - are properties of JetStream consumers, and they arrive with JetStream's own vocabulary (retention policy, ack policy, ack wait, max deliver).

### How the inbox pattern makes request-reply a subject

Request-reply in NATS is not a protocol feature with its own frame types. It is the pub/sub model used twice. The documentation's six steps, verified at source ([docs.nats.io request-reply](https://docs.nats.io/nats-concepts/reqreply), read 2026-12-26):

1. The client creates a unique reply subject (an **inbox**), conventionally `_INBOX.<nuid>`.
2. The client subscribes to that reply subject.
3. The client publishes the request, carrying the reply subject.
4. The service receives the request and reads the reply subject from it.
5. The service publishes the response to the reply subject.
6. The client receives the response.

Three details make this more than a curiosity:

- **The subscription is a wildcard, held per connection.** The monitoring chapter's `/connz` example lists a connected service whose subscription list is exactly `_INBOX.>` alongside its service subject ([docs.nats.io monitoring chapter](https://docs.nats.io/running-a-nats-service/nats_admin/monitoring), read 2026-12-26). A client that makes many requests subscribes once to `_INBOX.>` and multiplexes replies by token; the inbox is a subject pattern, not a resource the server allocates per request. Consequences follow immediately: request-reply works across clusters, gateways and leaf nodes with no extra configuration, because it is the same interest propagation as any other subscription; and the reply path is not special-cased, so it inherits core NATS' at-most-once semantics exactly.
- **"No responders" is a distinct signal from a timeout.** "When there are no subscribers for the request subject, NATS server will return a 'no responders' error immediately" (request-reply page). A timeout is a different event: the request was published, no reply arrived within the client's deadline. The distinction - instant negative versus unknown - is the mechanical heart of §14's worked example.
- **Multiple responders are a first-class pattern.** With a plain subscription, every responder replies and the client's `request()` returns the first response (scatter-gather is the documented pattern name for "all services respond"); with a queue group, one member answers, which is the documented "load balancing" pattern. Same mechanism, two subscription shapes.

The thesis in one image: **the inbox is the proof.** NATS implements remote procedure call, service discovery, and a timeout contract, without inventing a queue, a correlation table, or a store - because a caller that subscribes to a throwaway address and a callee that publishes to it is just addressing used twice.

---

## 4. Core NATS Semantics: At-Most-Once, Read Carefully

The documentation states the guarantee in one sentence and then immediately tells you what it excludes: "**core NATS is at-most-once**. A message reaches every interested subscriber that's connected at the moment of publish, at most once. If a subscriber is offline, restarting, or not subscribed yet, it never sees that message. The server does not store it for later." ([docs.nats.io core NATS](https://docs.nats.io/learn/core-nats), read 2026-12-26).

Read carefully, "at-most-once" is doing more work than it looks like it is doing.

### What the guarantee says, clause by clause

| Clause | Meaning | Consequence an architect must write down |
|---|---|---|
| "every interested subscriber" | Interest is resolved **at the instant the message arrives**; the interest graph is the routing table | A subscriber that subscribes one millisecond later does not get the message, and the publisher cannot know |
| "connected at the moment of publish" | A subscriber whose connection is up but whose socket buffer is full is a **slow consumer**, not an offline one - a different failure with different mechanics (§ below) | "Up" and "keeping up" are not the same state |
| "at most once" | No retry, no redelivery, no acknowledgement | There is nothing to ack: there is no queue in the middle to hold a redelivery |
| "The server does not store it for later" | There is no backlog, and therefore no lag metric to alert on | The on-call signal for core NATS is drops and disconnects, not lag |
| No interest at publish time | "A publish with no interest is a silent no-op: no error, no stored backlog" | A whole class of silent application bugs: publishing to a subject nobody listens to looks exactly like success |

The documentation is unusually direct about the last one: "The publisher can't tell 'delivered to three subscribers' from 'delivered to nobody' - both look like a successful publish. If the warehouse is restarting when an `orders.created` message is published, that message is gone." (same page, "When nobody is listening"). NATS does not pretend otherwise; it says the behaviour is intentional because it keeps the core small and fast, and it is right when each message is superseded by the next one - a live price, a current temperature, a cache invalidation. That list of good fits is the documentation's own, and it is a better test than any architecture diagram: **if a newer message makes the older one worthless, core NATS is the right bus.**

### Queue groups: what they do, and what they emphatically do not do

A queue group is a name on a subscription. Verified behaviour ([docs.nats.io queue groups](https://docs.nats.io/nats-concepts/queue), read 2026-12-26):

- **One member receives each message.** "When subscribers share a queue name, NATS delivers each message to only one randomly chosen member of that group."
- **Selection is random per message and is not load-aware.** The documentation is explicit: "Selection is random per message and does not account for how busy a member is."
- **Membership changes redistribute automatically.** "A member stops receiving messages only when its subscription or connection goes away, including when the server disconnects it as a slow consumer; the server then picks among the remaining members."
- **Queue groups operate at the subject level.** Subscribers still filter by subject; the queue group adds distribution logic on top.
- **Queue groups compose with request-reply.** A service that subscribes with a queue name is the documented "one service responds (load balancing)" pattern; without a queue name it is "all services respond (scatter-gather)".
- **Geo-affinity applies in super-clusters**: queue-group traffic prefers a local member and crosses a gateway only when no local worker can serve it ([docs.nats.io super-clusters](https://docs.nats.io/learn/topologies/super-clusters), read 2026-12-26).

| A queue group does | A queue group does not |
|---|---|
| Deliver each message to exactly one member of the group | Confirm delivery to the publisher |
| Rebalance when a member leaves or is disconnected | Track which messages a member is still processing |
| Give you "one worker gets it" semantics with no broker-side configuration | Redeliver a message if the member crashes after receiving it |
| Work across a cluster, a super-cluster and leaf nodes through ordinary interest propagation | Preserve order within the group (selection is random per message) |
| Let you scale workers by starting processes | Buffer anything: with no member connected, the message is dropped |
| Express a job-queue *shape* at the subscription | Give you a job-queue *guarantee*: no ack, no retry, no dead letter |

The gap between the last row of each column is where most "we'll just use NATS as our queue" mistakes live. The four things people mean by a queue - durability, redelivery, a dead-letter destination, and safe competing consumption - are JetStream consumer properties (§6), and they carry JetStream's vocabulary and JetStream's costs.

### Request-reply and the semantics of a timeout

Three facts, all verified at the request-reply page (read 2026-12-26), set up the worked example in §14:

1. **The reply is a second publish.** The service reads the reply subject out of the request and publishes its answer to it. The reply path is ordinary core NATS: at-most-once, interest-resolved, dropped if the requester has gone.
2. **"No responders" is immediate and unambiguous.** When there are no subscribers for the request subject, "NATS server will return a 'no responders' error immediately". That is the server telling you, definitively, that the request had no addressee. Nothing was processed, because nothing received it.
3. **A timeout is neither of those.** A timeout is a client-side deadline expiring with no reply in hand. The server has no idea the client gave up; the publication already happened; the service may have received the request, may be executing it, may have executed it and published a reply that was lost because the requester's inbox subscription had already gone.

The documentation itself frames the second case as an ordinary consequence of the model, and its "multiple responders" section illustrates the boundary: with two plain subscribers on one subject, "only the first response is returned", and the loser's answer is simply discarded - a reply that was published and never received, which is exactly the shape of a timeout, minus the deadline.

**The rule to carve onto the whiteboard: in NATS, a timeout means "unknown", not "not delivered".** `no responders` means not delivered. A published core message with no interest is not delivered. A request that timed out may well have been delivered and acted on. The next section's slow-consumer mechanics and §7's JetStream acknowledgement mechanics are the two places where the difference is either amplified or (partially) closed.

### Slow consumers: pending limits, drops, and the default that stalls rather than drops

Core NATS does not have infinite buffers, and the documentation says what happens when a subscriber cannot keep up. The relevant configuration, all verified at the configuration reference (read 2026-12-26):

| Setting | Default | What it bounds / does |
|---|---|---|
| `max_pending` | **64 MB** | "Maximum number of bytes buffered for a connection"; applies to client connections. Not reloadable. The reference also notes that "applications can also set `PendingLimits` (number of messages and total size) for their subscriptions" - so the per-subscription bound is a client-side knob, set by the application |
| `max_payload` | **1 MB** | Maximum bytes in a message payload; may be raised (docs: "not recommended to use values over 8MB but `max_payload` can be set up to 64MB"); must be ≤ `max_pending` |
| `write_deadline` | **10 s** | "Maximum number of seconds the server will block when writing. Once this threshold is exceeded the connection will be closed" |
| `no_fast_producer_stall` | **false** | "Do not stall a fast producer when a consumer cannot keep up. The server drops messages to the slow consumer instead." Default `false` means the opposite of its name: by default the server **stalls the producer**, and only when this is set does it drop for the slow consumer |
| `max_closed_clients` | **10 000** | How many closed connections the server keeps for `/connz` reporting |

What this means in one sentence, and it is a sentence most NATS readers get wrong: **the default behaviour under back-pressure is to slow the publisher down, not to silently discard for the subscriber; the server disconnects a consumer that is a slow consumer, and the `slow_consumers` counter in `/varz` is where you watch it** ([monitoring chapter](https://docs.nats.io/running-a-nats-service/nats_admin/monitoring): "`slow_consumers` is the number of clients the server has disconnected for not keeping up; on a healthy node it stays at `0`", read 2026-12-26). The queue-group documentation adds the interaction with load balancing: a slow consumer that the server disconnects stops receiving, and the server picks among the remaining members.

Two honest qualifications:

- **A drop and a disconnect are both "message not delivered".** Whichever path a deployment takes - stalled producer at the default, dropped messages with `no_fast_producer_stall`, or connection closed at `write_deadline` - the outcome for the message in flight is the same class: gone, with no per-message record. The difference is who pays: the publisher (stalled), the subscriber (dropped), or the connection (closed).
- **There is no per-subscriber backlog metric to alert on**, because there is no backlog. The observable signals are `slow_consumers`, `pending_bytes` per connection in `/connz` (`?sort=pending` returns "the ten connections with the most data queued... the clients most likely to fall behind"), and the client-side error callbacks. That is a thinner observability surface than a log's consumer lag, and it is thin by design.

---

## 5. Topology and Clustering: Routes, Gateways, Leaf Nodes

NATS grows by composing servers, and the documentation is explicit that the application does not change: "The same server binary and the same client code run on every shape, so you change the deployment rather than the code." The four shapes, in the order the documentation walks them, are single server, cluster, super-cluster, and leaf nodes ([docs.nats.io topologies](https://docs.nats.io/learn/topologies), read 2026-12-26).

### The four shapes

| Shape | What joins it | Port convention | When it is the right shape |
|---|---|---|---|
| **Single server** | Nothing | 4222 | Development, and genuinely small single-site deployments with a real backup story elsewhere |
| **Cluster** | **Routes** - every server holds a route to every other server, a **full mesh** | 6222 (routes) | Production within one site or one low-latency region: survives a server loss, shares interest |
| **Super-cluster** | **Gateways** - cluster-to-cluster connections | 7222 | More than one region: "joins two independent clusters into one logical system without combining them into a single mesh" |
| **Leaf node** | An **outbound** connection from a leaf to a hub | 7422 (leaf listener on the hub) | Edge sites that can only dial out: "Nothing on the internet can dial into it. The factory can only reach out" |

### Routes: full mesh, seeded or gossiped

A cluster is a full mesh of routes; a server can be given explicit seed routes in its configuration, and it then learns the rest by gossip, so a three-node cluster can be built by pointing every node at one seed. Verified configuration defaults for the cluster block ([reference/config/cluster](https://docs.nats.io/reference/config/cluster), read 2026-12-26): route port **6222**, `ping_interval` **2m**, `ping_max` **2** (unanswered pings before the route is closed), `write_deadline` **10s** for route writes, `pool_size` **3** (connection pool for non-pinned accounts), `connect_retries` **0** (do not retry discovered routes by default), and an `accounts` list that **pins** an account to its own dedicated route connection - the mechanism that stops one tenant's bulk traffic from sitting in front of another's control messages. `no_advertise` suppresses gossip of client URLs.

The full mesh is the honest cost. Every server holds a route to every other server, so an n-node cluster holds **n(n−1)/2** routes. Arithmetic, from the documented full-mesh statement:

| Cluster size | Route pairs | Note |
|---|---|---|
| 3 | 3 | The minimum that tolerates one loss with quorum (§7) |
| 5 | 10 | |
| 7 | 21 | |
| 9 | 36 | The documentation's own caution about stretching a mesh is in the super-cluster page |

That is why the documentation frames the super-cluster as the answer to distance rather than size: "Stretch one cluster across both regions and every server holds a route to every server in the other region - a full mesh running over the slow link... A full mesh assumes the members are close together" ([super-clusters](https://docs.nats.io/learn/topologies/super-clusters), read 2026-12-26).

### Gateways and geo-affinity

A gateway is not a route. "A route ties two *servers* together and assumes they're close; a gateway ties two *clusters* together and assumes they're far apart." Each server opens **one gateway connection to each other cluster**, never one to every remote server, so the mesh stays local however many servers each cluster runs (same page).

Two gateway behaviours decide the design, both verified:

- **Interest-based forwarding.** "A gateway forwards a message to another cluster only when that cluster has a subscriber for it." If nobody in `west` subscribes to `orders.created`, none of the thousands per second published in `east` cross the link.
- **Geo-affinity.** Queue-group and request traffic prefers a local worker; the gateway is crossed only when no local member can serve the request. This is the property that makes a super-cluster usable for request-reply across regions: a Singapore requester gets a Singapore responder unless there is none.

### Leaf nodes: the edge, and the account binding

A leaf node is "a NATS server that opens an *outbound* connection to a remote NATS system and bridges subject interest across it". The direction is the whole point: the factory dials the hub, the hub never dials the factory, so no inbound firewall rule and no public address is needed on the factory side. Once connected, the leaf is an ordinary server to its local clients, and the bridge carries only subjects that have interest on the other side - "the same interest propagation clusters use internally; the leaf just extends it across one outbound hop". The leaf declares `leafnodes.remotes` with a `urls` field; the hub accepts leaf connections on the leaf listener, conventionally **7422** ([leaf nodes](https://docs.nats.io/learn/topologies/leaf-nodes), read 2026-12-26). Leaf connections bind to an account, and JetStream streams can be mirrored or sourced across a leaf using JetStream domains - the mechanism the documentation points at for edge-to-core retention.

### How a message crosses a cluster, in six steps

Reconstructed from the documented mechanics (this is a synthesis; the individual statements are sourced, the ordering is ⚠ inference):

1. The publisher opens one connection to any server in the cluster and publishes to a subject.
2. Subscription interest has already been propagated across the route mesh, so every server knows which of its peers has a subscriber matching the subject.
3. The receiving server delivers locally and forwards one copy over each route to a peer with matching interest; the forwarding is interest-based, which is why a cluster of nine servers does not carry nine copies of everything.
4. Queue-group selection happens among the group's members, with local preference (the same geo-affinity behaviour documented for gateways).
5. If the message is matched by a stream, the JetStream layer stores it: the stream leader appends, replicates to a quorum, and answers the publisher's `PubAck` (§7).
6. In a super-cluster the message crosses a gateway only if the far cluster advertised interest; in a leaf topology only if the far side of the leaf link did.

The documentation's own framing of the two layers is the sentence worth keeping: "The topology moves messages, and JetStream persists and replicates them" - core messaging and JetStream are "a separate layer on the same fabric" ([topologies](https://docs.nats.io/learn/topologies), read 2026-12-26).

### Cluster size guidance: what is documented and what is not

This is one of the places where an honest guide has to report a gap rather than fill it. What is documented, all read 2026-12-26:

| Guidance | Value | Source |
|---|---|---|
| Minimum for a Raft quorum | **3** servers ("RAFT needs a majority, so the mechanism only appears once three servers are talking") | [clustering chapter](https://docs.nats.io/running-a-nats-service/configuration/clustering) |
| Recommended production floor for a stream | **R=3** ("R=3 tolerates one server failure... the production floor") | [surviving node loss](https://docs.nats.io/learn/jetstream/surviving-node-loss) |
| Maximum stream replication | **R=5** ("Five is the maximum a stream supports"); reference field `num_replicas` has minimum 0, maximum 5 | surviving node loss; [stream create reference](https://docs.nats.io/reference/jetstream/api/stream/create) |
| Route topology | Full mesh, n(n−1)/2 routes; cross-region meshes are discouraged in favour of gateways | topologies / super-clusters |
| Published upper bound on cluster size | **Not found** in docs.nats.io, nats.io or the nats-server repository during this pass | §16 |

So: **three is documented as the minimum and five as the maximum replication factor, and there is no documented "maximum cluster size" figure.** Anything you have read that quotes a node count as a hard NATS limit did not come from these sources. What can be said from the documented mechanics is structural: the full mesh makes route count quadratic, which is why the documentation's answer to distance is gateways and its answer to edge is leaf nodes rather than a bigger cluster. The cluster-size claim that the operator needs to make is therefore a resource claim (CPU, disk I/O, route count, quorum latency between the three replicas), not a product limit - and in a bank that makes it a load test, not a citation.

**Verified mechanism versus vendor claim, stated once for the whole guide.** The mechanisms in this section (routes as a full mesh, gateways as cluster-to-cluster with interest-based forwarding and geo-affinity, leaf nodes as outbound interest bridges, the port conventions, the cluster defaults) are documented behaviour and are ✅. The performance claims that appear on the project's marketing pages - "millions of messages per second", "sub-millisecond latency", "typically ~15MB" of memory ([docs.nats.io what-is-nats](https://docs.nats.io/nats-concepts/what-is-nats); [nats.io/about](https://nats.io/about/) says "less than 20MB of RAM") - are vendor claims ⚠ with no published test conditions on those pages in this pass, and this guide quotes no latency figure of its own. The one measured before/after comparison found at source is a third party's own report: Sophotech, after adopting NATS in 2025 for a ~50-service Kubernetes cluster, reported 99th-percentile latency falling from about 150 ms to about 40 ms, operations time from several hours a week to under one, and burst queuing delays from minutes to seconds ([CNCF graduation announcement, 10 November 2026](https://www.cncf.io/announcements/2026/11/10/cncf-announces-nats-graduation-solidifying-a-production-ready-foundation-for-messaging-across-cloud-and-edge/), read 2026-12-26). One migrator's numbers, published by the vendor's foundation, with no method attached - useful as a shape, useless as a benchmark.

---

## 6. JetStream: Durability Bolted Onto a Bus That Stores Nothing

JetStream's own documentation opens by conceding the thesis: "Core NATS delivers messages only to subscribers connected at the moment of publication - at most once, never replayed. JetStream adds a persistence layer on top, giving you at-least-once delivery - messages survive restarts and can be replayed." And the sentence that describes what was actually added is about time: "Core NATS already decouples publisher and subscriber from each other... JetStream extends that decoupling to time - the two no longer need to be online at the same moment." ([docs.nats.io JetStream](https://docs.nats.io/nats-concepts/jetstream), read 2026-12-26).

### The three objects

| Object | Definition at source | What it means in practice |
|---|---|---|
| **Stream** | "A stream is a server-side store of messages, bound to one or more subjects"; "When a publisher sends a message to a matching subject, the server appends it to the stream and assigns it a sequence number" | Names are case-sensitive and cannot contain `.`, `*`, `>`, spaces or slashes; the reference pattern is `^[^.*>]*$` |
| **Consumer** | "A consumer is a server-side, stateful view of a stream that tracks how far a client has progressed" | Several consumers read one stream independently, each with its own position; the server holds the cursor, not the application |
| **Client** | "The application that connects to a consumer, receives messages and acknowledges each one" | An acknowledgement advances the consumer's cursor; "if a message isn't acknowledged in time, the server redelivers it, which is what gives you at-least-once delivery" |

### One subject, one stream - and therefore no partition

This is the structural fact that answers "is JetStream partitioned like a log?" The documentation states it as a rule with a worked rejection: "Only one stream can keep a given subject. If you try to create a second stream whose subjects overlap `orders.>`, the server turns it down", and the check covers any overlap, not just an identical filter: "`ORDERS` keeps `orders.>`, so a new stream asking for `orders.*`, or even the single subject `orders.created`, is turned down the same way... When a message lands on a subject, JetStream always knows which stream it goes into." Overlapping subjects are handled by **mirrors** and **sources**, which copy between streams, not by partitioning one stream ([docs.nats.io your first stream](https://docs.nats.io/nats-concepts/jetstream/streams), read 2026-12-26).

Therefore:

- **There is no partition key and no partition count.** A Kafka topic is split by key into N partitions, each with its own ordered log and its own consumer; a NATS stream is one ordered sequence of captured messages, and its ordering guarantee is *the sequence number within that one stream*.
- **A "partition" in NATS is a stream you create yourself**, on a subject subtree you choose. You partition by naming: `payments.sg.>` becomes one stream and `payments.hk.>` another. The server will not hash a key for you, will not rebalance as streams grow, and will not stop you from writing code that depends on both.
- **Ordering is per stream, per subject subtree, in capture order** - "Every peer applies the same entries in the same sequence, so all three copies of `ORDERS` converge on the identical message log" ([replication and R=3](https://docs.nats.io/learn/clustering/replication-and-r3), read 2026-12-26). There is no documented per-key ordering: if two messages for the same customer land in the same stream, they are ordered by arrival; if they land in two different streams, nothing relates them.
- **Work-queue consumers get a constraint for free from the same design**: "consumers must use non-overlapping subject filters" ([stream create reference](https://docs.nats.io/reference/jetstream/api/stream/create), `retention: workqueue`), because "first ack removes the message" has to be well-defined per message.

### The defaults, which are the thing most deployments are actually running

Verified at the stream page, whose `--defaults` output is quoted in the documentation (read 2026-12-26):

| Field | Default | Note |
|---|---|---|
| `Replicas` | **1** | "If that server goes down, the stream goes down with it" |
| `Storage` | **File** | Memory is faster and lost on restart; storage type is a property of the whole stream, and an R=3 stream cannot mix disk and RAM copies |
| `Retention` | **Limits** | `interest` and `workqueue` are the alternatives |
| `Discard Policy` | **Old** | `new` rejects new messages at the limit |
| `Duplicate Window` | **2m0s** | "For two minutes after a message is stored, the server turns away a second message that carries the same `Nats-Msg-Id` header" |
| `Maximum Messages` / `Bytes` / `Age` / `Message Size` | **unlimited** | The page is blunt about the consequence: "the `ORDERS` stream then keeps every order it ever stored until the disk fills up, and a full disk takes the server down with it" |
| `Maximum Consumers` | **1000** | New in 2.15 as a server-side default; the upgrade guide says an explicit `max_consumers` on the stream or account raises it, and the 2.15 blog notes `-1` restores pre-2.15 behaviour |
| `Acknowledgments` | **true** | |
| `num_replicas` (API) | min **0**, max **5**, default **1** | |
| `duplicate_window` (API) | default `0`, meaning "use the server default" (i.e. the 2m0s above) | |

The stream name is permanent: "There's no rename... The only way to 'rename' `ORDERS` is to delete it and create a new stream, which loses every order already stored" (same page). For a bank that is a change-control statement: a stream name is an interface.

### Retention policies: three answers to "when may a message leave?"

Verified at the retention-policies page (read 2026-12-26). All three are visible in the stream configuration, exactly one of them applies, and **limits apply under all three as a backstop** - retention adds a second reason a message can leave, it does not replace the first.

| Policy | What removes a message | Documentation's own use case | Failure mode |
|---|---|---|---|
| **Limits** (default) | `MaxMsgs`, `MaxBytes` or `MaxAge`, whichever hits first. Consumer acks have no effect | "An audit log or event history... you want to replay from any point" | Grows until a limit is set; the default is *no* limit |
| **Interest** | Removed once **every** consumer whose filter covers it has acked; a message on a subject with no interested consumer is "removed right away" | "A fan-out where every consumer must process each message" | A consumer that never acks holds every message forever, and a consumer created later cannot replay history - "if no consumer is interested in a subject, a message on that subject is removed right away" |
| **WorkQueue** | Removed when **one** consumer acks; "The first ack removes the message for everyone" | "A job queue where each message is work for one worker" | Consumers must use non-overlapping filters; there is no fan-out |

That "removed right away" clause in the Interest policy is the one that surprises people: an Interest stream created before its consumers exist is a stream that discards what it captures.

### Push versus pull consumers

| Shape | How it works | Where the docs use it |
|---|---|---|
| **Push** | The server delivers to a subject the client is subscribed on; a consumer is bound to a delivery subject | The JetStream primer's basic pattern |
| **Pull** | "the `shipping` consumer delivers the next message to a worker when the worker asks. That ask is a pull" | The consumer chapter: "A consumer is a server-side cursor over the stream" |

Two pull patterns are named and are the same in every client library: **fetch** ("asks for a batch of up to N messages... returns when the batch is full or when a timeout expires") and **consume** ("a continuous flow... runs until you stop it"). "Use fetch when your code wants control over each round... Use consume when you want a long-running worker." Scaling is by pointing several workers at the **same** consumer: "the server hands each stored order to exactly one worker", which is the durable analogue of a queue group - and the documentation contrasts the two directly ([worker pool](https://docs.nats.io/learn/jetstream/worker-pool), read 2026-12-26).

### Acknowledgements, redelivery, and the duplicate window

- **AckWait default 30 s**: the worker-pool page's own comment describes the mechanism: "stop one worker right after it pulls a message but before it acks. After AckWait (30s default), the server redelivers that message to one of the surviving workers" (read 2026-12-26).
- **Ack policies**: the documentation's examples use `explicit` acknowledgement (`AckPolicy.Explicit`); the server's own release notes reference `AckAll`, where acknowledging a later message also acknowledges the unacknowledged ones below it. Both are attested in this pass; the third enumeration value is not (§16).
- **The duplicate window is a stream setting, not a header and not a broker-wide switch.** "The tracking window is a stream setting, not a header: it's the `Duplicate Window`" ([publishing](https://docs.nats.io/learn/jetstream/publishing), read 2026-12-26). Inside the window, a second message with the same `Nats-Msg-Id` is refused and the `PubAck` returns the original sequence with `duplicate: true`; the window is **2 minutes by default**, measured from when the message was stored.
- **The publish contract, stated by the docs in a way that matters for §14**: "a network timeout means no confirmation, not no write: the server may have stored the message and the ack got lost on the way back. So handle a failed publish by retrying it or reporting the failure - and make the retry safe with the `Nats-Msg-Id` header" (publishing page, read 2026-12-26). NATS' own documentation makes the same point as this guide's §14, in the same words: a timeout is not a non-delivery.

### What JetStream is not

| Claim | Reality, at source |
|---|---|
| "JetStream is a partitioned log" | No partitions, no keys, no rebalancing. One subject belongs to exactly one stream; a stream is one ordered sequence |
| "JetStream gives per-key ordering" | Ordering is per stream in capture order. Per-key ordering is something you build by choosing a subject hierarchy that puts a key's messages in one stream |
| "JetStream gives exactly-once" | At-least-once plus a 2-minute duplicate-detection window on publish, and redelivery of anything not acknowledged within `AckWait` (30 s default). Dedupe is bounded by the window; redelivery is bounded by the consumer's configured limits |
| "JetStream has consumer groups" | It has consumers, shared by many clients - the closest analogue, with server-side cursors instead of offsets |
| "JetStream replaces Kafka" | No connector ecosystem of Kafka Connect's shape, no stream processing library, no schema registry; the stream reference documents no automatic log compaction by key - what it does document is `allow_rollup_hdrs`, under which a `Nats-Rollup` header replaces the contents of a stream or subject "with a single new message" ([kafka_alternatives_guide.md](kafka_alternatives_guide.md) §3.5 reaches the same verdict) |

Two higher-level abstractions sit on top and are worth naming because they falsify "JetStream is just a log": the **key-value store** and the **object store**, both "built on top of streams and consumers" ([JetStream page](https://docs.nats.io/nats-concepts/jetstream), read 2026-12-26). They use the reserved `$KV` and `$O` subject prefixes from §3.

---

## 7. Durability and Failure: What R3 Actually Promises

The documents are unusually precise here, and the precision is the point: JetStream's durability is a promise about **quorum**, and the documentation itself lists three ways that promise is narrower than "the message is safe". Everything in this section is from the JetStream "surviving node loss" page, the replication-and-R3 page and the stream reference (read 2026-12-26).

### Two independent choices: replicas and storage

| Choice | Values | What it buys | What it does not |
|---|---|---|---|
| **Storage** | `file` (default) or `memory` | `file` survives a server restart; `memory` does not - "restart that server and its copy is gone" | Storage type is a property of the **whole stream**: "An R=3 stream is all file or all memory; you can't mix a disk copy with two RAM copies" |
| **Replicas** | 0–5, default **1** | R=3 "tolerates one server failure... the production floor"; R=5 "tolerates two simultaneous server failures... Five is the maximum a stream supports" | Replicas do not make a memory stream survive a simultaneous restart of the whole group: "R=3 memory storage survives a single server crash through its replicas but loses everything if the whole group restarts at once" |

The combination the documentation names as the durable default for important streams is **R=3 with file storage**: three copies, each on disk. The combination most laptops and many first deployments run is R=1 file - one copy, one disk, no fault tolerance: "Lose that one server and you lose the stream: every message and every consumer's position."

### A write, end to end

The documented sequence (replication-and-R3 page):

1. The publisher sends to the **stream leader**. Every write goes through the leader; followers never take writes directly.
2. The leader **appends** the entry to its own log. Local, not yet durable across the group.
3. The leader sends an **append entry** to each follower; each writes it and acks.
4. The write is **committed** when a **quorum** holds it. For R=3 a quorum is two of three, and the leader is one of them, so "the instant the first follower acks, the entry is committed".
5. The leader returns the **`PubAck`** - "the leader returns it only after the write commits, so a `PubAck` means the order already survived the chance of a single-node failure before you heard back".
6. Followers **apply** committed entries to their stream store, in order. "A follower can lag the leader by a few entries, but it never reorders them and never skips one."
7. The third peer is off the critical path: "may ack a moment later, or be briefly behind; the write committed without waiting for it". That is the point of a quorum - progress while a majority is reachable.

Reads behave differently. The leader is read-after-write; "Reads from a follower can lag... a direct read from `n2-east` or `n3-east` might not yet show the most recent order, even though that order is already committed and safe... For read-after-write, read from the leader." A Direct Get can be answered by any replica, leader or not, which spreads load and weakens recency.

### Node death mid-write: the case the documentation admits

Two failure cases, stated at source, and they are the honest RPO answer:

- **The leader dies with a write in flight.** "A publish that was still on its way when the old leader crashed... had been sent, but it hadn't reached a majority of replicas yet, so it was never acked. That write is lost, and the client never gets a `PubAck` for it. The fix is the client's job: when a `PubAck` doesn't come back, treat the publish as failed and send it again. The durability promise covers acked messages, not ones that were still on their way when a server died."
- **Too many nodes die.** If no majority remains (two of three gone), "the group can't elect a leader. Writes are blocked until enough replicas come back. The stream would rather stop than accept writes it couldn't safely copy to a majority."

So **RPO, stated honestly**:

| Failure | Acked messages | In-flight messages |
|---|---|---|
| One server lost (R=3, file) | Survive; no manual recovery | The unacked one may be lost; retry is the client's duty |
| Two servers lost (R=3) | No new writes; reads of committed data depend on the surviving replica | Everything in flight is lost until quorum returns |
| Whole group restarted, memory storage | Everything lost | Everything lost |
| R=1 stream, server lost | Everything lost, including consumer positions | Everything lost |

### The disk-sync gap: the part most summaries leave out

Quorum commit protects against losing a *server*, not against losing a *disk*. The documentation says so, and gives the numbers: for file storage, "JetStream doesn't `fsync` every write immediately. It batches disk syncs on a timer, `sync_interval`, which defaults to **2 minutes**. Until the next sync, an applied write can sit in the OS's write cache without reaching physical disk." Two peers can hold a write in memory and both lose it if their hardware fails before either syncs; the five-step scenario the page then walks through ends with two peers forming a new quorum that never saw the write, "silently dropping some of what the old leader had acked".

The remedy is documented, with its cost: "A shorter `sync_interval` narrows this window, at the cost of write throughput. Setting it to `always` closes the window entirely: every write syncs to disk before the leader returns its `PubAck`. Combined with peers spread across availability zones, `always` gives you the strongest durability guarantee available, at the cost of the slowest writes." The 2.15 release notes claim improved performance when using `sync: always` for replicated streams - a vendor claim ⚠, not a benchmark.

**This is the single most important sentence in the guide for a bank:** an R=3 file stream with default settings has a **2-minute fsync window**, and the durability claim written on the tin ("survives the loss of any single server") is a claim about servers, not about storage. A payment ledger that needs its acked writes on physical media should set `sync: always` (or a much shorter interval) and price the throughput.

### Leader election: a documented pause, an undocumented duration

The documentation states the behaviour and not the number: "If the leader's server dies, the remaining replicas elect a new leader from among themselves, automatically. Writes pause for the short window of that election, then resume. No acked message is lost." The clustering chapter teaches Raft groups, the meta leader, stream leaders and consumer leaders, and the 2.15 "desired state metalayer" rework makes peer addition and removal safer - but **no election time in milliseconds is published** in the pages read this pass. That is a documented gap, not an oversight of the reader: it belongs in §16 and it belongs in an availability budget as "measure it on your own hardware", because RTO for a stream is election time plus client reconnect plus whatever the consumer does with redelivery.

Two related facts that shape RTO:

- **Consumers have leaders too.** "Each consumer has a leader of its own that can sit on any of the stream's replicas, so delivery spreads across those replica servers instead of piling on one", and consumers replicate their own state.
- **Clients reconnect on their own.** The reconnect configuration is client-side; the server closes slow or stale connections (ping interval 2m, ping max 2, write deadline 10s from §4/§5), so a stale connection is discovered in tens of seconds, not instantly.

### The three-layer mental model, because it explains the failure modes

The 2.15 announcement is the clearest statement of how the system is put together, and it matters for maintenance windows: "A NATS system consists of three 'layers': the meta layer, streams and consumers. Each layer functions independently under their own peer sets, which allows streams and consumers to continue to function even if there is no quorum on the meta layer (i.e. when no stream or consumer creates, updates or deletes can be performed)." The same post names the bug class the 2.15 rework fixed: "previously, the responsibilities of managing the stream and consumer peers... were shared between the meta layer and the stream/consumer layer. When scaling up, scaling down or moving an asset, the interaction between these layers could result in temporary disagreements about the peer set in the best case, and potentially lost data in the worst case, typically when the system is already running in a degraded state." If you are running 2.14 or earlier and you scale or move streams, that paragraph is your upgrade justification ([nats.io, 17 September 2026](https://nats.io/blog/nats-server-2.15-release/), read 2026-12-26).

---

## 8. Security and Multi-tenancy: Accounts, NKeys and the Operator Model

NATS security answers three questions per connection - who are you, what may you do, is the wire safe - and scopes all three with an **account** ([docs.nats.io security](https://docs.nats.io/learn/security), read 2026-12-26).

### The model

| Layer | Mechanism | Verified detail |
|---|---|---|
| **Authentication** | Password, token, bearer JWT, mTLS, or NKeys (a signature-based identity derived from an ed25519 key pair) | "A connecting application presents proof of identity... and the server decides whether to admit it" |
| **Authorization** | Per-user publish and subscribe permissions on subject patterns | "Once admitted, a user can publish and subscribe only to the subjects you grant it; the server denies everything else" |
| **Encryption** | TLS per connection; a client certificate can be the identity | "TLS protects each connection from eavesdropping and tampering" |
| **Tenancy** | **Accounts**: "An account is an isolated tenant. Each account has its own users and its own subject space. Two accounts never see each other's messages unless you deliberately connect them" | A user authenticates into an account, where permissions decide what it may do |
| **Operator model** | The server trusts an **operator**'s public key instead of a config user list; operator, account and user JWTs are signed by the operator and account keys | The security chapter rebuilds the same system "under an operator named `ACME`, where the server trusts the operator's public key instead of a config user list" |
| **Delegated auth** | `auth callout`: an external service authenticates clients on the server's behalf | "an external `auth-svc` that authenticates clients on the server's behalf through an auth callout" |
| **Cross-account sharing** | Explicit **exports** and **imports** of subjects | "`ORDERS` exports the subject `orders.shipped` and `ANALYTICS` imports it, so analytics sees shipped orders and no other order events" |

Two default-account facts that catch people in audits. First, **there is always an account**: "Every connection on a server with no `accounts` block lands in `$G`" - the flat subject space is not the absence of accounts, it is one account called `$G`. Second, **`$SYS` is the system account**: the server publishes its own monitoring and management events there, and while those subjects "aren't blocked for other accounts", a subscription to them from an ordinary account "is accepted and never receives anything... The responders exist only inside the system account." The system account can be renamed with the `system_account` directive; declaring your own account called `$G` is a config error ([accounts and multitenancy](https://docs.nats.io/learn/security/accounts-and-multitenancy), read 2026-12-26).

The permission model is the same one that appears in the worked examples: a service may "publish `orders.>` and subscribe to `_INBOX.>`, and nothing else". That second half is a design requirement, not a nicety: **a service that is allowed to publish but not to subscribe to `_INBOX.>` cannot answer a request**, and a client that cannot subscribe to `_INBOX.>` cannot receive one. The inbox pattern of §3 is a subject like any other as far as the authorisation model is concerned.

### What an account boundary does not isolate

The documentation calls the account boundary "absolute" - and it is, in the plane it operates in: "Permissions narrow what one user may do inside its account. An account boundary is absolute: the message doesn't cross it." The qualification in this guide is about the *other* planes, and it is the distinction the [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) builds its whole §4-§5 argument on (silo, pool and bridge isolation postures, and the noisy neighbour): read that guide for the general theory; what follows is the NATS-specific application, not a re-derivation.

| The account boundary isolates | It does not isolate |
|---|---|
| Subject namespace: the same subject string in two accounts is two different subjects | **The server.** All accounts connect to the same client port on the same processes; there is no per-account listener (the client port is one `listen`/`port` setting) |
| Users, credentials and permissions | **The disk and the CPU.** JetStream streams from every account are placed on the same pool of servers and share their disks; `store_dir` is a server-level directory |
| Which messages are visible to whom, except by explicit export/import | **Placement.** Stream placement is a per-stream directive against `server_tags` - "Placement directives to consider when placing replicas of this stream, random placement when unset" - and nothing in the reference ties placement to the account. Two tenants' streams can land on the same host |
| JetStream quotas per account (reserved memory, reserved storage, stream and consumer counts) | **I/O fairness.** A reservation is an accounting boundary: `$JS.API.INFO` reports `reserved_memory` and `reserved_storage` per account alongside `streams` and `consumers`. Nothing in that response promises a share of IOPS |
| The Raft stream/consumer peer sets (per stream, per consumer) | **The meta layer**, which is cluster-wide: "the meta layer is the place where decisions are made about on which servers any given stream and consumer can be hosted" and its peer set is not per account |
| Damage from another tenant's *topics* | Damage from another tenant's *throughput*: a tenant that fills the disk affects every account on that server, and the documentation's own warning about unbounded streams ("a full disk takes the server down with it") is a statement about the host, not the tenant |

In HA-guide vocabulary: **a NATS account is a pool-posture boundary in the data and auth plane, and not in the failure plane.** Two consequences for a bank:

1. **A hard regulatory separation between two tenants is a cluster separation, not an account.** If the requirement is "these two workloads must not share a physical host, a disk, or a Raft quorum", the account is not the control that satisfies it - separate clusters, or placement directives with dedicated `server_tags` and enough tagged servers that the placement is a guarantee rather than a preference, are.
2. **The account is the right control for the everyday case** - a team, a department, a business unit, an internal SaaS product - and it is very cheap: one JWT, one config block, an export and an import. That cheapness is a genuine advantage over a queue-manager-and-channel tenancy model, and it is the reason NATS accounts show up as a strength in [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) §7.

**Operator mode is where to draw the line between configuration and identity.** The security chapter's own progression is instructive: it secures the same workload twice, once with config-file users and once "under an operator named `ACME`, where the server trusts the operator's public key instead of a config user list". The operator/account/user JWT model is what makes accounts operationally usable in an estate where servers are disposable - you mint identities offline (NKeys, `nsc` or `nats auth`), the server holds only the operator public key, and a user's credentials do not have to be a config file change on a running cluster. Two dated facts about it: the 2.15 line lets operator, account and user JWTs be signed with **ML-DSA** (post-quantum) and lets clients and leaf nodes authenticate with ML-DSA NKeys, with `allowed_algorithms` controlling what the server accepts and an `idz` monitoring endpoint reporting alternative identities ([v2.15.4 changelog](https://github.com/nats-io/nats-server/releases/tag/v2.15.4), read 2026-12-26); and leaf node isolation using `request_isolation` or hub-enforced `isolate` "now works correctly across cluster nodes" in 2.15.0 - i.e. it was broken before ([v2.15.0 changelog](https://github.com/nats-io/nats-server/releases/tag/v2.15.0), read 2026-12-26). Both are worth a line in a security change record: one is a capability, the other is a fix for a boundary that did not hold.

---

## 9. Operations: One Binary, One Monitoring Port, One On-Call Surface

The operational case for NATS is real and it is the thesis in its most defensible form: the whole thing is a single binary with a single configuration file, and the list of things to monitor is short.

### What you actually run

| Thing | Value | Source (read 2026-12-26) |
|---|---|---|
| Binary | `nats-server`, one binary; clustering, JetStream, leaf nodes, MQTT and WebSocket are "all configuration on the same process" | [docs.nats.io what-is-nats](https://docs.nats.io/nats-concepts/what-is-nats) |
| External dependencies | None stated; "a single binary with no external dependencies" | [nats.io/about](https://nats.io/about/) |
| Configuration format | One config file: `#` and `//` comments, `=`, `:` or whitespace assignment, JSON-ish maps and arrays, units like `1K`/`1KB`, `$VAR` substitution, `include` of relative-path files | [configuration reference](https://docs.nats.io/running-a-nats-service/configuration) |
| JetStream | **Off by default** (`jetstream` default `false`); turn it on with `-js` or a `jetstream {}` block; `store_dir` sets the file-storage directory | configuration reference, JetStream section; stream chapter |
| Monitoring port | Off until you set `http_port` (conventionally **8222**) or `-m 8222`; plain HTTP, on-demand JSON, nothing pushed | [monitoring chapter](https://docs.nats.io/running-a-nats-service/nats_admin/monitoring) |
| Hot reload | Most settings are marked reloadable in the reference tables; a documented subset requires a restart, and each table's "Reloadable" column flags it (the mechanism is a server signal/reload path; the command form was not exercised in this pass) | configuration reference "Reloadable" column |
| Graceful shutdown | Lame duck mode: `lame_duck_duration` default **2m**, minimum 30s; `lame_duck_grace_period` default **10s** before connections start closing | configuration reference |

### The monitoring endpoints

"The four you'll use most are `/varz` (the server itself), `/connz` (its clients), `/routez` (its cluster routes) and `/jsz` (its JetStream)". Each is an HTTP path returning JSON; each accepts query parameters to filter, page and sort - `/connz?acc=ORDERS&subs=true&auth=true`, `/connz?sort=pending&limit=10`, `?limit`/`?offset` for paging, and `/healthz` for a health check (monitoring chapter, read 2026-12-26).

| Endpoint | Answers | Fields that earn their place at 03:00 |
|---|---|---|
| `/varz` | The process: version, uptime, memory, counters | `connections` vs `total_connections` ("the difference between those first two is easy to get wrong"), `in_msgs`, `out_msgs`, **`slow_consumers`** ("the number of clients the server has disconnected for not keeping up; on a healthy node it stays at `0`") |
| `/connz` | Clients, and each connection's subscriptions | `pending_bytes` per connection - "the clients most likely to fall behind"; `rtt`; `subscriptions_list` (this is where you see `_INBOX.>` and confirm a service is actually subscribed) |
| `/routez` | The cluster: one entry per route, `num_routes` | `rtt`, `pending_size` per route |
| `/jsz` | JetStream state: streams, consumers, storage, replication | Stream message counts, consumer pending/ack-pending, replica status |
| `/healthz` | Health check | Liveness for a load balancer or a Kubernetes probe |
| `/raftz`, `/leafz`, `/idz` | Raft groups, leaf nodes, alternative identities | `/raftz` is the reference page the replication chapter sends you to for "the full set of RAFT replication parameters"; `/leafz` appears in the 2.15.x release notes; `/idz` is named in the v2.15.4 changelog. The monitoring chapter itself walks only `/varz`, `/connz`, `/routez`, `/jsz` and `/healthz` - the full endpoint index is in the reference, which this pass did not enumerate |

### Prometheus, which is a separate binary

There is no `/metrics` endpoint in the monitoring chapter read this pass. Metrics are exported by the **`prometheus-nats-exporter`**, a separate Apache-2.0 repository with its own releases ([github.com/nats-io/prometheus-nats-exporter](https://github.com/nats-io/prometheus-nats-exporter), read 2026-12-26), which scrapes the monitoring endpoints above. The CNCF graduation announcement lists the same components: "a Prometheus exporter and NATS Surveyor for monitoring", plus Helm charts and the NACK operator for Kubernetes, and integration with Dapr ([cncf.io, 10 November 2026](https://www.cncf.io/announcements/2026/11/10/cncf-announces-nats-graduation-solidifying-a-production-ready-foundation-for-messaging-across-cloud-and-edge/)). The honest operational note: **an extra process per cluster is a small price, and it is still an extra process** - and the exporter reads the same JSON you can `curl`, so a Grafana panel and a `curl | jq` are never far apart.

### The CLI, and what to check at 03:00

Subcommands verified at source during this pass (docs and the [natscli repository](https://github.com/nats-io/natscli), read 2026-12-26): `nats context` (add/ls/select a server context), `nats pub`, `nats sub`, `nats request`, `nats reply`, `nats stream` (`add`, `info`, `edit`), `nats consumer` (`add`, `next`), `nats server` (`list`, `info`, `report` against a system account), `nats auth` (identity commands), `nats schema validate` (validate a JetStream API request against its schema - the README's own example shows a rejected `retention` value). The standalone identity tool is `nsc`. Two commands that do most of the work in an incident: `nats server report` (cluster-wide state) and `nats stream info <name>` - whose `Cluster Information` block reports the leader, each replica, whether it is `current`, and how far behind.

| At 03:00, in order | Where | What it tells you |
|---|---|---|
| 1. Is it up and is anything a slow consumer? | `/varz` `slow_consumers`, `connections` | A non-zero `slow_consumers` on a healthy production node is the first thing to look at; it means the server disconnected a client that could not keep up, and whatever that client was processing has a gap |
| 2. Is a JetStream stream leaderless or a replica behind? | `nats stream info`, `/jsz`, `/raftz` | A stream at R=3 with one replica `outdated` is one failure from quorum loss, and quorum loss blocks writes |
| 3. Is a consumer not acking? | `/jsz` consumer state: pending, ack-pending, redelivered | Redeliveries climbing against a flat ack rate mean a worker is dying mid-message (an `AckWait` of 30 s means a crashed worker holds its message for 30 s before anyone else sees it) |
| 4. Is the disk filling? | `/jsz` storage, `store_dir` on the host | The documentation is direct: a stream with `Maximum Bytes: unlimited` "keeps every order it ever stored until the disk fills up, and a full disk takes the server down with it" |
| 5. Are any streams at R=1? | `nats stream info`, or the stream's `Replicas` line | R=1 is the default, and R=1 has no fault tolerance. This is the most valuable single audit on a NATS estate |
| 6. Are requests failing fast or timing out? | Application logs for `no responders` vs client timeouts | Fast failure is a topology or subscription problem; timeouts are unknown outcome (§14) |
| 7. Are routes healthy? | `/routez` `rtt`, `pending_size` | A full mesh means every pair matters; a saturated route shows as pending bytes |

### Upgrades and version skew

What is documented, verified:

- **2.15 wants 2.14.7+ first.** The upgrade guide: "Due to the desired state changes in the metalayer, we highly recommend upgrading from at least v2.14.7 to v2.15.x for the smoothest upgrade experience."
- **Lame duck mode exists for rolling restarts**: a server enters lame duck, waits the grace period, closes connections progressively, and clients reconnect to peers; 2m total by default, minimum 30s, 10s before clients start closing. This is the supported way to take a node out of a full mesh.
- **Evacuate endpoints (2.15)**: "Stream and consumer assets can now be more easily migrated off a specific server in bulk, for example, before decommissioning a node" - three endpoints (all assets on a server, one stream with its consumers, one consumer), keeping the replica count and assigning new nodes automatically.
- **Patch policy, from 15 January 2027**: public patches only on the current minor line, with a 30-day N/N-1 transition after each release; N-1 and N-3 available commercially (§2).
- **Version skew between servers in one cluster**: no supported-skew statement was found in the docs read this pass (§16). What is documented is the *release* policy above and the metalayer dependency, which implies the skew window you actually get is bounded by your patch discipline rather than by a published promise. A bank should plan rolling upgrades within one minor version and test the 2.14→2.15 hop explicitly, because that is the walk the upgrade guide singles out.

### One binary, and the bill for "one"

The operations case is genuinely strong: one artifact to patch, one config format, one monitoring port, one CLI, no ZooKeeper or etcd to run beside it, no JVM tuning, and a memory footprint the documentation puts at "typically ~15MB" (⚠ vendor claim). The bill arrives in the same shape as any single binary that does many things: the binary now contains a consensus protocol, a disk-based log store, a key-value store and an object store, and 2.15's own release notes are a list of subtle correctness fixes inside that consensus layer - "temporary disagreements about the peer set... potentially lost data in the worst case". Simplicity of deployment is not the same as simplicity of behaviour, and §13 presses on exactly that distinction.

---

## 10. Where It Is Actually Used, and Eight Grep False Positives

Adoption evidence is the easiest place in a guide to invent a customer, so this section is deliberately narrow: it uses what the CNCF, the project and the vendor publish under their own names, marks vendor-published claims as such, and records what the repository itself can and cannot evidence.

### The verified record: three CNCF case studies

The CNCF publishes case studies for the projects it hosts, and its NATS filter returns exactly **three** (measured at [cncf.io/case-studies](https://www.cncf.io/case-studies/?_sft_lf-project=nats), read 2026-12-26). These are the strongest adoption evidence available without a vendor in the loop, because the end user is named and the claim has a date:

| Organisation | Domain | Date of study | The claim headline | Note |
|---|---|---|---|---|
| **Zerodha** | Retail stock investing, India | 22 May 2020 | "50% Reduction in compute costs" | "How cloud native is driving Zerodha, the world's largest retail stock investment platform" |
| **Finleap Connect** | Fintech / account aggregation (EU) | 7 June 2022 | "5 Months Implemented mTLS across all services in clusters for code to comply with European PSD2" | "Operating multiple high-density bare-metal clusters in a highly regulated industry" - the closest thing in the record to a bank-grade deployment: bare metal, mTLS everywhere, PSD2 as the driver |
| **DeFacto** | Fashion retail, Türkiye | 3 July 2023 | "27.5 Million Events published per 100 hours" | "How DeFacto migrated to an event-driven architecture" |

The pattern across the three is worth naming: one exchange-like retail platform, one regulated EU fintech, one retailer migrating to event-driven architecture. **None of the three is a large bank's core payment system**, and no case study in this set describes a ledger. That is not evidence that banks do not use NATS; it is evidence that the public record for NATS in banking is thinner than the record for Kafka, which matters in a regulated design review because the peer evidence you can cite is part of the argument.

### What the CNCF and the project claim at graduation

At graduation, the CNCF and the project made quantified claims under their own names ([cncf.io announcement, 10 November 2026](https://www.cncf.io/announcements/2026/11/10/cncf-announces-nats-graduation-solidifying-a-production-ready-foundation-for-messaging-across-cloud-and-edge/), read 2026-12-26):

| Claim | Figure | Status |
|---|---|---|
| Companies using NATS | "more than 2,000 companies" | ✅ as a statement by CNCF; ⚠ as a verifiable count (no methodology published) |
| Named users | **NVIDIA, Walmart, AT&T, Capital One, MasterCard, PayPal, HP Enterprise, Duke Energy, Palo Alto Networks** | ✅ as names CNCF publishes on 10 November 2026; ⚠ in the sense that these are the vendor's and foundation's own list, and no deployment detail, scale or architecture is given |
| Contributors / organisations | 6,377 contributors from 1,674 organisations | ✅ quoted from the announcement (LFX Insights); note the project page read the same day reports 5,875 contributors and 1,524 organisations in its own panel - the two CNCF surfaces disagree, so quote the announcement's figure with its date or not at all |
| Downloads | more than 400 million | ✅ as quoted; ⚠ no methodology |
| GitHub stars | approximately 20,900 on the nats-server repository | ✅ as quoted; the repository page itself read **21.4k** stars on 2026-12-26 |
| Third-party security audit | Completed as a graduation requirement | ✅ referenced; the audit is at [ostif.org/nats-audit-complete](https://ostif.org/nats-audit-complete/) - not read in this pass (§16) |

The named-user list is the most useful line in this section for a bank, and it cuts both ways: **MasterCard and Capital One appearing on the record means the question "does a regulated financial institution run this?" has been answered publicly**, and the absence of any architectural detail means the question "does a regulated financial institution run its ledger on this?" has not.

### Vendor-published customer stories

Synadia publishes customer stories and guest posts under its own brand; these are vendor claims with a date and a name, and are cited as such ([synadia.com/blog](https://synadia.com/blog), read 2026-12-26):

- **Lovable** - "How Lovable Moved Its Frontend off Firestore and Built Lovable Realtime on NATS", guest post, 10 November 2026.
- **21Factory** - "21Factory on NATS and Synadia Cloud", 15 September 2026.
- **Cordum** - an agent-job routing post published on the project's blog, 26 October 2026, describing NATS as the messaging layer between an API gateway, a scheduler and workers, with policy checks kept out of the bus.
- **Sophotech** - the migration from RabbitMQ reported in the graduation announcement: ~50-service Kubernetes cluster, p99 latency about 150 ms → about 40 ms, operations time from several hours a week to under one, burst queuing delays from minutes to seconds. ⚠ Single-migrator numbers, no method attached.

### The domains the record supports

Reading the dates and the claims together, the pattern the evidence supports is: **retail and exchange-like platforms, regulated fintech, industrial/edge telemetry, and - from 2026 - AI agent infrastructure.** The last one is where the vendor is now investing its narrative: Synadia announced an "Agent Fabric" preview on 13 November 2026 and the CNCF graduation release is framed around agents needing "a reliable way to find each other" ([synadia.com/blog](https://synadia.com/blog); [cncf.io, 10 November 2026](https://www.cncf.io/announcements/2026/11/10/cncf-announces-nats-graduation-solidifying-a-production-ready-foundation-for-messaging-across-cloud-and-edge/)). That is a marketing direction, not an adoption finding, and it is recorded here as such.

### The repository's own NATS mentions are false positives, and here they are

This guide's repository already contained two files whose text matches a search for NATS, and **neither refers to the message bus**. This is recorded explicitly because a reader grepping the repository would otherwise find them and conclude the opposite. The measurement (run 2026-12-26):

```
grep -rl NATS --include=*.md .            -> 10 files
grep -rl JetStream --include=*.md .        ->  5 files
grep -ic nats technology/air_traffic_management_guide.md  -> 8
grep -ic nats banking/fix_protocol_guide.md               -> 1
grep -o  'ECN/ATS' banking/fix_protocol_guide.md | wc -l  -> 5
```

**`technology/air_traffic_management_guide.md` - eight hits, all a different NATS.** Every one of them is either **NATS, the UK air navigation service provider** (National Air Traffic Services, the ANSP that operates London Area Control, the Scottish ACC and major airports; the guide's funding-section example alongside Nav Canada; the vendor table row alongside ENAIRE and LATAM; the remote-tower and space-based ADS-B sections) or the **North Atlantic Track System**, which the guide itself expands at one point as "North Atlantic Track System (NATS)" - the organised oceanic track structure rather than the North Atlantic Organised Track System of the FAA's usage. In an air-traffic guide, "NATS" is an institution and a set of tracks. It is never the message bus.

**`banking/fix_protocol_guide.md` - one hit, and it is not a word.** There are **zero** case-sensitive `NATS` occurrences in that file. The single case-insensitive hit is its table of contents, line 59, on the anchor `#73-matching-engines-ecnats-and-execution-venues`, which the Markdown slugifier produced from the heading "7.3 Matching Engines, ECN/ATS and Execution Venues". The body contains "ECN/ATS" five times (electronic communication network / alternative trading system), and a slug that removes the slash produces the substring `ecnats`. A search for "NATS" in a FIX guide finds an anchor about trading venues.

**The consequence for this guide's evidence base: the repository's prior NATS mentions are worth nothing as adoption evidence, and the eight-plus-one false positives are why.** The adoption record in this section rests entirely on the CNCF case studies, the CNCF graduation release and Synadia's own publications, each dated, none of them invented.

The remaining files that mention NATS or JetStream - the Kafka alternatives guide, the Solace alternatives guide, the message-queue data-loss guide, `banking/kafka_guide.md` and the RAG data-streaming guide - mention the bus in comparison contexts, which is where a lightweight subject-addressed broker belongs. That is the same set of files §1 declared as the boundary.

---

## 11. Comparison on the Axes That Matter

The comparison that [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §3.5 already makes is nine rows long and it is correct: philosophy, weight, latency, guarantees, model, streaming, processing ecosystem, use cases. This section does not repeat it. It adds the rows that a bank's design review asks about once the first nine are settled - dedupe mechanics, the partition model, the RPC pattern, the fsync window, ops count, per-key ordering - and it cites the sibling tables for the comparisons it is extending.

**Sourcing rule for this table.** The NATS column is verified in this pass (§15 lists the URLs). The Kafka, RabbitMQ and Solace columns are recorded from the sibling guides named in the table header and were **not** re-verified at those products' own documentation during this pass; treat them as the repository's existing position, dated in those files, not as new claims made here.

| Axis | **NATS** (verified, read 2026-12-26) | **Kafka** - per [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §3.5 and [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §9 | **RabbitMQ** - per [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) §7 | **Solace** - per [solace_platform_guide.md](solace_platform_guide.md) §11 |
|---|---|---|---|---|
| **Unit of work** | A **subject**; a queue group; a stream bound to subject patterns | Topic/partition; the log is the point | Exchange + queue; routing keys | Topic (hierarchical, `/`), or queue |
| **Partitioning** | **None.** One subject belongs to exactly one stream; you partition by creating streams on different subject subtrees | Partition by key, N per topic, rebalanced by the group protocol | Queues are the unit; sharding by queue | Queue or subscription; no key partitioning |
| **Ordering** | Per stream, in capture order (sequence numbers). No per-key ordering documented | Per partition, by offset | Per queue, FIFO with consumers | Per destination, with order modes |
| **Fan-out** | Every subscriber to the subject (or one per queue group) | Every consumer group, offsets independent | Every bound queue | Every subscriber on the destination |
| **RPC / request-reply** | **First class**: `_INBOX` reply subject, implemented as a second publish; "no responders" is an immediate error (§3, §4) | Not a primitive; request-reply is a pattern built with `reply-to` headers and a reply topic | `reply-to` and RPC on AMQP is a broker feature | Request-reply is a broker feature |
| **Delivery guarantee** | Core at-most-once; **JetStream at-least-once** with redelivery after `AckWait` (30 s default) | At-least-once default; exactly-once with transactions | At-least-once with acks | Guaranteed messaging per destination |
| **Dedupe mechanism** | `Nats-Msg-Id` header within a **per-stream duplicate window, 2m0s default**; `duplicate: true` on the `PubAck`; outside the window a retry is stored again | Idempotent producer (PID + sequence numbers); consumer-side idempotency by key | Broker-level dedupe plugins; consumer-side idempotency | Broker-level, per destination |
| **Retention removed by** | **Three policies**: limits, interest (all consumers acked), workqueue (first ack) - plus limits as a backstop in all three | Time/size/compaction, independent of consumption | Queue policy, TTL, DLQ | Queue/broker config, TTL, replay |
| **Replay** | From a consumer's `deliver` policy: all, latest, a sequence, or a time; bounded by what the stream still holds | From offset or timestamp, within retention | Limited; per queue | Replay from a replay log |
| **Durability mechanics** | Raft quorum commit; **R=1 default, R=3 floor, R=5 maximum**; file or memory per stream; **fsync batched on a 2-minute `sync_interval`** unless set to `always` | ISR replication with `acks=all`, `min.insync.replicas` | Mirrored queues / quorum queues | Redundancy + replication |
| **Products to operate** | **One binary**, one config, one monitoring port (+ a separate Prometheus exporter), no external coordinator | Brokers + controller quorum; consumers, Connect, Schema Registry, tooling in most estates | Broker + management tiers (Erlang; quorum queues; streams in 3.9+) | Broker + (historically) appliance, plus connectors |
| **Tenancy** | **Accounts**: isolated subject space + users, cross-account by explicit export/import; no per-account listener or placement | Topics + ACLs + quotas; tenancy is a convention | vhosts | Message VPNs |
| **Protocol reach** | Own text protocol; MQTT and WebSocket on the same process; no JMS/AMQP translation hub | Own protocol; bridge via connectors | AMQP 0-9-1, 1.0, MQTT, STOMP | Many protocols, its own hub format |
| **Latency evidence** | Vendor: "sub-millisecond", "millions of messages per second" - no test conditions on the pages read ⚠; the one measured figure in the record is a migrator's 150 ms → 40 ms p99 (10 Nov 2026) | Tens of ms p99 per §3.5 | Not a design centre | Vendor: ~20 µs Direct / ~75 µs Guaranteed at 140K msg/s (§11 of the Solace guide; vendor figures) |

### Reading the table as three questions

**Question 1: was the message meant to be stored?** That is the row called "Unit of work" and the row called "Retention removed by". A NATS workqueue stream is not a Kafka topic with a different name; it deletes on first ack. A Kafka topic is not a NATS stream; it is a log that will hand the same record to every group that asks. **If the answer is "these messages are a record", the NATS answer is JetStream with limits retention and a sized `MaxAge`, and the honest comparison is Kafka's retention economics and ecosystem against JetStream's single-binary operations.** If the answer is "these messages are a means of getting one service to talk to another", NATS needs no stream at all, and Kafka would need a topic, a consumer group, and a team's worth of partition planning to do what a subject and a queue group do with no configuration.

**Question 2: who is the queue?** RabbitMQ's queue and NATS' queue group look similar and are not. A RabbitMQ queue is a broker resource with depth, TTL, a dead-letter exchange and consumer acks; a NATS queue group is a subscription attribute with random selection, no ack and no depth. The NATS thing that behaves like an AMQP queue is a **JetStream workqueue stream plus a shared pull consumer**, and it is worth saying that out loud in a mapping exercise, because "we moved from queues to queue groups" silently deletes the delivery guarantee.

**Question 3: what does the ops count look like?** This is where the lightweight argument earns its keep, and it is not a matter of taste: one binary, one config format, one monitoring port and no external coordination service is a genuinely smaller surface than a JVM broker fleet plus a controller quorum plus an ecosystem, and a smaller surface is a real operational saving. The counter is in §13: the smaller surface still contains a consensus implementation, and 2.15's changelog is a list of correctness fixes inside it.

**On latency specifically, this guide asserts no number of its own.** The vendor claim is "sub-millisecond latency" and "millions of messages per second" ([docs.nats.io what-is-nats](https://docs.nats.io/nats-concepts/what-is-nats)), published without test conditions on the page; the repository's Kafka guide makes a matching qualitative claim ("sub-ms to low-ms for small messages"). A bank that needs the number should measure it on its own hardware with its own payload shapes, and record what the network did, because the difference between two brokers at this scale is usually smaller than the difference between two kernel settings or two availability-zone placements.

---

## 12. Limits and Sharp Edges

Every number in this section is from the sources named in §15, read 2026-12-26, and the default is what you get if you do not set the field.

### The dedupe window, and what happens past it

| Fact | Value | Source |
|---|---|---|
| Default duplicate window | **2 minutes** (`Duplicate Window: 2m0s`) | stream defaults, your-first-stream page |
| Scope | **Per stream**, set on the stream, not on the server and not on the message | "The tracking window is a stream setting, not a header" |
| Which duplicate it catches | A second message with the same `Nats-Msg-Id` header value, within the window, measured from when the message was stored | publishing page |
| What it returns | The `PubAck` reports the original sequence and `duplicate: true`; nothing new is stored | publishing page |
| What happens **after** the window | **The duplicate is stored.** The window is 120 seconds long, so a retry that arrives 3 minutes later is 60 seconds past the window and is stored as a new message with a new sequence number (arithmetic: 180 s − 120 s = 60 s) | derived from the documented 2m0s default |

Three sharp edges follow directly:

1. **The window is shorter than most incident timelines.** A queue outage, a batch retry job, an operator replay at 03:00, or a consumer that resumes after a 10-minute restart all publish outside a 2-minute window. Anyone who designs "the dedupe window will protect us" is designing a 120-second fence around a 15-minute failure.
2. **It is publish-side only.** JetStream dedupe catches a *producer* publishing the same `Nats-Msg-Id` twice. It does not stop a consumer from processing the same stored message twice - that is what happens legitimately when an ack is missed and the message is redelivered after `AckWait`. Consumer-side idempotency (a table keyed by the business key, written in the same transaction as the effect) is still the only thing that prevents a double debit; [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §6 is the mechanism, and §14 here shows why NATS makes it *more* necessary, not less.
3. **A larger window costs.** The window is state the server must retain per stream. The field exists, the default is 2m0s, and the documentation does not publish a cost model for raising it (§16) - which means raising it to a day is a load test, not a config edit.

### Ordering: what you can and cannot rely on

| Claim | Status |
|---|---|
| A stream's messages are ordered by sequence number, and every replica applies the same entries in the same sequence | ✅ documented (replication and R=3) |
| Ordering across two streams | **None.** Nothing relates them |
| Ordering across two subjects inside one stream | **By arrival at the stream**, which is capture order; there is no per-subject or per-key ordering guarantee |
| Per-key ordering (Kafka-style "same key → same partition") | **Not a documented feature.** If you need it, put keys under a subject subtree that one stream captures, or accept no guarantee |
| Ordering across a super-cluster or a leaf node | Not documented as a guarantee; the topology forwards on interest and the stream captures what arrives |

### The core defaults that surprise people

| Default | Value | The sharp edge |
|---|---|---|
| `max_payload` | **1 MB** | Messages above 1 MB are rejected unless the server is reconfigured; the reference says values over 8 MB are "not recommended" and 64 MB is the ceiling. Objects larger than a message belong in the object store (`$O`), not in a payload |
| `max_pending` | **64 MB** per connection | A subscription that lags more than 64 MB of buffered data is a slow consumer; the bound is per connection and per subscription (`PendingLimits`) |
| `write_deadline` | **10 s** | A connection that blocks the server's write for 10 s is closed. Core NATS' answer to a stuck consumer is eventually "you are gone" |
| `no_fast_producer_stall` | **false** | Default: **the producer stalls**. Set it to have the server drop for the slow consumer instead. Either way, the message can be lost and nothing redelivers it |
| `max_connections` | **64 K** | A ceiling on client connections per server |
| `max_control_line` | **4 KB** | Protocol line length, including subject and queue group |
| `jetstream` | **false** | JetStream is off until you turn it on; a server started without it answers "no responders" to JetStream API requests |
| Stream `Maximum Messages` / `Bytes` / `Age` | **unlimited** | "a full disk takes the server down with it" |
| Stream `Replicas` | **1** | No fault tolerance until you set 3 |
| Stream `Maximum Consumers` | **1000** | New default in 2.15; pre-2.15 behaviour was unlimited, and `-1`/`default_max_consumers` restores it |
| `sync_interval` | **2 minutes** | The fsync window from §7: quorum durability on the wire, batched durability on disk |
| `AckWait` | **30 s** | A crashed worker holds its message for 30 s before redelivery; a slow worker that takes longer than 30 s is redelivered while it is still working |
| `lame_duck_duration` | **2 m** (min 30 s), grace **10 s** | Rolling restarts have a floor: you cannot drain faster than the grace period, and a client that does not reconnect in time loses its buffered messages |

### Cluster-size guidance, restated as an edge

There is no published maximum cluster size (that is §16's first entry), and the mechanics that would constrain one are the full mesh (§5: n(n−1)/2 routes) and the meta layer's quorum (§7). What the numbers do say: **three servers is the documented minimum for consensus, three replicas is the documented production floor for a stream, and five is the documented maximum replication factor.** A design that needs six replicas cannot have them, and a design that wants three replicas needs at least three servers that will actually disagree in the right way during an election - three servers in three availability zones, not three processes on one host.

### The edges that are not numbers

- **Core at-most-once in an age of exactly-once expectations.** The bus's default is the weakest guarantee in the catalogue. Anyone who arrives from Kafka with `enable.idempotence=true` habits and publishes to a subject with no stream has silently chosen at-most-once. The documentation says this plainly; the failure mode is that nothing errors, so the choice is invisible until an incident review.
- **No built-in stream processing, connectors or schema registry.** [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §3.5 already records this; the sharp edge in 2026 is the AI direction: the docs' ecosystem list includes bridges to Kafka, JMS, Spark and Flink, which is an admission that the estate around NATS is where processing happens.
- **Subject naming is unmanaged.** §3 and §13. A subject is a naming convention with a wildcard grammar; the reserved prefixes (`$SYS`, `$JS`, `$KV`, `$O`, `$SRV`, `_INBOX`) are enforced, everything else is a convention.
- **The account boundary is logical, not physical** (§8): no per-account listener, no per-account placement, no IOPS reservation.
- **The patch policy changes on 15 January 2027** (§2): an annual upgrade cadence stops receiving public security patches for the line you are on.
- **Stream names are permanent** and streams cannot be renamed without a delete (§6): a naming mistake is an outage if you fix it the obvious way.
- **Interest retention drops immediately** for subjects nobody is interested in (§6); **workqueue retention refuses overlapping consumer filters** (§6).

---

## 13. The Case Against the Thesis

The thesis of this guide is that NATS is an address space with a bus underneath, and that this explains both its strengths and its thinness. A thesis that cannot be attacked is not worth stating, so here is the attack, printed as strongly as the evidence allows, followed by the counter-claim that the attack does not defeat.

### Objection 1: "Simplicity is a claim about today, not about year three"

The simplicity argument is made about the deployment artifact: one binary, one config, no ZooKeeper. It is true today and it is verified today. The objection is that the complexity was not deleted; it was **absorbed**. The binary now contains a consensus protocol, a disk-based log store with batching, a key-value store, an object store, and a replication layer with a meta layer above it. The evidence is in the release notes rather than in an opinion:

- The 2.15 release is, in the maintainers' own words, a release that "largely forgoes new features and instead focuses entirely on reliability and improving operations, including fully reworking how scales, moves, and peer-removes work" ([nats.io, 17 September 2026](https://nats.io/blog/nats-server-2.15-release/), read 2026-12-26).
- The same post describes the pre-2.15 state of the metalayer as an interaction that "could result in temporary disagreements about the peer set in the best case, and potentially lost data in the worst case, typically when the system is already running in a degraded state". Lost data, in the consensus layer, in a degraded state, is not a beginner's problem.
- 2.15 introduced a **default ceiling of 1000 consumers per stream** "to prevent unbounded consumer creation", justified by "real-world experience" - a default imposed because production users were creating unbounded consumers.
- 2.15.4 added post-quantum signatures across operator, account and user JWTs and NKeys. That is a security programme, not a config file.

So the honest form of the simplicity claim is narrower than the marketing form: **the deployment is simple, the behaviour is not.** A single-binary product that has to fix "potentially lost data" in its metalayer is running the same class of correctness work as the products it claims to be simpler than - it is just doing it in one repository. The counter to the counter is that a single repository doing that work is exactly the argument: one team can fix a metalayer; three vendors' integration can only be patched at the seams. That is a real advantage, but it is an advantage about *who* holds the complexity, not about how much of it there is.

### Objection 2: "JetStream was an admission that the bus was not enough"

The documentation concedes it in its own framing: JetStream "adds a persistence layer **on top**" of core NATS; it "extends that decoupling to time". Every word of the JetStream vocabulary is borrowed from the log world and none of it grew out of NATS' own primitives: *stream*, *consumer*, *sequence*, *retention policy*, *duplicate window*, *ack*. There is no NATS-native phrase for "the position a reader has reached", because before 2021 there was no reader - only subscribers. The tell is in §6's own finding: **one subject binds to exactly one stream**, and the documentation has to explain that this is why overlapping subjects are rejected. That is a constraint of a system that grew storage later; a system designed around storage from the start would have designed the partitioning up front.

The strongest version of the objection: for the first eleven years of its life, NATS was the right product for messages that need not be stored, and when users needed storage the project had to build a second product inside the same binary. If a bus needs a store bolted on to be taken seriously for regulated workloads, then "the bus" was never the whole requirement, and the ordering in this guide's thesis is not just descriptive - it is a criticism of the bus.

The counter-claim is that bolting it on *correctly* is harder than starting there, and that the result is better than two products because the store and the bus share one interest graph, one subject space, one credential model and one connection. Nobody has to bridge a NATS subject to a NATS stream; the stream is bound to the subject patterns. That is a genuine design win, and it is what makes the workqueue stream of §6 feel native even though its guarantees were imported.

### Objection 3: "You will end up running Kafka as well"

The pattern the repository already records is the both-and: [kafka_alternatives_guide.md](kafka_alternatives_guide.md) §3.5 concludes that NATS is "not a Kafka competitor for log-centric data platforms" and §14's selection framework recommends the both-and pattern explicitly - Kafka for the event log, NATS or MQTT at the edge, bridged centrally. The project's own ecosystem list names "bridges to Kafka / JMS / Spark / Flink" ([docs.nats.io what-is-nats](https://docs.nats.io/nats-concepts/what-is-nats), read 2026-12-26). A product that ships a bridge to the log is a product whose users have a log.

If that is true, the bank that adopts NATS for the mesh has not reduced the number of products; it has **increased** it to two, with a bridge in the middle - and the bridge is now the thing nobody owns at 03:00. The counter is that the choice is asymmetric in the opposite direction too: a Kafka estate that adopts NATS at the edge has the same bridge, and the CNCF graduation release's whole argument is that a single system should cover messaging, streaming and state so that "teams can build distributed systems on one messaging and streaming layer instead of stitching together separate infrastructure for every interaction pattern" - the vendor's claim, and an unfalsifiable one until your specific estate is measured. The honest resolution is that both statements are true at different scales: below a certain volume and retention need, JetStream is enough and the estate is one product; above it, the Kafka you were always going to run stays, and NATS becomes the front door. **Which of those you are is an empirical question about bytes and days of retention, not a philosophical one.**

### Objection 4: "Subject naming is an unmanaged governance problem"

This objection is the sharpest, because it is not about performance or guarantees - it is about the fact that nothing in NATS has an opinion about who owns `payments.>`.

- **There is no owner primitive.** A subject exists because someone published to it. There is no registry, no schema, no contract, no deprecation mechanism, no "this subject is retired" state.
- **The naming guidance is advice.** "Limit to ~16 tokens and under 256 characters total", "establish naming conventions early and stick to them" - that is a style guide, not an enforcement.
- **Permissions are lists, not a registry.** Per-user publish/subscribe allow and deny lists in an account can approximate ownership, but they are maintained per user, per account, by hand or by an identity pipeline, and they do not answer "who publishes this" - only "who may".
- **Wildcards make it worse, not better.** Every request-reply client subscribes to `_INBOX.>` (the monitoring chapter's own `/connz` example shows it); that is a wildcard subscription held by every client in the account. It is correct and it is safe, but it is also a reminder that wildcard subscriptions are ordinary and invisible.
- **Server-side subject mapping exists and is a mitigation, not a registry.** The configuration reference documents `mappings` - server-side subject transformation - which can rewrite subjects centrally (a way to move a namespace without touching clients). It is a server config file, which means it has the governance properties of a config file: one owner, one change window, no discovery.
- **No schema registry** ([kafka_alternatives_guide.md](kafka_alternatives_guide.md) §11 records this as a migration cost for Kafka → NATS: "Schema Registry... RabbitMQ/NATS/Kinesis need a separate registry").

In a bank, this is a real cost line, and the honest statement is that the cost is the same class as Kafka's `topic.naming` governance - Kafka has no registry of who owns a topic either - but with one important difference in NATS' favour and one against: in favour, the account boundary and subject permissions do enforce a *hard* visibility limit, which a Kafka ACL also does; against, the wildcard grammar means a subject tree is a tree, and trees invite one team to publish under another team's branch, which no permission list will catch if the branch was allowed.

### The counter-claim: a single binary doing both is better than two products

Stated as strongly as it can be:

1. **One trust model.** Accounts, users, NKeys and the operator model cover the subject mesh and the stream in one place. Two products means two credential systems, two rotation calendars, two audit surfaces, and a bridge that must hold credentials for both.
2. **No impedance at the boundary.** A stream is bound to a subject pattern. There is no connector process between "the event" and "the record"; the same publication that a subscriber receives is the message the stream stores, with the same headers and the same subject.
3. **One upgrade calendar and one incident surface.** §9's ops table is short. A Kafka-plus-bus estate has two of everything in that table, plus the bridge.
4. **The complexity is concentrated where it can be fixed once.** The 2.15 metalayer rework fixed a class of bug for every user in one release. In an integration of two products, an equivalent fix is a conversation between two vendors.
5. **The record of adoption is one of growth, not of replacement.** The CNCF's 2,000-company claim and the graduation on 10 November 2026 are consistent with a product that gets adopted alongside existing infrastructure - which is exactly the both-and pattern, and which is also why the "you will run Kafka too" objection, while true, does not by itself tell you not to adopt the bus.

**Verdict of §13, as plainly as it can be put:** objections 1 and 4 survive contact with the evidence and belong in the design record as accepted costs. Objections 2 and 3 are true and overstated at once - the store was added later, and most large estates will still have a log; neither fact makes the address space a worse idea, both make the claim "one product replaces two" an empirical claim about your retention. The thesis stands, with its edge sharpened: **NATS is an address space with a bus underneath; JetStream is the store you may or may not have needed, and the price of both is that you own the namespace.**

---

## 14. The Cymbal Bank Worked Example: A Timeout Is Not a Non-Delivery

The scenario is chosen because it turns on a banking mechanic rather than on a broker feature: **a payment instruction that calls a fraud-check service over request-reply with a queue group, where the client times out but the service has already acted.** All timings and amounts below are illustrative parameters of this example, not product facts; the NATS mechanisms they exercise were verified in §3, §4 and §6.

### The estate and the flow

Cymbal Bank's instant payment service (`payments-api`) accepts a customer instruction and must obtain a fraud verdict before it posts the debit. The verdict comes from `fraud-gate`, a service that is not part of the payments team: it calls an external fraud bureau over a leased line, and the bureau answers in anywhere between 200 ms and 2 seconds on a bad day.

| Component | What it does | NATS shape |
|---|---|---|
| `payments-api` | Accepts the instruction, calls for a verdict, posts the debit to the core ledger | Request publisher; subscribes to `_INBOX.>` |
| `fraud-gate` (three replicas) | Calls the external bureau, answers with a verdict | Subscribes to `fraud.check` **with queue group `fraud-workers`** |
| Ledger | Holds the processing records and the posting | Outside NATS: the idempotency key's home |

The request is core NATS, not JetStream: `payments-api` publishes to `fraud.check` with its own inbox as the reply subject and waits **800 ms**. There is no stream on `fraud.check`. That is a deliberate design choice by the payments team - they wanted a verdict, not a record - and the choice is what makes the rest of this example possible.

### The timeline

| Time | What happens | Where the mechanism is verified |
|---|---|---|
| **t+0 ms** | `payments-api` publishes the request for instruction **`P-8841`, SGD 12,480.00**, reply subject `_INBOX.7f3k...`. The server delivers it to **one** member of `fraud-workers` - this time replica **B**. The other two replicas do not see it | Queue groups: "delivers each message to only one randomly chosen member" (§4) |
| **t+40 ms** | Replica B begins the bureau call. The bureau is slow; it will answer at t+1.9 s | - |
| **t+800 ms** | `payments-api`'s deadline expires. **No reply.** The request is not cancelled: the server does not know the client gave up, there is no queue to withdraw it from, and replica B is still waiting on the bureau | "A timeout is a client-side deadline expiring" (§4) |
| **t+800 ms** | `payments-api`'s error path - written, as these paths usually are, when core NATS was the store - treats "timeout" as "fraud check unavailable" and **re-submits** the instruction as request `P-8841` attempt 2, with the same 800 ms deadline. The retry mints a **new** reply inbox and a **new** request identifier `R-2` | - |
| **t+840 ms** | The retry goes to a **different** member of the queue group, replica **C** (selection is random per message, "does not account for how busy a member is" - replica B is busy). Replica C calls the bureau a second time | Queue-group selection, §4 |
| **t+1.9 s** | The bureau answers replica B: **clear**. Replica B publishes the verdict to `_INBOX.7f3k...` - the inbox of a client that has stopped listening. The message finds no interest and is **dropped**; the publisher cannot tell. Replica B has already acted: it recorded a fraud assessment and, in this bank's implementation, a bureau charge of the per-check fee | "A publish with no interest is a silent no-op"; replies are at-most-once (§4) |
| **t+1.9 s** | Replica C's bureau answer arrives **clear** as well. This one finds the second inbox live, so `payments-api` receives it and proceeds to post the debit | - |
| **t+2.0 s** | Result: **one payment instruction, two fraud checks, one customer, one debit.** If the retry had instead produced a *decline* after a *clear*, the customer's payment would have failed after the fraud service had already cleared it | - |

The mechanism in one picture - the bus never rejected anything, and that is the point:

```
payments-api          NATS (core)                     fraud-gate (queue: fraud-workers)
    |                     |                                    |
    |-- request P-8841 -->|                                    |
    |   reply _INBOX.7f3k |-- to one member (B) -------------->|  B: bureau call begins
    |                     |                                    |  (bureau will answer at t+1.9s)
    |   [t+800ms] timeout |                                    |
    |<-- nothing ---------|                                    |
    |-- retry attempt 2 ->|-- to another member (C) ----------->|  C: bureau call begins
    |   reply _INBOX.9ab2 |                                    |
    |                     |<-- B publishes CLEAR to _INBOX.7f3k-|  B acted at t+1.9s
    |                     |    (no interest: dropped)          |
    |<-- C publishes CLEAR to _INBOX.9ab2 --------------------|  C answers 200ms later
    |   debit posted      |                                    |
```

Four things are worth extracting, in order of importance to a bank:

1. **The timeout told the caller nothing about delivery.** The request was delivered, an external bureau was called, and money (the bureau fee) was spent. A timeout is an *unknown outcome*: the correct behaviour is to reconcile by business key, not to re-decide. §4's rule again: `no responders` means not delivered; a timeout means not known.
2. **The retry duplicated the request, and the bus allowed it.** Core NATS has no dedupe, no idempotency and no knowledge that this is a retry. A retry that mints a new identifier (`R-2`) is not even recognisable as the same request by any server-side mechanism.
3. **The reply was the part that failed, silently.** The verdict was produced and published; it was the requester's interest that had gone. Any design in which the answer to a critical question travels over an at-most-once path and the questioner has a deadline is a design in which answers are lost silently.
4. **The queue group did exactly what it promises and nothing more.** It delivered each request to exactly one member. It did not stop the retry from being delivered to a second member, because the retry was a *new message*. And note the mirror image, which this scenario narrowly avoided: had replica B crashed at t+100 ms, the request would have been lost completely - no redelivery, no error, no `no responders`, because interest existed when the publish happened.

### What actually prevents the double debit: the idempotency key, not the bus

The customer is charged once because the **ledger** is the arbiter, and it is the ledger that has the key. Cymbal Bank's payment service keeps a `payment_instruction_key` unique index on the instruction identifier from the payment rails (`P-8841`), and the posting transaction is:

```
BEGIN;
  INSERT INTO payment_instruction (instruction_key, ...) VALUES ('P-8841', ...)
      ON CONFLICT (instruction_key) DO NOTHING;      -- the idempotency gate
  -- only if that insert took effect:
  INSERT INTO ledger_posting (instruction_key, debit_account, amount, ccy) ...
COMMIT;
```

Consequences:

- The first debit attempt, from the successful (second) verdict, inserts `P-8841` and posts **SGD 12,480.00**.
- A third attempt - a duplicate verdict, a redelivery, a manual replay - fails the "took effect" test and returns the stored result to the caller. **The bus's delivery behaviour is decoupled from the money.**
- The bureau fee is charged twice because the bureau is an external party that has its own idempotency. That is a real cost and it is reconciled monthly against the fraud-check record; it is not a customer-facing defect.

The rule this establishes is the one to carry into any NATS design: **the bus decides delivery; a business key decides effect.** [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §6 (dedupe keys and the dedupe store) and §10 (transactional outbox) are the general treatment; this example adds the NATS-specific twist that a *request-reply* path has no ack, no redelivery and no window, so the idempotency key is not a belt-and-braces control here - it is the only control.

### What JetStream's dedupe window would and would not have caught

Now replay the incident with JetStream in front of `fraud.check`. Suppose the payments team had created a stream `FRAUD_CHECKS` on `fraud.check`, retained with limits, and published each request with a `Nats-Msg-Id` header.

| Variant | Would the 2-minute window have caught it? |
|---|---|
| **Retry with the same `Nats-Msg-Id` at t+800 ms** - i.e. the bank computed a stable id such as `P-8841-check` | **Yes.** The second publish arrives 0.8 s after the first, inside the **2m0s** window: "the server refuses to store the same ID twice within the stream's duplicate-tracking window", the `PubAck` returns the original sequence with `duplicate: true`, nothing new is stored, and the fraud service is invoked **once**. This is the case JetStream's feature was built for, and it works |
| **Retry at t+3 minutes** - a stall, a queue of approvals, an operator replay after a failed deployment | **No.** 2 minutes is 120 s; a retry at 180 s is 60 s outside the window and is stored as a new message with a new sequence number (arithmetic from the documented default, §12). Two entries, two invocations |
| **Retry that mints a new identifier** (`R-2`, as in the timeline above) | **No.** Dedupe is keyed on the header value; a new value is a new message. This is the most common real-world shape of "retry" and the window is blind to it |
| **A worker crashes and the message is redelivered after `AckWait` (30 s default)** | **No, and this is the conceptual gap.** The stored message is stored once; the *delivery* happens twice. Publish-side dedupe sees one message. Only consumer-side idempotency (the `P-8841` ledger key) absorbs the second execution |
| **A slow worker that takes 45 s to answer** | **No.** A crashed worker and a slow worker are indistinguishable to the server - "it only knows the ack hasn't come" - so the message is redelivered at 30 s while the first worker is still calling the bureau. Two bureau calls, one stored message |
| **The verdict reply lost because the requester stopped listening** | **No.** The reply goes to `_INBOX.<nuid>`, a per-connection wildcard address; no stream captures it, and a request-reply design does not put a stream on an inbox. The fix is not a window - it is either a stream on the reply subject with a durable consumer bound to it (turning request-reply into a durable mailbox), or accepting the loss and reconciling |
| **A retry three days later when the stream's `MaxAge` is shorter than that** | **No, and coverage is bounded by retention too**: dedupe state is retained within the window, and the message itself leaves the stream when `MaxAge`/`MaxBytes` says so |

The honest summary is a two-line design rule:

> **JetStream's duplicate window closes one shape of duplicate - a repeat publish of the same `Nats-Msg-Id` within two minutes. It does not close redelivery duplicates, slow-worker duplicates, re-identifiered retries, or after-the-window retries. Consumer-side idempotency closes all of them, and it is the only thing that closes the ones that cost money.**

### What Cymbal Bank would change in the design

1. **Keep the fraud check on core NATS for latency, but change what the timeout means.** On timeout, `payments-api` must not re-decide. It records the instruction as `PENDING_FRAUD_OUTCOME` keyed by `P-8841` and runs a reconciliation loop that asks the fraud service for the assessment *by instruction key* (a durable lookup, not an inbox), or queries the bureau. The retry, if any, carries `P-8841` as a stable `Nats-Msg-Id`.
2. **Put a workqueue stream on `fraud.check` if the verdict is a work item, not a fact.** With `Nats-Msg-Id = "<instruction_key>-check"` and a shared pull consumer, a crashed worker's request is redelivered after `AckWait` instead of vanishing, and the payments team gets the record it says it did not need - which is exactly the moment the thesis bites: the team chose a verdict over a record, and the incident is what a "no record" choice costs.
3. **Size `AckWait` to the slowest legitimate bureau call, not to the default.** For a bureau that can take 2 s, 30 s is comfortably fine; the rule is that a slow worker must not be indistinguishable from a dead one.
4. **Never let the idempotency window be the idempotency mechanism.** The 2-minute window is a publish-side convenience. The ledger's unique key is the control; the window is an optimisation that reduces the work the retry causes.
5. **Alert on the right signal.** There is no lag metric on a core request-reply path. What existed in this incident was a timeout count in `payments-api` logs and a `slow_consumers` counter in `/varz` that was `0` - because the failure was not slow consumption, it was a deadline shorter than a downstream call. That distinction is §9's point about what an on-call engineer actually looks at.

---

## 15. The Claims Audit

✅ verified at source this pass. ⚠ flagged: approximate, vendor claim, secondary source, single-migrator report, or inference. ❌ rejected. Every row was read on **2026-12-26** unless noted.

| # | Claim | Status | Source |
|---|---|---|---|
| 1 | NATS Server 2.15.4 released 15 December 2026; 2.15.0 released 17 September 2026 | ✅ | github.com/nats-io/nats-server/releases (and the v2.15.0 tag page) |
| 2 | Documentation is labelled "Version: 2.15 (latest)" | ✅ | docs.nats.io reference pages |
| 3 | Licence is Apache 2.0 for server and clients; unchanged as of 15 December 2026 | ✅ | nats.io/about; synadia.com blog 15 Dec 2026; cncf.io 1 May 2025 |
| 4 | Accepted to CNCF Incubating 15 March 2018; Graduated 2 November 2026; graduation announced 10 November 2026 | ✅ | cncf.io/projects/nats; cncf.io announcement 10 Nov 2026 |
| 5 | First commit 30 October 2010 | ✅ (CNCF page) | cncf.io/projects/nats, LFX Insights panel |
| 6 | NATS originated as Cloud Foundry's messaging control plane, written in Ruby, ported to Go | ⚠ | Wikipedia: NATS Messaging (secondary source; not found on nats.io or docs.nats.io in this pass) |
| 7 | Synadia founded 2017; named investors | ✅ as the announcement's own boilerplate | cncf.io announcement 1 May 2025 |
| 8 | April–May 2025: Synadia notified CNCF of intent to withdraw and adopt BUSL; maintainer minutes and exit proposal in the cncf/foundation repository; demand for domain and GitHub within two weeks; $10,000 trademark-legal-cost reimbursement | ✅ | cncf.io blog, updated 28 April and 1 May 2025 |
| 9 | 1 May 2025 agreement: two trademark registrations assigned to the Linux Foundation; domain and repos remain with CNCF; Apache-2.0; fork would use a new name | ✅ | cncf.io announcement 1 May 2025 |
| 10 | From 15 January 2027 public patches only for the current minor line; 30-day N/N-1 transition; 2.16 planned for March 2027; Synadia Enterprise N-1 and Enterprise Extended N-3 | ✅ | nats.io blog 15 Dec 2026; synadia.com blog 15 Dec 2026; nats.io/about roadmap |
| 11 | Core NATS is at-most-once; no storage, no acknowledgement, no broker queue | ✅ | docs.nats.io/learn/core-nats |
| 12 | A publish with no interest is a silent no-op; publisher cannot distinguish delivered from undelivered | ✅ | docs.nats.io/learn/core-nats/publish-subscribe |
| 13 | Queue groups deliver to one randomly chosen member, per message, not load-aware; slow-consumer disconnect removes a member | ✅ | docs.nats.io/nats-concepts/queue |
| 14 | Request-reply uses a unique inbox reply subject, `_INBOX.<nuid>`; a per-connection `_INBOX.>` subscription appears in the `/connz` example | ✅ | docs.nats.io/nats-concepts/reqreply; monitoring chapter |
| 15 | "No responders" is returned immediately when there are no subscribers; a timeout is distinct | ✅ | docs.nats.io/nats-concepts/reqreply |
| 16 | Wildcards: `*` one token, `>` one or more tokens at the end; publishers always name a full subject | ✅ | docs.nats.io/nats-concepts/subjects |
| 17 | Reserved prefixes `$SYS`, `$JS`, `$KV`, `$O`, `$SRV`, `_INBOX`; reserved characters `.`, `*`, `>`, whitespace | ✅ | docs.nats.io/nats-concepts/subjects |
| 18 | Naming guidance: ~16 tokens, under 256 characters | ✅ | docs.nats.io/nats-concepts/subjects (best practices) |
| 19 | Defaults: `max_payload` 1 MB (ceiling 64 MB, advise ≤8 MB), `max_pending` 64 MB, `max_control_line` 4 KB, `max_connections` 64K, `write_deadline` 10 s, `ping_interval` 2m, `ping_max` 2, `lame_duck_duration` 2m (min 30 s), `lame_duck_grace_period` 10 s, `no_fast_producer_stall` false, `max_closed_clients` 10 000 | ✅ | docs.nats.io/running-a-nats-service/configuration (Properties tables) |
| 20 | JetStream is off by default; `store_dir` sets file storage | ✅ | configuration reference, JetStream section |
| 21 | Stream defaults: replicas 1, file, limits, discard old, duplicate window 2m0s, max msgs/bytes/age/message-size unlimited | ✅ | docs.nats.io/nats-concepts/jetstream/streams |
| 22 | `num_replicas` min 0, max 5; `retention` values limits/interest/workqueue, default limits; `storage` default file; `discard` default old; `duplicate_window` default 0 = server default | ✅ | docs.nats.io/reference/jetstream/api/stream/create |
| 23 | One subject binds to exactly one stream; overlapping subjects are rejected | ✅ | docs.nats.io/nats-concepts/jetstream/streams |
| 24 | Retention policies: limits / interest (removed once every interested consumer acks; dropped at once if no consumer is interested) / workqueue (first ack removes; non-overlapping filters required) | ✅ | docs.nats.io/learn/jetstream/retention-policies; stream create reference |
| 25 | `AckWait` default 30 s; redelivery after the timer; server cannot distinguish a crash from slow work | ✅ | docs.nats.io/learn/jetstream/worker-pool |
| 26 | Dedupe: `Nats-Msg-Id` header; within the window the `PubAck` returns the original sequence with `duplicate: true`; the window is a stream setting | ✅ | docs.nats.io/learn/jetstream/publishing |
| 27 | R=3 production floor; R=5 maximum; R=1 default has no fault tolerance; storage type cannot be mixed within a stream | ✅ | docs.nats.io/learn/jetstream/surviving-node-loss |
| 28 | `PubAck` is returned only after quorum commit; reads from a follower can lag; a write in flight when the leader dies is lost and the client must retry; loss of quorum blocks writes | ✅ | docs.nats.io/learn/clustering/replication-and-r3 |
| 29 | `sync_interval` defaults to 2 minutes; `always` fsyncs before `PubAck`; the documented multi-peer divergence scenario | ✅ | docs.nats.io/learn/clustering/replication-and-r3 |
| 30 | Leader election pauses writes for "the short window of that election" - no duration published | ✅ behaviour / ❌ any quoted millisecond figure | docs.nats.io/learn/jetstream/surviving-node-loss; §16 |
| 31 | Ports: 4222 client, 6222 route, 7222 gateway, 7422 leafnode, 8222 monitoring (conventional) | ✅ | topologies, leaf-nodes, clustering, monitoring chapters; cluster reference (`port` default 6222) |
| 32 | Full mesh of routes; n(n−1)/2 route pairs | ✅ mechanism; pair counts are arithmetic (3→3, 5→10, 7→21, 9→36) | docs.nats.io/learn/topologies; super-clusters |
| 33 | Gateways forward only where the remote cluster has interest, and prefer a local worker (geo-affinity) | ✅ | docs.nats.io/learn/topologies/super-clusters |
| 34 | Leaf nodes dial out, bridge interest, bind to an account; leaf listener default 7422 | ✅ | docs.nats.io/learn/topologies/leaf-nodes |
| 35 | Accounts are isolated tenants; `$G` is the implicit global account; `$SYS` is the system account; system subjects are accepted but never delivered cross-account | ✅ | docs.nats.io/learn/security/accounts-and-multitenancy |
| 36 | Operator mode: server trusts the operator public key; operator/account/user JWTs; auth callout; exports and imports | ✅ | docs.nats.io/learn/security |
| 37 | 2.15.4: ML-DSA post-quantum JWT/NKey support; `ocsp.allowed_clockskew` default 30 s | ✅ | github.com/nats-io/nats-server/releases/tag/v2.15.4 |
| 38 | 2.15: default 1000 consumers per stream (`default_max_consumers`, `-1` restores pre-2.15 behaviour); upgrade from ≥2.14.7 recommended; evacuate endpoints; stream backup/restore v2 | ✅ | docs.nats.io/release-notes/upgrade-to-2.15; nats.io 2.15 release post |
| 39 | Monitoring endpoints `/varz`, `/connz`, `/routez`, `/jsz`, `/healthz`; `slow_consumers` counter; `pending_bytes`; `?sort=pending&limit=10` | ✅ | monitoring chapter |
| 40 | Prometheus metrics come from a separate `prometheus-nats-exporter` repository; CNCF lists the exporter and Surveyor | ✅ | github.com/nats-io/prometheus-nats-exporter; cncf.io 10 Nov 2026 |
| 41 | No `/metrics` endpoint appears in the monitoring chapter | ⚠ absence of evidence, not a denial | monitoring chapter; §16 |
| 42 | CLI subcommands verified: `context`, `pub`, `sub`, `request`, `reply`, `stream` (add/info/edit), `consumer` (add/next), `server` (list/info/report), `auth`, `schema validate`; `nsc` is the standalone identity tool | ✅ | docs pages cited in §9; github.com/nats-io/natscli |
| 43 | Vendor performance claims: "millions of messages per second", "sub-millisecond latency", "typically ~15MB" RAM (docs) / "less than 20MB" (nats.io) - no test conditions on those pages | ⚠ vendor claim | docs.nats.io/nats-concepts/what-is-nats; nats.io/about |
| 44 | Sophotech: p99 ~150 ms → ~40 ms, ops hours → under one, burst delays minutes → seconds | ⚠ single-migrator report, no method | cncf.io 10 Nov 2026 |
| 45 | "more than 2,000 companies"; 6,377 contributors / 1,674 organisations; 400M+ downloads; ~20,900 stars | ✅ as quoted / ⚠ no methodology; note the CNCF project page's own panel reported 5,875 contributors and the repo page 21.4k stars on the same day | cncf.io 10 Nov 2026; cncf.io/projects/nats; github.com/nats-io/nats-server |
| 46 | Named users: NVIDIA, Walmart, AT&T, Capital One, MasterCard, PayPal, HP Enterprise, Duke Energy, Palo Alto Networks | ✅ as CNCF's published list / ⚠ no deployment detail | cncf.io 10 Nov 2026 |
| 47 | CNCF case studies: Zerodha (2020), Finleap Connect (2022), DeFacto (2023) | ✅ | cncf.io case-studies filter for NATS |
| 48 | "JetStream gives exactly-once" | ❌ | Docs: at-least-once plus bounded dedupe; §6, §12 |
| 49 | "NATS has a queue in the core" | ❌ | §3, §4: queue group is a subscription attribute with no storage or acks |
| 50 | "R=3 means acked writes are on physical disk" | ❌ | §7: `sync_interval` default 2m; commit is a quorum-memory promise unless `sync: always` |
| 51 | "Wikipedia: stable release 2.15.3 (11 November 2026)" | ⚠ stale | en.wikipedia.org/wiki/NATS_Messaging, read 2026-12-26; GitHub showed 2.15.4 (15 Dec 2026) |
| 52 | Sibling guides' dates for NATS 2.0 (2019) and JetStream (2021); 2.12.14 released 30 July 2026 (solace_platform_alternatives_guide §7) | ⚠ not re-verified this pass | kafka_alternatives_guide.md §3; solace_platform_alternatives_guide.md §7 |
| 53 | Repository grep: `air_traffic_management_guide.md` has 8 case-insensitive NATS hits, all National Air Traffic Services or North Atlantic Track System; `fix_protocol_guide.md` has 0 case-sensitive and 1 case-insensitive hit, the anchor `#73-matching-engines-ecnats-and-execution-venues`; 5 literal `ECN/ATS` occurrences | ✅ measured | local `grep`, 2026-12-26 |
| 54 | Repository: 10 markdown files mention NATS, 5 mention JetStream | ✅ measured | local `grep -rl`, 2026-12-26 |

Two rejects are worth restating, because each is a sentence a reader might bring in from elsewhere: **an R=3 stream is not a durability guarantee against disk loss** (the quorum commits in memory; fsync is batched on a 2-minute timer by default), and **a timeout in request-reply is not a non-delivery** (the service may have acted; only `no responders` means the request had no addressee).

---

## 16. What Could Not Be Verified

Honest gaps, with what was tried. None of these was filled from memory.

1. **A published maximum cluster size.** Not found on docs.nats.io (topologies, clustering, super-clusters, gateways), nats.io/about, the CNCF project page or the nats-server repository in this pass. What *is* documented is a minimum of three servers for a Raft quorum, R=3 as the production floor for a stream, and R=5 as the maximum replication factor. Any "NATS supports at most N nodes per cluster" figure in circulation could not be traced to a source, so this guide states the structural constraint (n(n−1)/2 routes in a full mesh) instead of a limit.
2. **Leader election duration.** Documented qualitatively ("writes pause for the short window of that election"); no millisecond figure published in the pages read. RTO for a stream therefore has to be measured, not quoted.
3. **Cost model for raising the duplicate window.** `duplicate_window` is a nano-second field with a 0 default meaning the server default (2m0s); the documentation states the mechanism and not the resource cost. Raising it to hours is an untested configuration in this pass.
4. **The Cloud Foundry lineage at a primary source.** nats.io/about, docs.nats.io and the CNCF project page do not carry the Cloud Foundry/Ruby→Go story; the only source read was Wikipedia. Marked ⚠ throughout. Likewise the 2019 (NATS 2.0) and 2021 (JetStream) dates were carried over from the repository's own sibling guides and not re-verified at a release page this pass.
5. **`solace_platform_alternatives_guide.md` §7's "2.12.14 released 30 July 2026".** Not re-verified here; GitHub's current release is 2.15.4. Left in §15 as a flagged claim about a sibling guide rather than silently corrected.
6. **The third-party security audit** referenced as a graduation requirement ([ostif.org/nats-audit-complete](https://ostif.org/nats-audit-complete/)) was not read; its scope, findings and remediation status are unknown to this guide.
7. **The full consumer ack-policy enumeration.** `explicit` is documented in every example read; `AckAll` is referenced in nats-server release notes; a third (no-ack) value was not verified at a documentation page, and is described in §6 only by the two attested values.
8. **The complete monitoring endpoint index.** The monitoring chapter walks `/varz`, `/connz`, `/routez`, `/jsz` and `/healthz`; `/raftz`, `/leafz` and `/idz` appear in the reference or release notes; whether other endpoints exist (a native `/metrics` among them) was not enumerated. §15's row 41 is therefore an absence of evidence.
9. **Any vendor benchmark with published methodology.** The project pages state throughput and latency figures without test conditions; the one before/after figure in the record is a single migrator's report. No independent benchmark was run or read.
10. **The 2025 Synadia episode as reported by third parties.** InfoQ's article URL returned a bot-check page (HTTP 405) and was not readable; the `web_search` tool returned no results throughout this pass, so every source in this guide was reached by direct URL. The episode is therefore sourced entirely to CNCF's and Synadia's own published statements - primary, but not independent. A bank's vendor-risk file should seek the third-party press record separately.
11. **A supported version-skew window for servers inside one cluster.** The docs state a release policy and a 2.14→2.15 upgrade recommendation; no "N and N-1 may interoperate in one cluster" statement was found.
12. **Whether `nats-server` exposes Prometheus metrics natively.** Not found in the monitoring chapter; the exporter repository exists and is Apache-2.0. Stated as "not found", not as "does not exist".

---

## 17. The Glossary, the Cross-References and the Close

### Glossary

**Account** - the tenancy boundary: an isolated subject space with its own users. The same subject string in two accounts is two different subjects. Every server also has `$G` (the implicit global account) and a system account, `$SYS` by default.

**AckWait** - how long the server waits for a consumer's acknowledgement before redelivering. Default **30 s**.

**Consumer** - a server-side, stateful cursor over a stream; several clients can share one, and the server - not the application - holds the position.

**Duplicate window** - the per-stream period, default **2 minutes**, during which a second message with the same `Nats-Msg-Id` is refused and the `PubAck` reports `duplicate: true`.

**Full mesh** - the cluster topology in which every server holds a route to every other; n(n−1)/2 routes.

**Gateway** - a cluster-to-cluster connection, forwarding only where the remote cluster has interest, with local-worker preference (geo-affinity).

**Interest** - the set of subscriptions matching a subject, resolved at delivery time; also the name of the retention policy that deletes messages once no interested consumer remains.

**JetStream** - the persistence layer in the same binary: streams, consumers, replication, and (built on those) key-value and object stores. Off by default.

**Leaf node** - a server that dials out to a hub and bridges subject interest across one outbound link.

**Meta layer** - the cluster-wide layer that decides which servers may host a stream or consumer; it has its own Raft peer set, independent of the stream and consumer layers (reworked in 2.15).

**NKey** - a public-key identity for a client, account, operator or leaf node, based on ed25519; ML-DSA variants are supported from 2.15.4.

**No responders** - the immediate error a request receives when no subscriber exists for the subject. Distinct from a timeout.

**Queue group** - a name attached to a subscription; the server delivers each message to one randomly selected member of that group. No storage, no acks, no redelivery.

**Route** - a server-to-server connection inside a cluster.

**`sync_interval`** - the timer on which JetStream batches fsyncs for file storage. Default **2 minutes**; `always` syncs before the `PubAck`.

**Stream** - a server-side store bound to one or more subject patterns; one subject belongs to exactly one stream; names are permanent.

**Subject** - a dot-separated, case-sensitive address; tokens, `*` (one token) and `>` (one or more tokens, last position) for subscribers only.

**Super-cluster** - clusters joined by gateways.

**WorkQueue** - the retention policy in which the first consumer ack removes a message for everyone; consumers must use non-overlapping subject filters.

### Cross-references

- [kafka_alternatives_guide.md](kafka_alternatives_guide.md) - the Kafka-alternatives taxonomy this guide does not repeat; §3.5 is the 16-line Kafka-versus-NATS table, and §11 here extends it with the axes it omits (inbox/RPC, dedupe mechanics, partition model, fsync window, ops count). Its §14 both-and pattern is the basis of §13's objection 3.
- [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) - delivery semantics, idempotency keys (§6), the DLQ (§7), the transactional outbox (§10) and its own payment worked example (§12) on a Kafka pipeline. §14 here is the request-reply version of the same lesson.
- [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) - the Solace-alternatives landscape; §7 already judges NATS as a lightweight replacement candidate and records the wildcard and governance caveats this guide expands.
- [solace_platform_guide.md](solace_platform_guide.md) - Solace itself: topics, queues, VPNs, DMR, the comparison against Kafka and IBM MQ. The routed-broker column of §11 cites it.
- [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) - failure domains, blast radius, the silo/pool/bridge isolation postures and the noisy-neighbour argument. §8 here applies that vocabulary to NATS accounts; the guide itself mentions NATS nowhere (measured 2026-12-26), so there is nothing to repeat.
- [dds_guide.md](dds_guide.md) - the data-centric pub/sub alternative with no broker in the data path; the other answer to "Latency transport without a store".
- [../banking/fix_protocol_guide.md](../banking/fix_protocol_guide.md) - the trading-protocol guide whose "ECN/ATS" anchor is a false positive for NATS (§10).
- [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md) and [../banking/financial_infrastructure_guide.md](../banking/financial_infrastructure_guide.md) - the ledger and payment-rails context that §14's idempotency key sits in.
- [air_traffic_management_guide.md](air_traffic_management_guide.md) - the other NATS: National Air Traffic Services and the North Atlantic Track System (§10).

### The Close

The argument, in order.

NATS is an address space with a bus underneath it, and the order in which those two halves arrived explains the product. The primitive is the subject, not the queue: request-reply is a subject plus an inbox wildcard, load balancing is a queue-group name on a subscription, and durability is a separate add-on - streams, consumers, sequence numbers and Raft - bolted onto a bus that was designed to store nothing. That is why a single binary can be both the lowest-ceremony RPC mesh in the catalogue and a store whose vocabulary feels imported: the vocabulary *was* imported, and the constraint that one subject binds to exactly one stream is the fingerprint of the order of construction. **The architecture you choose is the answer to whether your messages were ever meant to be stored.**

What is superb, verified: one binary, one config file, one monitoring port, no external coordination service; request-reply and load balancing as syntax rather than products; a full mesh inside a site, gateways between sites, and leaf nodes where the network only dials out; accounts as a genuinely cheap tenancy boundary with an operator/JWT identity model on top; and an operations surface short enough to learn and a CNCF graduation on 10 November 2026 that came with a third-party audit requirement.

What is thin, also verified: at-most-once is the default and it fails silently; the durability story is a quorum story, and the fsync is batched on a **two-minute** timer unless you set `always`; R=5 is the ceiling; there are no partitions, no keys and no per-key ordering; the duplicate window is **two minutes** and is publish-side, so it closes one shape of duplicate and none of the shapes that redeliver; streams default to **unlimited** retention and **R=1**; accounts do not partition servers, disks or quorums; and the backend patch window narrows to the current minor line on **15 January 2027**.

The case against the thesis was printed as strongly as the evidence allows and it survives in two places: simplicity is a claim about deployment, not about behaviour, and the 2.15 changelog is the receipt; and subject naming is an unmanaged governance problem with no owner primitive, no registry and no schema - which is a cost line a bank should budget rather than deny. It fails in two places as well: the store was added late, but a stream bound to a subject pattern with no connector between them is a real design win; and "you will run Kafka too" is a statement about volume and retention days, not about the address space.

The worked example is where this guide takes its own stand. Cymbal Bank's fraud check times out at 800 ms, the service acts at 1.9 s, the reply is dropped as a silent no-op, and a retry reaches a second queue-group member: one instruction, two bureau calls, and the customer charged once only because a ledger's unique key said so. JetStream's two-minute window would have caught exactly one variant of that incident - the repeat publish with the same `Nats-Msg-Id` inside two minutes - and would have been blind to the retry at three minutes, the retry with a new identifier, the worker redelivered after `AckWait`, and the reply that nobody was listening for. **The bus decides delivery; a business key decides effect**, and in a request-reply design with no ack and no window, the business key is not a belt - it is the only control.

What this guide does not do is declare a winner between NATS and a log. It declares something narrower, and it is hoped more useful: **if you are buying an address space, NATS is excellent and you should buy the store only when you can name the bytes and the days; if you are buying a record, the address space is the front door and JetStream is the option you exercise selectively - and either way, the timeout you set is a promise about the customer, not about the message.**

**a subject is not a queue, a timeout is not a non-delivery, and a durable message is a decision you make about whether it was ever meant to be stored.**

---

*Related guides: [kafka_alternatives_guide.md](kafka_alternatives_guide.md) (the Kafka-alternatives taxonomy and the §3.5 Kafka-versus-NATS table this guide extends) · [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) (delivery semantics, idempotency keys, DLQ, outbox) · [solace_platform_alternatives_guide.md](solace_platform_alternatives_guide.md) (the Solace-alternatives landscape and §7's lightweight candidates) · [solace_platform_guide.md](solace_platform_guide.md) (Solace itself: topics, queues, VPNs, DMR) · [high_availability_multitenant_architecture_guide.md](high_availability_multitenant_architecture_guide.md) (failure domains, isolation postures, the noisy neighbour) · [dds_guide.md](dds_guide.md) (the data-centric low-latency alternative) · [air_traffic_management_guide.md](air_traffic_management_guide.md) (the other NATS: the UK ANSP and the North Atlantic Track System) · [../banking/fix_protocol_guide.md](../banking/fix_protocol_guide.md) (FIX, where "ECN/ATS" is not a message bus) · [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md) · [../banking/financial_infrastructure_guide.md](../banking/financial_infrastructure_guide.md)*

— Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore
