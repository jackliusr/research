# Change Data Capture Solutions: Who Pays for the Bet on the Log

*A deep-dive on the CDC **solutions** market rather than the CDC **methods**: the transaction log as a system of record and what it does and does not guarantee, the ten mechanics that actually decide a comparison (snapshot-plus-stream handover, position management, per-key ordering, delivery semantics, DDL, tombstones, resnapshot, in-progress transactions, DBMS coverage, lag measurement), the open-source options (Debezium, Maxwell, Canal, native logical replication), the commercial and managed options (Oracle GoldenGate, Qlik Replicate, Striim, Fivetran HVR, AWS DMS, IBM Data Replication), the SaaS and ELT-side options and the pricing model that makes them cheap on a narrow schema and expensive on a wide one, the head-to-head, the operational failure story, schema change, the mainframe case, cost and licensing, the case **against** CDC, when not to use it at all, and a Cymbal Bank intraday liquidity cut-off worked example — with the final word: **pick the log, not the logo.***

> **Author:** Jack Liu Shurui — Solution Architect at Cymbal Bank, Singapore
> **Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
> **Series:** Integration / Data Movement (technology/)
> **Audience:** Solution architects, data-platform engineers, DBAs who own the log volume, integration leads choosing a CDC product
> **Last Updated:** December 2026

**Boundary with its siblings — read these first.** This guide does **not** explain CDC methods. That taxonomy — log-based, timestamp/trigger, snapshot differential — lives in [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) §6 "Change Data Capture Deep Dive" (its §6.2 compares the three methods, its §6.3 gives the reference Kafka pipeline, its §6.4 lists the challenges). Where this guide says "log-based", it assumes you have read that comparison. The bus that carries the changes is owned by [kafka_alternatives_guide.md](kafka_alternatives_guide.md) (no `kafka_guide.md` lives under technology/ — the banking-context Kafka guide is at [../banking/kafka_guide.md](../banking/kafka_guide.md), while the bus material used here sits in the alternatives and virtualisation guides); stream processing on top of the changes is [event_stream_processing_guide.md](event_stream_processing_guide.md) and [apache_flink_guide.md](apache_flink_guide.md); the late-arrival and watermark side is [late_arriving_data_guide.md](late_arriving_data_guide.md); the legacy-estate pattern catalogue (IFCID-level mainframe access, CICS, IMS, VSAM, the strangler fig) is [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md); the lakehouse table format that usually sits downstream is [data/paimon_iceberg_delta_comparison.md](data/paimon_iceberg_delta_comparison.md); the delivery-semantics theory is [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) and [ddia_study_companion_guide.md](ddia_study_companion_guide.md).

**What this guide owns.** Solutions. A product's name, its vendor's current ownership, its licence term, the DBMSes it is genuinely strong on, what its source-side agent does to the log, how it manages position, how it behaves when it breaks at 08:59 on a reporting day, what it costs, and — printed as hard as the thesis — the honest case for never adopting it.

---

**How to read this guide.** The argument is in **§2** (the bet on the log) and **§3** (the mechanics that decide comparisons); if you have twenty minutes read those two and **§12** (the case against) and **§13** (when not to use it). If you are choosing a product, read **§3**, then **§7** (the head-to-head table), then **§11** (cost) — and only then read the vendor sections §4–§6. If you are the one who will be paged, read **§8**. If your estate is a mainframe, start at **§10**. Every factual claim about a product, a vendor, a licence or a capability carries a verification date; the audit is in **§15** and the things I could not verify are in **§16**, stated plainly rather than smoothed over.

---

## Table of Contents

1. [The Gap, the Boundary, the Thesis](#1-the-gap-the-boundary-the-thesis)
2. [The Bet: The Transaction Log as System of Record](#2-the-bet-the-transaction-log-as-system-of-record)
3. [The Mechanics That Decide a Comparison](#3-the-mechanics-that-decide-a-comparison)
4. [The Open-Source Solutions](#4-the-open-source-solutions)
5. [The Commercial and Managed Solutions](#5-the-commercial-and-managed-solutions)
6. [The SaaS and ELT-Side Solutions](#6-the-saas-and-elt-side-solutions)
7. [The Head-to-Head](#7-the-head-to-head)
8. [Failure and Operations](#8-failure-and-operations)
9. [Schema Change and the Migration Problem](#9-schema-change-and-the-migration-problem)
10. [CDC and the Mainframe](#10-cdc-and-the-mainframe)
11. [Cost and Licensing](#11-cost-and-licensing)
12. [The Case Against CDC](#12-the-case-against-cdc)
13. [When Not to Use CDC at All](#13-when-not-to-use-cdc-at-all)
14. [The Cymbal Bank Worked Example: The 09:00 Intraday Liquidity Cut-Off](#14-the-cymbal-bank-worked-example-the-0900-intraday-liquidity-cut-off)
15. [Claims Audit](#15-claims-audit)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [Glossary, Cross-References, and The Close](#17-glossary-cross-references-and-the-close)

---

## 1. The Gap, the Boundary, the Thesis

### 1.1 The gap

Every vendor in this market sells the same diagram: a database on the left, a connector in the middle, a warehouse or a Kafka topic on the right, an arrow with "real time" written on it. The diagram is true for all of them and therefore decides nothing. What decides the outcome is invisible in the diagram:

- **What the source-side agent actually reads.** A transaction log that was never designed to be read by a stranger, or a change table that a vendor agent maintains inside your database. These are different products with different failure modes.
- **Where the position lives.** In Kafka's offsets topic, in a vendor repository database, in the source's replication slot, or — worst — in nobody's memory at all, which is when a restart silently re-snapshots or silently skips.
- **What happens to the DDL.** Whether a schema change at 02:00 produces a clean event, a connector restart, a dead consumer, or a silent mis-mapping.
- **Who pays when the log fills the disk.** Usually the DBA, who was not in the product selection meeting and who now owns a new retention requirement on a system they cannot let fill up.

The gap this guide fills is the comparison that follows from those four questions rather than from a connector count.

### 1.2 The boundary, stated precisely

| Topic | Owner guide | What this guide does instead |
|:---|:---|:---|
| CDC method taxonomy (log-based vs timestamp/trigger vs snapshot differential) | [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) §6 | Cross-references; does not re-explain methods |
| Transport, topics, replay, broker retention | [kafka_alternatives_guide.md](kafka_alternatives_guide.md) | Treats the bus as a given sink |
| Stream processing, exactly-once in Flink, watermarks | [event_stream_processing_guide.md](event_stream_processing_guide.md), [apache_flink_guide.md](apache_flink_guide.md) | Stops at the change event |
| Late data, allowed lateness, corrections | [late_arriving_data_guide.md](late_arriving_data_guide.md) | Stops at the change event |
| Mainframe integration patterns, IMS/CICS/VSAM access styles | [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) | Adds the specific log/change-table question |
| Lakehouse table formats and merge semantics | [data/paimon_iceberg_delta_comparison.md](data/paimon_iceberg_delta_comparison.md) | Treats the target as a given |
| **Products, mechanism-level differentiation, failure behaviour, cost, and when not to use CDC** | **this guide** | — |

### 1.3 The thesis

> CDC is not a product category with a feature table. It is a bet: that the database transaction log will stay **readable**, stay **ordered**, and stay **retained** long enough for you to drain it. Every solution in this market is a different answer to *who pays for that bet* — whose disk the retention consumes, whose DBA is woken, whose schema registry absorbs the DDL, whose invoice covers the MAR count for a wide table.

Three organising claims follow, and the rest of the guide decomposes into them:

1. **Choose by the DBMS and the log, not by the connector count.** A managed platform advertising 700+ connectors is advertising the applications you do not need; the connector you *do* need is gated to a higher tier, in beta, or absent. During this pass, Fivetran's public pricing and billing documentation listed **700+ managed connectors** while gating its **Oracle, Oracle EBS, Oracle RAC, Oracle RDS, SAP ERP on HANA, SAP OData, Db2 for z/OS and Db2 for LUW** connectors to its Enterprise and Business Critical plans — with **Db2 for z/OS and Db2 for LUW explicitly marked Beta** (Fivetran pricing page and Plans and Billing docs, checked 19 Dec 2026). Airbyte's pricing page also advertises **700+ connectors** (Airbyte pricing page, checked 19 Dec 2026). Debezium — the reference open-source engine — lists **16 source connectors** in its 3.8 documentation, six of them incubating (Debezium 3.8 source connectors index, checked 19 Dec 2026). The catalogue number is a marketing number. The mechanism is the product.
2. **A product's value is mostly decided by what its source-side agent does to the log, its position management, and its schema-evolution behaviour.** Debezium's Db2 connector does not read a raw Db2 log at all: it reads **change-data tables** maintained by the Db2 capture agent, and a schema update requires "a Db2 database administrator with elevated privileges" (Debezium 3.8 Db2 connector docs, checked 19 Dec 2026). That single sentence separates Debezium-on-Db2 from Debezium-on-MySQL in every way that matters operationally — same product brand, different bet.
3. **The failure that matters is not "it does not connect." It is the missed change nobody noticed.** Log-based CDC does not fail loudly when a position is lost past the retention window; it fails with missing rows. A shared PostgreSQL replication slot delivers each change to exactly one consumer, and PostgreSQL "provides no warnings when this misconfiguration occurs, making the data loss silent and difficult to detect" (Debezium 3.8 PostgreSQL connector documentation, checked 19 Dec 2026). That is the archetype of the whole class.

### 1.4 What follows for a selection process

If the bet is on the log, then the selection questions are questions about the log, not about the connector list:

- Is the log readable by a third party at all on this DBMS and this version, and at what cost to the DBA (remembering that enabling it is usually a change with a rollback plan)?
- Who holds the position, and what exactly happens on restart if that position is stale or gone?
- What is retained, by whom, for how long, and on whose disk?
- What does a schema change do, in the product's own documentation, not its marketing deck?
- What is the failure signal, and does it go to a human who will act on it?

The remainder of this guide answers those for each family of solutions.

---

## 2. The Bet: The Transaction Log as System of Record

### 2.1 Why the log is the right place to bet

A database transaction log is written for recovery and replication, not for readers. That single provenance explains both its strength and its weakness:

**What the log guarantees**, by construction on every mainstream DBMS:

- **Durability order.** A committed transaction's changes are in the log before the commit is acknowledged. A reader that has drained the log up to position *P* has, by construction, seen every committed change before *P*.
- **Transaction boundaries.** The log is transactional. Changes belonging to one transaction appear together, with a commit marker. This is what makes a change stream replayable without half-applied states *if* the reader respects boundaries (see §3.8 — not all of them do, and PostgreSQL's logical decoding publishes during commit, not after).
- **All row-level changes subject to the log's own settings, including deletes.** A delete is a log record. This is the property that the timestamp/trigger method in [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) §6.2 does not have, and it is the reason log-based CDC won the argument for anything that needs deletions.
- **Ordering per source, at the log.** One log, one order. Everything downstream that claims per-key ordering is a consequence of this and of how the reader partitions (see §3.3).

**What the log does not guarantee, and where the bet gets interesting:**

- **It is not eternal.** Retention is a policy on someone else's server and is set for *their* reasons. MySQL 8.4's `binlog_expire_logs_seconds` defaults to `2592000` seconds — 30 days — with `binlog_expire_logs_auto_purge` `ON` by default, and `PURGE BINARY LOGS` available for manual removal (MySQL 8.4 Reference Manual §19.1.6.4, checked 19 Dec 2026). Thirty days is a number that exists for the replica's sake, not for your backfill. Two honest categories of DBA will shorten it: the one whose disk is filling, and the one who read a security bulletin.
- **It is not free.** PostgreSQL's own documentation is blunt: "Beware that replication slots can cause the server to retain so many WAL segments that they fill up the space allocated for `pg_wal`." `max_slot_wal_keep_size` exists to limit the WAL retained by slots, and without streaming replication or a WAL archive, "the server might recycle old WAL segments before the standby has received them" — after which the reader must be reinitialised from a new base backup (PostgreSQL 19 documentation §26.2, checked 19 Dec 2026). This is the technical content of "the DBA owns the disk": your lag becomes their capacity incident.
- **It does not always contain the schema.** This is the single most misunderstood point in the market. MySQL writes DDL statements to the binlog, and Debezium "parses them and updates an in-memory representation of each table's schema", recording them "along with the position in the binlog where each DDL statement appeared" in a schema history topic (Debezium 3.8 MySQL connector docs, checked 19 Dec 2026). PostgreSQL logical decoding **does not support DDL changes at all** — Debezium's own PostgreSQL documentation states that "logical decoding does not support DDL changes. This means that the connector is unable to report DDL change events back to consumers" (Debezium 3.8 PostgreSQL connector docs, checked 19 Dec 2026). Same product, same release, entirely different schema story by DBMS. A vendor's "supports schema evolution" claim means one thing on MySQL, another on PostgreSQL, and another on Db2 where the change table must be altered too.
- **It does not contain intent.** The log records that column `status` changed from `P` to `S`. It does not record that this was a payment settlement, that it belongs to a batch, or that a downstream consumer's business rule cares. CDC moves state; meaning has to be reconstructed (the outbox pattern in [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) exists precisely because the log has semantics the repository does not).
- **It does not respect your readers.** Logical decoding in PostgreSQL publishes changes during commit rather than after commit, so clients "can observe inconsistent states" in two documented ways: uncommitted changes published when the primary dies before replication completes, and changes that cannot yet be read (read-after-write) because replication is in flight (Debezium 3.8 PostgreSQL connector docs, checked 19 Dec 2026). Nothing in CDC makes a source's isolation semantics vanish; they leak into the stream.

### 2.2 The log is a system of record with a different contract per DBMS

The comparison that matters is not "which product" but "which log". Summarised from primary docs checked on 19 Dec 2026:

| DBMS | What the reader reads | Contract that decides the bet | Verified source |
|:---|:---|:---|:---|
| PostgreSQL | WAL, via logical decoding (`wal_level=logical`); the connector needs `SELECT` on tables for the snapshot and a replication role for streaming | Slot retains WAL (can fill `pg_wal`); DDL is not decoded; changes published at commit | PostgreSQL 19 docs §26.2; Debezium PostgreSQL connector docs |
| MySQL / MariaDB | Binary log (row-based recommended; DDL statements also written) | Binlog retention by expiry variable (30-day default); DDL appears in the log and is parsed; connector needs a binlog position or GTID set | MySQL 8.4 Reference Manual §7.4.4, §19.1.6.4; Debezium MySQL connector docs |
| SQL Server | The database transaction log, via **SQL Server Agent** capture jobs; changes land in change tables queried by table-valued functions | If the Agent job does not run, nothing is captured; applies to SQL Server and Azure SQL Managed Instance (Azure SQL Database has its own CDC) | Microsoft Learn "What is change data capture (CDC)?", last updated 20 Jul 2026 |
| Oracle | Redo log files; LogMiner is a database feature that provides a SQL interface over online and archived redo logs; supplemental logging is the enablement step (documented for GoldenGate; from Oracle Database 21c, logical replication and supplemental logging can be enabled per table) | Retention is the archived redo log policy; supplemental logging changes what is in the log and how much | Oracle Database 26 "Using LogMiner to Analyze Redo Log Files", checked 19 Dec 2026 |
| Db2 (LUW; z/OS incubating in Debezium) | **Change-data tables** maintained by the Db2 capture agent, which the connector reads by LSN | The capture agent is a database-side component; schema changes require the change table to be updated by a DBA with elevated privileges; Debezium cannot be used with Db2 for z/OS versions using 6-byte LSNs | Debezium 3.8 Db2 connector docs |
| MongoDB (oplog/change streams) | Replication stream | Tied to the replica set's oplog window | Debezium 3.8 connector list |
| DB2 z/OS (commercial) | Db2 logs via purpose-built capture agents; see §10 | Not a general-purpose log reader; IBM Data Replication and the mainframe vendors are the reference | IBM Data Replication product page, checked 19 Dec 2026 |

Two consequences for anyone building a comparison table:

1. **"CDC connector" means two mechanically different things.** On MySQL, Oracle, PostgreSQL and SQL Server the reader is a log miner (or a change-table reader over a log miner). On Db2 it is a change-table reader over a *vendor-maintained* capture agent. The second has a database-resident footprint you must size, patch and back up.
2. **The retention question has a different answer per DBMS and a different owner.** WAL retention in PostgreSQL is controlled by a slot and can be capped with `max_slot_wal_keep_size`; MySQL's is a time-based expiry and a manual purge; Oracle's is the archived redo destination plus a deletion policy; SQL Server's is the change-table retention configured in the CDC job, plus Agent availability.

### 2.3 Position, retention, and the real shape of the bet

Define three quantities for any source:

- **R — retention:** how far back the source can still be read. Hours for a busy PostgreSQL primary with a tight `max_slot_wal_keep_size`, days for a MySQL binlog default, weeks for an Oracle archive destination.
- **L — lag:** how far behind the reader currently is, expressed in the same units.
- **P — position:** the identifier written down so that a restart resumes rather than re-snapshots.

The bet is `L < R` at all times, and `P` surviving every restart. Both halves fail silently and asymmetrically:

- If `L` crosses `R`, the reader cannot read the interval it missed. Correct behaviour is a loud refusal and a decision (a re-snapshot, or an incremental re-read of the gap). The wrong behaviour — skipping to the oldest available position — is a permanent hole in the data with no error message. Debezium's `snapshot.mode` values (§3.1) are, read carefully, a list of the ways the product tries to make that decision explicit rather than silent.
- If `P` is lost, the default is a **new snapshot** — which is correct and expensive, and which (per Debezium's RESTART behaviour, §3.1) restarts the whole snapshot if the connector dies mid-snapshot rather than resuming.

That is the whole thesis in one inequality. The vendor question is: who pays when `L ≥ R`? The DBA pays the disk, the platform team pays the re-snapshot, the business pays the silent hole, and the vendor's invoice is unaffected. This is why — printed as hard as anything in this guide — the "case against CDC" in §12 is not a strawman; for many estates the nightly extract, which has **no offset to lose**, wins.

---

## 3. The Mechanics That Decide a Comparison

The following ten subsections are the axes that the head-to-head table in §7 is built on. They are deliberately *not* features: none of them is a checkbox. Each is a behaviour you can only assess by reading a product's documentation about what it does when something is already wrong.

### 3.1 Snapshot-plus-stream and the handover

Log-based CDC alone cannot give you history, because the log is retained for a window. So every product does a snapshot of existing rows and then continues from a log position captured at the start of that snapshot. The correctness of the **handover** — no duplicate, no gap, no lost update in the interval between the read and the stream start — is the hardest part of the product to test and the most commonly fumbled in emergency resnapshots.

Documented behaviours worth comparing, from Debezium 3.8's PostgreSQL connector (checked 19 Dec 2026), whose `snapshot.mode` enum is the clearest published statement of the trade-off in the market:

| `snapshot.mode` | What it does | When it is the right choice | The cost it encodes |
|:---|:---|:---|:---|
| `initial` (default) | Snapshot when no Kafka offsets exist; afterwards stream from stored LSN | First run | Duplicates if the connector dies mid-snapshot |
| `always` | Always snapshot on start | After WAL segments are known to be gone; after cluster failover/promotion | Expensive; re-reading a live table |
| `initial_only` | Snapshot, then stop | Snapshot-only bootstrap of a target, streaming done elsewhere | No ongoing capture |
| `no_data` | Never snapshot; stream from stored LSN, or from slot creation if none | You know all needed data is still in the log | A gap is possible and silent if your assumption is wrong |
| `when_needed` | Snapshot only when offsets are missing, or when the recorded position is no longer available on the server | The pragmatic default for resilience | Can trigger large unexpected snapshots during an incident |
| `configuration_based` | Control snapshot behaviour via prefixed properties | Complex operational rules | More configuration to get wrong |
| `custom` | Pluggable `Snapshotter` implementation | Non-standard requirements | You own the correctness |

And the sentence that matters most for operations, from the same documentation: "If the connector fails, is rebalanced, or stops after Step 1 begins but before Step 5 completes, upon restart the connector begins a new snapshot" (Debezium 3.8 PostgreSQL connector docs, checked 19 Dec 2026). A snapshot of a large table that cannot finish in one attempt becomes an infinite retry loop, on a live source, until someone intervenes. Products differ in whether they checkpoint within a snapshot: Debezium's **incremental snapshot** capability captures tables "in phases, in a series of configurable chunks" using watermarks, and its 3.8 PostgreSQL connector also offers **chunk-based parallel snapshots** to distribute "smaller units of work across multiple threads" — both verified in the same documentation (checked 19 Dec 2026). Whether your chosen product can resume a snapshot mid-table is a question to ask of the docs, not the sales deck.

### 3.2 Position and offset management, and replay

Five places a position can live, each with a consequence:

1. **In the source** (a PostgreSQL replication slot, a MySQL binlog position held by a replica-like client). Pro: no external store. Con: the source now has an obligation to retain, and a slot that is never drained is a disk incident (see §2.1).
2. **In the bus's offsets store** (Kafka Connect offsets topic). Pro: transactional with the bus's own bookkeeping; reconnect-friendly. Con: outside the bus there is nothing; and offsets and stream-level retry can drift.
3. **In a vendor repository** (HVR's hub database, Striim's internal store, a CDC product's control schema). Pro: self-contained, supports multi-hop and non-Kafka destinations. Con: another database with its own HA, backup and upgrade story.
4. **In the target** (a target-side watermark table, common in ELT-style tools). Pro: the target is the truth. Con: the source-to-target gap is invisible from the target.
5. **Nowhere durable** (in memory, or a file on a container's ephemeral volume). This is the failure mode that produces the overnight double-load that nobody attributes to CDC.

**Replay** is the flip side: given a position, can the product re-read from it (and does the destination tolerate the duplicates that implies)? Every answer depends on §2.3: replay is only possible inside `R`. This is where the honest statement in §12 comes from — a nightly extract has no offset to lose because it re-derives its working set from the source every night.

### 3.3 Ordering per key

The source log has a total order. Readers partition. A Debezium MySQL or PostgreSQL connector writes events for a table to a topic keyed by the table's primary key by default, and the Kafka partitioning rule then gives you **per-key order, not global order**. Two things follow that vendors rarely print:

- **Cross-table order is not guaranteed** unless you deliberately co-locate keys (e.g. routing multiple tables into one topic, which Debezium documents as a supported pattern via topic routing). A "customer moved address and then opened an account" sequence across two tables is two streams with no shared order.
- **Tables without a usable key break the model.** Debezium's MySQL documentation for its binlog-metadata mode is explicit: a table must have a primary key or a `UNIQUE` index whose columns are all `NOT NULL` (a nullable `UNIQUE` index alone does not satisfy the requirement), or you must configure `message.key.columns`, or disable the mode; the connector "stops with an error that identifies the table" if the key is unusable, and the first `TABLE_MAP` after a snapshot or DDL must select the same key columns. That error is a *gift*: it is the loud failure, and it exists because the alternative — a null key — is a silent one (Debezium 3.8 MySQL connector docs, checked 19 Dec 2026).

### 3.4 "Exactly-once", and the idempotence you actually get

Print it once and remember it: **CDC gives you a reproducible stream of row states; exactly-once is a property of the whole pipeline, not of the connector.** Debezium's 3.8 documentation ships sink connectors as a separate, newer area of the product (the 3.8 release notes describe the new sink framework becoming the default, checked 19 Dec 2026); the sibling guide's §6.3 correctly puts Kafka Connect idempotent producers and transactional sinks in the critical-configuration list because that is where the guarantee is made. The practical position:

- A change event is (by design) an **idempotent apply** for a key: `INSERT`/`UPDATE` carry the after-image, `DELETE` carries the key and (with tombstones, §3.6) the deletion is explicit. Applying the same event twice to a keyed target yields the same row.
- Idempotence therefore **moves the correctness burden to the target**: the target must apply by key (`MERGE`/upsert, or a compaction-based append), must be able to receive an out-of-order older event without regressing state (i.e. it needs the event's log position or LSN to reject stale applies), and must tolerate duplicates during any replay.
- Where the target is an append-only lakehouse table, the merge semantics and time travel in [data/paimon_iceberg_delta_comparison.md](data/paimon_iceberg_delta_comparison.md) are the actual correctness mechanism; where it is a stream processor, [event_stream_processing_guide.md](event_stream_processing_guide.md) owns the delivery discipline.

A product that promises exactly-once end-to-end is making a claim about its *sink* path. The 700-connector argument is exactly how a product can hold exactly-once on its own managed sink and at-least-once on the 699 connectors underneath it.

### 3.5 DDL and schema evolution

See §9 for the full treatment. The mechanism-level summary for comparison:

- Some sources put DDL in the log (MySQL, SQL Server change tables carry column metadata, Db2 change tables mirror structure) and some do not (PostgreSQL logical decoding).
- Products that parse DDL maintain a **schema history** (Debezium writes a schema history topic containing DDL statements and their log positions; the Db2 connector does the equivalent in its schema history topic) and use it to rebuild the table structure at a given position on restart.
- That reconstruction is position-sensitive: Debezium's MySQL docs warn that "if a connector offset is manually seeded or rewound to a position that predates the available history, the connector cannot safely decode rows across intervening schema changes", and that the history must contain the DDL required to reconstruct the schema at the starting position (checked 19 Dec 2026). Rewinding an offset without considering schema history is a data-corruption operation, not a bug-fix.

### 3.6 Deletes and tombstones

The delete is log-based CDC's signature capability — and it is the one that most often arrives at the target as a surprise. Comparison axes:

- Does the product emit a delete event with the full before-image, a key-only delete, or a tombstone (a null-value record that triggers log compaction)? Debezium DELETE events produce tombstones to compact the topic and propagate the deletion to sinks, and the sibling guide's §6.3 lists this among its critical configuration points — treat the sibling guide as authoritative for the Kafka mechanics.
- Does the target *honour* it? A warehouse sink that ignores null-value tombstones will keep deleted rows forever; a lakehouse append table will show them as present until a merge or a deletion vector runs. This is a product-configuration answer and a downstream-modelling answer, and the second one is usually where the "deleted customer still appears in the report" incident originates.
- Does the source make deletes legible at all? Debezium's PostgreSQL connector requires an appropriate `REPLICA IDENTITY` for `UPDATE`/`DELETE` to carry before-values — the setting "controls what (if any) information is available for the previous values of the table columns involved" (Debezium 3.8 PostgreSQL connector docs, checked 19 Dec 2026). Without it, a delete can be applied by key but a change to a *key* column (a documented "primary key updates" edge case in the same docs) cannot be applied safely.

### 3.7 Backfill and resnapshot

Every product needs a way to re-read a table after the data has drifted — a lost position, a broken transform, a target rebuild. Compare:

- **Ad hoc / blocking**: take a snapshot now; streaming pauses (Debezium documents both an ad hoc snapshot mechanism and blocking snapshots which "behave just like an initial snapshot, except that you can trigger it at run time", stopping streaming during the copy — checked 19 Dec 2026).
- **Incremental / chunked**: capture in chunks with watermarks so streaming continues; Debezium's incremental snapshot is this pattern, and 3.8 adds chunk-based parallel snapshots documented as accelerating initial snapshots with better workload balance and "snapshot resilience" (checked 19 Dec 2026).
- **Target-side recompute**: re-read the source with a query rather than CDC (which is the batch option, §13).

The operational question is not "does it support resnapshot" but "what does a resnapshot do to the source at 09:00 on a quarter-end morning". A chunked snapshot with configurable chunk size is a load-management feature; a blocking snapshot is a maintenance-window feature. Vendors do not usually distinguish them in the marketing material.

### 3.8 In-progress transactions and isolation-level effects

Two verified behaviours to compare, both from Debezium 3.8's PostgreSQL connector (checked 19 Dec 2026):

1. **Publication timing.** Logical decoding publishes changes "during commit — and not post commit", so consumers can observe (a) uncommitted changes if the primary dies before replication completes, and (b) rows not yet readable by a transaction (read-after-write inconsistency). Any product claiming "transactional consistency" must be assessed against this: it is a property of PostgreSQL's decoding, not of the connector.
2. **Snapshot isolation.** The connector's snapshot isolation property offers serializable, repeatable-read (the default behaviour: "a repeatable read isolation level, blocking concurrent DDL changes on the tables, and locking the database to index creation"), and read-committed ("the least restrictive level of isolation" in PostgreSQL, where Read Uncommitted is identical to Read Committed). The docs state the trade honestly: read-committed "sacrifices some consistency for initial and ad hoc blocking snapshots, but provides better database performance for other users during the snapshot", and duplicates "can appear twice; first, as part of the initial snapshot, and then again in the streaming phase".

This is the clearest example of the guide's argument: the isolation setting during a snapshot is a **decision about who pays** — the live application (locks, DDL blocked) or the data quality (duplicates, weaker consistency). It is not a feature.

### 3.9 DBMS coverage

Coverage claims should be read at three levels, and most vendor pages only print the first:

1. **Listed** — the connector exists in the catalogue. Verified example: Debezium 3.8 lists 16 source connectors, of which six are **incubating** — "released for preview purposes and subject to changes that may not always be backward compatible" (Debezium 3.8 connector index, checked 19 Dec 2026).
2. **Mechanically supported** — the platform and version constraints are stated. Verified example: Debezium's Db2 connector "has been tested with Db2 for Linux" and expects to work on other platforms including Windows, invites feedback; Db2 for z/OS is **incubating**, and cannot be used with z/OS versions that use 6-byte LSNs (checked 19 Dec 2026).
3. **Commercially available to you** — the connector is not gated to a tier you are not buying. Verified example: Fivetran gates its Oracle, Oracle EBS, Oracle RAC, Oracle RDS, SAP ERP on HANA, SAP OData, Db2 for z/OS and Db2 for LUW connectors to Enterprise and Business Critical plans (Fivetran Plans and Billing docs, checked 19 Dec 2026).

A responsible comparison therefore prints all three columns. The head-to-head in §7 does.

### 3.10 Lag measurement

The last axis, and the one that decides whether any of the above is detectable. What you can actually measure:

- **Source-side backlog.** For PostgreSQL, WAL retained by a slot (and whether it is approaching `max_slot_wal_keep_size`); for MySQL, the oldest binlog file still retained vs the reader's current position; for Oracle, the oldest archived log required. These are DBA-side measures, and they are the ones that prevent disk incidents.
- **Connector-side throughput and position.** Debezium exposes snapshot and streaming metrics per connector (its documentation has "Snapshot metrics", "Streaming metrics", "Schema history metrics" sections per connector, plus a common monitoring page for metrics each connector exposes — checked 19 Dec 2026).
- **Consumer-side lag.** Owned by the bus guide ([kafka_alternatives_guide.md](kafka_alternatives_guide.md)).
- **Business-side freshness.** The only one that matters to the reporting cut-off in §14: when was this row's state in the target last known to be current?

The alert nobody reads is almost always the connector's own lag metric, because it is expressed in a unit (offsets, LSNs, bytes) that the person paged does not connect to a business deadline. §8.5 and §14 make that concrete.

---
## 4. The Open-Source Solutions

### 4.1 Debezium

**What it is, verified.** Debezium is the reference open-source CDC engine, licensed **Apache License 2.0** (the repository's `LICENSE.txt` and README state it; the ANTLR grammars inside `debezium-ddl-parser` are MIT) — repository checked 19 Dec 2026. The current stable documentation series during this pass was **3.8, dated 17 December 2026**; 3.7 and 3.6 were also marked stable (documentation index, checked 19 Dec 2026).

**The connector model.** One connector per DBMS family, each producing a common change-event envelope (`before`, `after`, `source`, `op`, timestamp) so downstream consumers do not care where the change came from. In the 3.8 source connector index there are **16 connectors**: MongoDB, MariaDB, MySQL, PostgreSQL, SQL Server, Oracle, Db2, Cassandra, CockroachDB, Vitess (incubating), Spanner (incubating), Informix (incubating), YashanDB (incubating), Ingres (incubating), Milvus (incubating), SQLite (incubating). Six of sixteen are incubating, and the index defines incubating as "released for preview purposes and subject to changes that may not always be backward compatible" (checked 19 Dec 2026). **Sixteen is the number; a vendor's 700 is a different kind of number.**

**Three runtimes, which is the real architectural choice:**

| Runtime | What it is | What it assumes | Verified detail |
|:---|:---|:---|:---|
| Kafka Connect | The common deployment: source connectors in a Kafka Connect cluster writing to Kafka topics | You have Kafka (or a Connect-compatible bus) and someone to run Connect, its offsets topic, and its rebalance behaviour | Debezium architecture docs, checked 19 Dec 2026 |
| Debezium Server | "A configurable, ready-to-use application that streams change events from a source database to a variety of messaging infrastructures" — Kinesis, Google Cloud Pub/Sub, Apache Pulsar | You do **not** have Kafka, and you accept the product's own set of supported sinks | Same, §"Debezium Server" |
| Debezium Engine | The connectors as a library "embedded into your custom Java applications", useful "without the needed for deploying complete Kafka and Kafka Connect clusters" | You are writing and operating the Java process | Same, §"Debezium Engine" |

This is the most under-rated decision in the Debezium conversation. The connectors are the same; the **bet** is different in each runtime: Kafka Connect's offsets store is not the Server's position store, and the Engine's is whatever you wrote. Debezium also ships **sink connectors** (JDBC, MongoDB, and a new Elasticsearch sink in 3.8 — documentation index, checked 19 Dec 2026), which is how the project reaches targets without an external consumer.

**Snapshot modes.** Debezium's `snapshot.mode` enum (`always`, `initial`, `initial_only`, `no_data`, `when_needed`, `configuration_based`, `custom`) plus ad hoc snapshots, blocking snapshots, incremental snapshots with watermarks, and 3.8's chunk-based parallel snapshots are tabulated in §3.1 — that is this guide's primary evidence that "snapshot" is a set of operational trade-offs rather than a feature.

**Schema history.** Debezium maintains a **database schema history topic** in which it records DDL statements and the log position at which each appeared, so that on restart it can rebuild the table structure that existed at the connector's starting position. On MySQL the docs spell out the consequence: "if a connector offset is manually seeded or rewound to a position that predates the available history, the connector cannot safely decode rows across intervening schema changes" (Debezium 3.8 MySQL connector docs, checked 19 Dec 2026). On Db2 the schema history topic stores schema snapshots keyed to the LSN of schema-changing operations (Debezium 3.8 Db2 connector docs, checked 19 Dec 2026).

**What Debezium assumes about the source.** Each connector carries a list of assumptions, and they are the honest part of the documentation:

- PostgreSQL: DDL is not decoded (it cannot report DDL change events); logical decoding publishes at commit, not after; `REPLICA IDENTITY` determines whether before-values are available; a `SELECT` grant plus a replication role are needed; **a replication slot must not be shared between connectors** — "if you permit multiple connectors to capture from a replication slot, you risk data loss, because a replication slot can emit each change only once… the other connectors never receive those events… PostgreSQL provides no warnings when this misconfiguration occurs, making the data loss silent and difficult to detect" (checked 19 Dec 2026).
- MySQL: tested against logical topologies; DDL is in the binlog and parsed; key requirements are enforced at runtime and the connector stops with an error identifying the table if the key is unusable (checked 19 Dec 2026).
- Db2: it reads **change-data tables** maintained by the Db2 capture agent, tested with Db2 for Linux, z/OS **incubating** and unavailable where 6-byte LSNs are in use, and schema updates in the change table need a privileged DBA (checked 19 Dec 2026).

**Verdict for a selection meeting.** Debezium is the product that most transparently exposes *what its bet is*, because its documentation prints the failure modes. That transparency is a virtue for an architect and a cost for a team that wanted a checkbox. Its strongest ground is MySQL and PostgreSQL (WAL-decoded) with Kafka already in the estate; its weakest ground is any source that needs a vendor capture agent (Db2), a very old or very locked-down DBMS, or a support contract — which is what §5 and §6 exist for.

### 4.2 Maxwell

**What it is, verified.** `zendesk/maxwell` on GitHub: "Maxwell's daemon, a CDC engine for mysql + various streaming services" — the repository description, 4.3k stars, ~4.0k commits, 515 watching (checked 19 Dec 2026). It is a MySQL-only CDC daemon that emits JSON, e.g. a `{"database","table","type","ts","data","old"}` record per change.

**What it assumes.** A MySQL/MariaDB source with the binary log enabled, and a consumer on the other end (Kafka being the canonical one in its documentation). Its bet is narrower than Debezium's in every dimension: one DBMS, but simpler operations — a daemon rather than a Connect cluster. For a MySQL-centric estate that does not want Kafka Connect, it is a rational choice, and for anything else it is not applicable. I did **not** read the repository licence file during this pass (see §16).

### 4.3 Canal

**What it is, verified.** `alibaba/canal` on GitHub: described as "阿里巴巴 MySQL binlog 增量订阅&消费组件" — Alibaba's MySQL binlog incremental subscription and consumption component — Java 94.7%, latest commit dated 10 December 2026, 1,743 commits, 232 contributors (checked 19 Dec 2026). It is the Chinese-ecosystem answer to the same problem, and its adoption profile reflects that: it is where MySQL binlog CDC is done in a large part of the Chinese market, with its own client protocol rather than a Kafka-first one.

**What it assumes.** MySQL (and MariaDB) with row-based binlog; a canal server that pretends to be a replica, plus a client that consumes from it. The distinction worth noting for a comparison table is that Canal's position/HA story is a *server component* concern (the canal server maintains subscription state), which makes it more like a replication product than a library. I did **not** verify its licence or its supported-version matrix at source this pass (see §16).

### 4.4 Native logical replication

**What it is.** The DBMS's own mechanisms, used directly: PostgreSQL logical replication/decoding with an output plugin, MySQL binlog consumption as a fake replica, SQL Server's built-in CDC, Oracle LogMiner.

**The honest assessment, from primary docs.** Each of these is a *primitive*, not a solution:

- **SQL Server CDC uses SQL Server Agent**: "Change data capture utilizes the SQL Server Agent to log insertions, updates, and deletions occurring in a table… stored in change tables that mirror the column structure of the tracked source tables", with table-valued functions for consumers (Microsoft Learn, updated 20 Jul 2026, checked 19 Dec 2026). That means: if the Agent job stops, capture stops; retention is in the change tables; and the feature scope is SQL Server and Azure SQL Managed Instance, with Azure SQL Database having a separate CDC implementation. A team using native CDC has a *database feature* with database-owned failure modes — often the right answer, and it is worth saying that it is a legitimate one, not a toy.
- **Oracle LogMiner** "enables you to query online and archived redo log files through a SQL interface", configured with PL/SQL packages (Oracle Database 26 documentation, checked 19 Dec 2026). It is a query facility, not a pipeline: no offsets for your target, no snapshot-plus-stream handover, no schemas for consumers. And the docs themselves note that the `continuous_mine` option for `dbms_logmnr.start_logmnr` is **desupported from Oracle Database 19c (19.1)** — which is a reminder that "native" mechanisms have their own deprecation calendar.
- **PostgreSQL logical replication** gives you an initial table sync plus a replication slot; it does not decode DDL (per Debezium's PG docs above); its slot retention behaviour is the WAL-fill risk in §2.1.

**When native wins.** When the target is in the same DBMS family (a replica, a logical standby, a read-only copy), when you already own the operational runbook for that DBMS, or when the integration is a one-off migration with a human watching. Native is the benchmark every product above is measured against: anything a product cannot do better than built-in logical replication is not worth a licence.

---

## 5. The Commercial and Managed Solutions

The commercial segment shares a structural advantage and a structural cost. The advantage: they support the DBMSes that open source does not reach comfortably — Oracle in its less friendly configurations, Db2 on z/OS, IMS, VSAM, HP NonStop, and the mainframe-adjacent estates in §10 — and they provide position stores that survive the loss of your Kafka cluster. The cost: the position store is another database, the capture agent is another patched binary on the source, and the licence is per-processor or per-credit, so the bet is now partly financial.

### 5.1 Oracle GoldenGate

**Current status, verified.** Oracle's documentation home for the product is titled **Oracle GoldenGate 26ai**, with release notes for Release 26 alongside the 23-documentation tree (docs.oracle.com GoldenGate get-started page, checked 19 Dec 2026). The product page describes "a comprehensive platform for building real-time data fabrics… with a choice of a fully managed cloud service or on-premises deployment", and announces **GoldenGate Data Fabric** — a move from "real-time data movement and high availability" toward "building, governing, operating, and consuming real-time data products" (oracle.com/integration/goldengate, checked 19 Dec 2026). The family is broader than the name suggests: **GoldenGate for Distributed Applications and Analytics**, **GoldenGate for HP NonStop (Guardian)**, **GoldenGate Veridata**, **EM Plug-In**, **Management Pack** — all linked from the same documentation page.

**The mechanism that matters.** GoldenGate's position store is its own: extraction writes **trail files**, which the documentation treats as a first-class managed object ("Manage Trails" is a section of the product's own getting-started path, alongside "Extract Data", "Instantiate Initial Load Extract", "Distribute Trail Data", "Replicate Data" — verified from the documentation index, checked 19 Dec 2026). That is both the source of its resilience (no external bus required, multi-hop chains possible) and the source of its operational cost (you are now sizing, monitoring, purging and backing up trail files). On the source, Oracle's own LogMiner documentation includes a section titled "How to Configure Supplemental Logging for Oracle GoldenGate", and notes that from **Oracle Database 21c, the database provides support for enabling logical replication and supplemental logging of individual tables** (checked 19 Dec 2026) — i.e. the "what does the agent do to the log" answer is: it requires you to add information to the log.

**Where it is genuinely strong.** Oracle-to-Oracle and Oracle-to-heterogeneous replication (a very old and heavily engineered path), zero-downtime database migration and upgrades, and heterogeneous replication with transformations and verification (Veridata) in the same family. Where it is weakest in comparison terms: the operational surface — trails, extracts, replicats, supplemental logging, and a per-processor licence model that makes a large estate a procurement event.

### 5.2 Qlik Replicate

**Current status, verified.** Qlik Replicate is presented on Qlik's own site as "Universal Data Replication Software" for "replication, ingestion and streaming across a wide variety of heterogeneous databases, data warehouses, and big data platforms", positioned as CDC "to maintain true real-time analytics with less overhead", with "automatically generate target schemas based on source metadata" among its advertised capabilities (qlik.com Replicate page, checked 19 Dec 2026). The same page states Qlik was recognised as a Leader in the **2026 Gartner Magic Quadrant for Data Integration Tools for the 11th consecutive year**, with Qlik and Talend both shown in the Leader quadrant. That is a vendor's own claim about a third-party report; treat it as an indicator of completeness of the suite rather than a technical fact (recorded in §15 as vendor-reported).

**The mechanism.** Replicate's model is a replication task with an endpoint pair, a GUI for configuration, and auto-derived target schemas — i.e. it is closer to a *replication* product than to a connector library. For the comparison that is important: its natural strength is many heterogeneous endpoints with transformations, and its natural cost is that the tool is an application you install and manage (server, repository, endpoints), not a Kafka Connect plugin.

**Where it is genuinely strong.** Heterogeneous enterprise replication with a low-code surface, including mainframe/legacy DBMS endpoints (subject to the endpoint matrix, which I did not retrieve in this pass — see §16). Not the natural choice if your destination is "Kafka, and I have engineers who want JSON".

### 5.3 Striim

**Current status, verified.** Striim positions itself as "the complete Change Data Capture and Streaming platform", with two deployment shapes documented on its own site: **Striim Cloud**, "fully managed, SaaS available on AWS, Azure, and Google Cloud", and **Striim Platform**, "self-managed, available on-premise or in AWS, Azure, and Google Cloud marketplaces" (striim.com, checked 19 Dec 2026).

**The mechanism and the differentiator.** Striim's heritage is stream processing with CDC as a source, rather than CDC as the whole product: its marketing is about unifying data across databases, applications and clouds in real time, with in-flight processing and delivery to warehouses. If you need to *transform* in flight, it competes with event_stream_processing_guide.md's territory and probably should not be chosen for that alone; if you want CDC and processing and targets in one operational contract, it is a coherent proposition. Position store, snapshot handover and pricing are **not** published in a form I could retrieve at source this pass (see §16).

### 5.4 HVR, now Fivetran HVR

**Current status, verified, and this one is worth reading twice.** Fivetran's own documentation says: "HVR (High-Volume Replicator) is a self-hosted version of Fivetran, offering enterprise-level replication solutions for databases and file systems" — and the documentation set is **HVR 6**, with an HVR 5 upgrade path, install/upgrade guides, a hub repository requirement, CLI and REST API references, and an explicit "Supported Platforms" and "Capabilities by location type" matrix (fivetran.com/docs/hvr, checked 19 Dec 2026). The marketing/product URL I tried (`fivetran.com/products/hvr`) returned 404 on the same date; the documentation is the live artefact.

**What that means for a comparison.** HVR is the *self-hosted* member of a cloud vendor's family, and its architecture shows it: a replication topology of locations, a **hub repository database** (a supported DBMS that stores the replication catalogue and state, per the HVR 6 requirements docs), and a rich per-location capabilities matrix. So the position store is a database you supply, the schema-mapping capability is a matrix you read rather than a checkbox, and the product bets on heterogeneous replication including file systems (§10 is where that matters). I deliberately do **not** state an acquisition date here: the task in front of you is the product as it stands, and the vendor's documentation — "HVR is a self-hosted version of Fivetran" — is the claim that matters operationally. (See §15 for why dates were not relied upon.)

### 5.5 AWS DMS, and the zero-ETL direction

**Current status, verified.** AWS Database Migration Service is documented as the managed migration and replication service, with ongoing replication tasks ("Creating tasks for ongoing replication using AWS DMS" is a chapter of the user guide, checked 19 Dec 2026) and **AWS DMS Serverless**, where the selected maximum DCU "sets the maximum capacity AWS DMS Serverless can use and also sets the price you are willing to spend per hour" (aws.amazon.com/dms/pricing, checked 19 Dec 2026). Pricing is therefore per replication instance/DCU-hour plus storage and transfer, not per row and not per CPU socket.

**The zero-ETL direction, described precisely.** AWS's "Zero-ETL" material I could retrieve covers **Amazon Aurora MySQL integration with Amazon Redshift** (page title: "Zero-ETL Integration – Amazon Aurora with Amazon Redshift", checked 19 Dec 2026). That matters for an architecture decision because it is a *different category* of bet: zero-ETL keeps the source log as the truth but removes the pipeline you operate, in exchange for locking source and target into one vendor and one product pair. It is not a general-purpose CDC tool and should not be compared as one; it is the right answer to a narrower question ("my sources are Aurora and my warehouse is Redshift") and no answer to §10's question.

**Where DMS is genuinely strong.** Heterogeneous database migrations that include a CDC tail (migrate-then-replicate, then cut over), and AWS-native estates where the per-instance-hour model is tractable. Where it is weakest: it is a migration product that also does replication; teams that need fine-grained per-table schema evolution control often end up fighting its model. Its snapshot/schema-evolution behaviour was not verified to Debezium-level detail in this pass (see §16).

### 5.6 IBM Data Replication (documentation set: InfoSphere Data Replication)

**Current status, verified — and the naming needs care.** IBM's product page is **IBM Data Replication**, and it now includes **IBM Data Replication AI Edition** — "a consistent interface" over "supported pipelines", an "integrated AI assistant", and "containerized deployment options for selected PostgreSQL and Db2 LUW replication engines" (ibm.com/products/data-replication, checked 19 Dec 2026). Meanwhile the documentation set I retrieved is still titled **InfoSphere Data Replication 11.4.0**, whose landing topics are "Change data capture (CDC) Replication" and "Q Replication and SQL Replication" (ibm.com/docs/en/idr/11.4.0, checked 19 Dec 2026). So: the **marketing name changed; the documentation namespace has not**. Anyone grepping for "InfoSphere CDC" will find the right documentation and the wrong product name; anyone budgeting for "IBM Data Replication" will be quoted for the current edition. The same page states IBM was named a Leader in the **2026 Gartner Magic Quadrant for Data Integration Tools for the 21st consecutive year** and a Leader in the **2026 IDC MarketScape for Worldwide Data Integration Software Platforms** (vendor-reported, checked 19 Dec 2026).

**The mechanism that makes it different.** IBM's replication family is not a single log-to-Kafka pipeline: the documentation's landing page separates **CDC Replication** from **Q Replication and SQL Replication** (ibm.com/docs/en/idr/11.4.0, checked 19 Dec 2026). Q Replication is a queue-based replication path rather than a change-stream one, which is a genuinely different architectural bet: on an IBM estate you may be able to replicate through a queued path rather than a log stream, inheriting different durability and ordering semantics. **I did not verify Q Replication's transport or its delivery guarantees at source during this pass** (§16), so treat that as a line of enquiry to pursue with IBM rather than as a specification. The point for a comparison table is the shape: this is exactly the kind of distinction a connector-count comparison erases.

**Where it is genuinely strong.** Db2 for z/OS and LUW, and IBM-ecosystem estates, and — per the AI Edition note — containerised deployment for selected PostgreSQL and Db2 LUW engines. This is one of the two credible answers for §10 together with the mainframe-specific vendors.

### 5.7 Managed Debezium

Debezium is Apache-licensed software, so any platform vendor may package it as a managed service, and several do. **I did not verify current managed-Debezium packaging, tiering, SLAs or pricing at source during this pass**, and I therefore make no claims about it here. The architectural point stands regardless: a managed Debezium service changes *who runs Kafka Connect*; it does not change the connector's bet on the log, on snapshot handover, or on DDL — those remain the connector's documented behaviours in §3 and §4.1. See §16.

---

## 6. The SaaS and ELT-Side Solutions

The ELT-side market sells a different product: not "a CDC connector" but "a managed data movement platform with many connectors", where CDC is one sync mode among several and the pricing model is the product. This is where the connector-count argument comes from, and where the honest cost analysis belongs.

### 6.1 Fivetran

**The pricing model, verified.** Fivetran charges by **Monthly Active Rows (MAR)**, defined in its documentation as "the number of distinct rows synced from the source system to your destination system in a given calendar month", determined "by tracking distinct primary keys", with a synthetic hashed primary key created where none exists; inserts, updates **and deletes** are charged; "we only count a row once per month, even if it syncs multiple times" (fivetran.com/docs/usage-based-pricing, checked 19 Dec 2026). Critically for cost modelling: "these keys are counted separately for each account, destination, connection, table, activation, and activation sync" — **the same row delivered to two destinations is two MAR**, and the same row delivered to two tables after a fan-out is counted per table. A **$5 base charge** applies "to all standard connections that have a monthly usage between 1 MAR and 1M MAR" (Fivetran pricing page, checked 19 Dec 2026), and the per-MAR rate declines as usage increases (per the same page).

**Plans, verified.** Free: Standard features up to **500,000 connector MAR**, **3,500 activation MAR**, **5,000 monthly model runs**. Standard: unlimited users, **15-minute syncs**, **700+ fully managed connectors**, **200+ managed activation destinations**. Enterprise: **1-minute syncs**, **enterprise database connectors**, VPN, SCIM, hybrid deployment. Business Critical: customer-managed keys, private networking, and (per the vendor) PCI DSS Level 1 (fivetran.com/pricing and fivetran.com/docs/usage-based-pricing/billing-and-plans, checked 19 Dec 2026).

**The gate that matters for this guide, verified.** Enterprise database connectors are available **only on Enterprise and Business Critical**, and the list includes **Oracle, Oracle EBS, Oracle RAC, Oracle RDS, SAP ERP on HANA, SAP OData, Db2 for z/OS (Beta), Db2 for LUW (Beta)** (billing-and-plans doc, checked 19 Dec 2026). So on the DBMSes that most interest a bank, Fivetran is: (a) a higher-tier purchase, and (b) for Db2, a beta-level product. That is not a criticism of the product — it is the difference between a catalogue count and a mechanism.

**The HVR relationship** is §5.4: Fivetran's own documentation describes HVR as "a self-hosted version of Fivetran".

### 6.2 Airbyte

**Verified.** Airbyte's pricing page advertises **700+ connectors** across all tiers and explicitly separates two pricing models: **Standard and Plus** are volume-based ("pay-per-use… for smaller teams with predictable data volumes"), while **Pro and Enterprise Flex** are "capacity-based… built on Data Workers, the dedicated compute units that power your pipelines" — "you scale by adding capacity, not by worrying about volume spikes" (airbyte.com/pricing, checked 19 Dec 2026). Max sync frequency by tier: **1 hr (Standard), 15 min (Plus), 5 min (Pro and Enterprise Flex)**; CDC is listed as a capability. Enterprise Connectors are an add-on on Standard/Plus.

**What the pricing model says about the bet.** Airbyte's own pitch — "you shouldn't pay more just because your data volume spikes" — is a direct attack on the row-volume model. Capacity-based pricing converts a variable cost into a fixed one, which is good for budgeting and bad for a small estate (you pay for the worker even when the log is idle). Volume-based pricing is the reverse. Neither is "correct"; an architect should be able to say which shape their estate's spend curve takes.

### 6.3 Estuary

**Verified, with published numbers.** Estuary publishes **$0.50/GB** plus **$100/month per connector instance ($50 after your sixth)** on its Cloud pay-as-you-go plan, with a **Developer** tier free up to **10 GB/month and 2 connectors**, and an Enterprise tier with custom pricing, BYOC deployment and SSO/SOC 2 (estuary.dev/pricing, "Last updated October 13, 2026", checked 19 Dec 2026). It advertises **200+ connectors**, "exactly-once delivery and automatic schema evolution", and real-time or batch capture. Its own comparison page argues that MAR pricing "can be hard to predict" because "your costs depend on how many rows change", while GB-plus-per-connector "scales with data volume and are easy to estimate upfront" (estuary.dev/pricing, checked 19 Dec 2026).

**The honest reading of that comparison.** Both claims are true and both are self-serving. GB pricing charges you for **width** and for **delivery fan-out in bytes**, and is blind to how many times you re-read the same unchanged row; MAR pricing charges you for **distinct rows touched** and for every destination, and is blind to row width. If your estate is one narrow, high-churn table to one destination, MAR is cheap and GB is cheap. If it is a 300-column customer master replicated to three destinations, GB pricing makes the width visible and MAR pricing makes the fan-out visible. **Neither model is width-neutral in practice, and neither is fan-out-neutral.** Run both calculators against a schema export before the procurement meeting.

### 6.4 Managed connectors, generally

The pattern across §6 is consistent enough to name: **the SaaS layer sells you the elimination of Kafka, Kafka Connect and the off-hours rota, and prices it on a usage metric whose shape favours a different estate than yours.** The measurements that matter when comparing quotes are the same ones §3 named: MAR for the tables that churn, GB for the tables that are wide, connector-instance counts for the tables that are many, and — above all — the tier at which the connector for your actual DBMS stops being a feature and starts being an upsell.

---

## 7. The Head-to-Head

### 7.1 On the deciding axes of §3

Cells marked "—" are things I could not verify at source this pass and must be confirmed with the vendor; they are also tabulated in §16. "Position store" names where the connector writes its resume point. "Strongest DBMS" is the DBMS where I can, on the verified evidence above, say the product is a serious first choice — not the only DBMS it supports.

| Solution | Position store | Snapshot handover | DDL behaviour | Deletes | Strongest DBMS | Principal weakness |
|:---|:---|:---|:---|:---|:---|:---|
| **Debezium** (Kafka Connect) | Kafka Connect offsets topic | `snapshot.mode` enum; incremental (chunked) + parallel chunk snapshots; new snapshot on mid-snapshot failure unless incremental | MySQL/Db2: DDL parsed into schema history topic. PostgreSQL: **not decoded at all** | Full before/after images subject to `REPLICA IDENTITY`; tombstones | MySQL, PostgreSQL | No support contract; operator must own offsets, slots and schema history |
| **Debezium** (Server) | Product-managed store; sink-specific | Same connectors | Same | Same | MySQL on Kinesis / Pub/Sub / Pulsar | Fewer sinks than Kafka Connect; less documented operational surface |
| **Maxwell** | — (MySQL-side daemon state; verify) | Initial load supported; verify resnapshot path | Reads binlog DDL; verify handling | Emits `old` values in JSON | MySQL only | One DBMS; no evidence of the schema-history machinery of Debezium |
| **Canal** | Canal server-side subscription state | Verify | Verify | Verify | MySQL (Chinese ecosystem) | Documentation in Chinese-primary; less Western operational material |
| **Native logical replication / built-in CDC** | Per-DBMS: replication slot; SQL Server change tables (Agent-owned); binlog position | None (primitives only) — you build the handover | Oracle: per-table supplemental logging from 21c. PostgreSQL: none. SQL Server: change-table metadata | Yes, but you build the consumer | Same-DBMS targets; simple one-way replication | You own offsets, retries, schema drift, lag metering |
| **Oracle GoldenGate 26ai** | GoldenGate **trail files** | Extract initial load + replicat; verified product workflow | Oracle-side; supplemental logging required | Yes | Oracle (all-to-all), heterogeneous Oracle estates | Per-processor cost; trails are another system to run; Oracle-centric operation |
| **Qlik Replicate** | Replicate task state in its own repository | Task initial load + CDC | Target schemas auto-generated from source metadata | Yes | Heterogeneous enterprise estate, mainframe endpoints | Application to install and manage; endpoint matrix must be read carefully |
| **Striim** | — | — | — | Yes | CDC + in-flight processing to cloud DW | Pricing and internals not public; competes with your stream processor |
| **Fivetran HVR** | **Hub repository database** (a supported DBMS you supply) | Location-based replication topology | Matrix per location; capabilities listed per location type | Yes | Heterogeneous DBMS **and file systems**, self-hosted | You run it; repository sizing/backup is yours; self-hosted pricing not published |
| **AWS DMS / Serverless** | DMS task state (managed) | Full load + CDC task; DMS Serverless scales on DCU | Verify per-source DDL handling | Yes | AWS-native migration with CDC tail | Migration-shaped; per-DCU-hour; not a heterogeneous schema-evolution engine |
| **IBM Data Replication** | Product repository; **CDC Replication** and **Q Replication / SQL Replication** are separate documented paths | CDC Replication initial load; verify modes | — | Yes | Db2 z/OS and LUW, IBM-ecosystem estates | Naming/documentation discontinuity; portfolio complexity; enterprise licence |
| **Fivetran** | Managed (internal) | Managed initial sync + CDC | Managed; schema drift is a support conversation | Yes (MAR-charged) | SaaS sources at scale; Oracle/Db2 **only** on Enterprise+ (Db2 Beta) | Enterprise tier required for the DBMSes that matter; MAR fan-out counting |
| **Airbyte** | Managed; capacity-based on Pro | Managed | Managed | Yes | Long tail of 700+ connectors | Max sync frequency 1 hr on Standard; CDC depth varies by connector |
| **Estuary** | Managed (BYOC on Enterprise) | Managed | Managed; advertises automatic schema evolution | Yes | Teams wanting published GB pricing | Newer platform; GB pricing penalises wide schemas |

### 7.2 The same comparison without the marketing axis

Three statements I am prepared to defend after this pass:

1. **If the source is MySQL or PostgreSQL and Kafka is already in the estate, Debezium is the baseline and the burden of proof is on the alternative.** Everything else must beat it on operations (someone to call), on breadth (the 16th source), or on schema machinery (a vendor's history that is not a Kafka topic).
2. **If the source is Db2 on z/OS, the open-source answer is an incubating feature of the Db2 connector with a documented 6-byte-LSN exclusion, and the real shortlist is §10's.** That is the single most consequential asymmetry in this entire market, and it is invisible in every connector-count comparison.
3. **If the destination is a warehouse and the team is small, the ELT-side products are the rational default and the whole §3 analysis becomes a due-diligence checklist rather than a design exercise.** The reason to read §3 anyway is that when the connector misbehaves, the questions in §8 are the same, and the person answering them will be the same person.

---
## 8. Failure and Operations

The product comparison in §7 is what gets bought. This section is what gets lived. The organising question for every subsection below is the same: **when something stops, what does the estate see, who is paged, and can the hole be closed without a second incident?**

### 8.1 What happens when the connector stops

There are four distinguishable "stops", and conflating them is the most common operational mistake:

1. **The connector process stops, the position is intact.** On restart it resumes. The docs are reassuring here: for Debezium on PostgreSQL, "if the connector is gracefully stopped, the database can continue to be used. Any changes are recorded in the PostgreSQL WAL. When the connector restarts, it resumes streaming changes where it left off" (Debezium 3.8 PostgreSQL connector docs, checked 19 Dec 2026). **The cost of this stop is lag, and the schedule risk is whether lag is recovered before the next consumer deadline.**
2. **The connector dies during an initial snapshot.** This is the nasty one. Debezium's documentation: if it fails, is rebalanced, or stops after Step 1 begins and before Step 5 completes, "upon restart the connector begins a new snapshot" (checked 19 Dec 2026). A busy source can make a large snapshot unfinishable in one attempt, and the connector will try again, and again — each attempt loading the source. Only the incremental/chunked snapshot path (§3.1) avoids this pattern.
3. **The position is stale past retention.** Now the source cannot serve the interval. Depending on configuration the product either refuses (loud) or re-snapshots (`when_needed`, `always`, or an operator action). The refusal is the good outcome. The re-snapshot is a second load event on the source, hours or days after the first one, usually during business hours because that is when someone noticed.
4. **The position is intact but the schema history is not.** Debezium's MySQL docs are explicit that an offset rewound to a position predating the available history means the connector "cannot safely decode rows across intervening schema changes" (checked 19 Dec 2026). This is the stop that looks like a config fix and behaves like corruption.

Then there are the **DBMS-specific stops that are not connector stops at all**:

- **SQL Server**: CDC is driven by **SQL Server Agent** jobs. If Agent is stopped (maintenance, a failed job, a patched instance), capture stops with no connector error — the connector is happily reading an empty change table (Microsoft Learn CDC overview, updated 20 Jul 2026, checked 19 Dec 2026). Your monitoring must include "Agent job ran", not "connector is green".
- **PostgreSQL**: if the slot is dropped or invalidated (for example by exceeding `max_slot_wal_keep_size`, which exists precisely to stop a slot from filling `pg_wal`), the reader has no interval to read. The control that protects the DBA's disk is the same control that can invalidate your position.
- **Db2**: the capture agent is a database-side component; if it is not running or not authorised, the change tables stop growing. A "quiet" database and a "broken capture agent" look identical from the target.
- **Oracle**: supplemental logging is an enablement prerequisite (documented as "How to Configure Supplemental Logging for Oracle GoldenGate", Oracle Database 26 docs, checked 19 Dec 2026); if the setting is not in place for a table, the log does not carry what the reader needs, and the failure is at the table level, not the pipeline level.

### 8.2 Offset storage, replay window, and the DBA who owns the disk

The offset store is the piece of the architecture with no natural owner. In Kafka Connect it is a Kafka internal topic — owned by the platform team, invisible to the data team, and excluded from the "what if we lose Kafka" conversation until it happens. In GoldenGate it is trail files. In HVR it is a hub repository database. In DMS it is the service. In a Fivetran/Airbyte/Estuary deployment it is the vendor's problem. **The only wrong answer is "the developer's laptop", and it appears more often than the market would like.**

The retention conversation is where the bet is paid out in disk:

| Source | Retention control | Who feels it first | Verified? |
|:---|:---|:---|:---|
| PostgreSQL | Replication slot retains WAL; `max_slot_wal_keep_size` caps it; `wal_keep_size`/WAL archive as alternatives | The DBA, when `pg_wal` fills | Yes — PostgreSQL 19 docs §26.2 |
| MySQL | `binlog_expire_logs_seconds` (default 2592000 = 30 days); `binlog_expire_logs_auto_purge` `ON`; manual `PURGE BINARY LOGS` | The DBA, when the binlog directory grows; or the CDC team, when an outage exceeds the expiry | Yes — MySQL 8.4 Reference Manual §19.1.6.4 |
| SQL Server | CDC change-table retention configured with the capture instance; Agent job lifecycle | The DBA, when change tables and their indexes grow; the CDC team when Agent stops | Partially — Agent and change-table model verified; retention defaults not read |
| Oracle | Archived redo log destination and deletion policy; supplemental logging increases log volume | The DBA and the storage budget | Partially — LogMiner and supplemental logging verified; deletion policy not read |
| Db2 | Capture-agent change tables (pruning of obsolete CD tables is a documented concern for the Debezium Db2 connector: it documents enabling "the Db2 capture agent to prune obsolete data tables") | The Db2 DBA with elevated privileges — the same person who must alter change tables for DDL | Yes — Debezium 3.8 Db2 connector docs |

Three operational rules that follow, all of them the kind of thing a review should ask for:

1. **Retention must be a negotiated, written number with the DBA**, not "the default". If the answer is "we purge weekly", your acceptable outage is less than a week, and your runbook must say so.
2. **The DBA must have a release valve.** On PostgreSQL that is `max_slot_wal_keep_size` plus an alarm; on MySQL it is a binlog size alarm with a documented purge step. Without a valve the DBA's only option during an incident is to break your pipeline, and they will choose their own availability over yours.
3. **The lag alarm must be in the units of the valve.** "Consumer lag = 4 million offsets" is not actionable. "Slot retained WAL = 78% of `max_slot_wal_keep_size`" is.

### 8.3 Snapshot load on a live source

A snapshot is a query on a production database, in a transaction, held for the duration of the read. The product's isolation choice decides what the application feels (§3.8), and Debezium's own documentation is unusually honest about the trade (PostgreSQL connector docs, checked 19 Dec 2026):

- **repeatable read** (the historical default behaviour): "a repeatable read isolation level, blocking concurrent DDL changes on the tables, and locking the database to index creation" — the docs note that "users or administrators cannot perform certain operations, such as creating a table index, until the snapshot concludes".
- **read committed**: "the least restrictive level of isolation… sacrifices some consistency for initial and ad hoc blocking snapshots, but provides better database performance for other users during the snapshot", and "minor data inconsistencies can occur when a record is added during the initial snapshot, and the connector later recaptures the record after the streaming phase begins".

That is a complete statement of the cost of a snapshot: either the DBAs' DDL is blocked and index creation waits, or the data has a duplicate window. The mitigations are chunking (incremental snapshots with watermarks) and parallelism (3.8's chunk-based parallel snapshots, documented as distributing "smaller units of work across multiple threads" and improving "workload balance and snapshot resilience"). The mitigation that is *not* a mitigation is "run it at 02:00" — that is a scheduling decision, and for a global bank with intraday obligations there may not be a quiet hour.

**The operational question to ask a vendor, in writing:** "Show me the documentation of what your initial snapshot does to the source when a DBA tries to run DDL at the same time." The answer distinguishes a product with a locking model from a product with an apology.

### 8.4 Lag monitoring, and the alert nobody reads

Lag comes in four currencies, and the ones that get alerted on are the least useful:

| Currency | What it tells you | Who can act |
|:---|:---|:---|
| Source backlog (WAL bytes retained, binlog files retained, oldest archived log needed) | Will the DBA run out of disk / will the pipeline lose its window | DBA (they can cap, purge, alarm) |
| Connector throughput and position (snapshot/streaming metrics, schema history metrics) | Is the connector moving; did snapshot complete | Platform team |
| Consumer lag (offsets behind) | Is the bus keeping up | Bus team |
| **Business freshness** (age of the newest committed change in the target for a named entity) | Has the data the report needs arrived | The business owner + the person on call |

Only the last one can be alerted on in a way a business person understands, and almost no CDC deployment starts with it. The practical construction:

- Publish a **freshness watermark per critical table** (e.g. "newest `posting_ts` applied to `t_ledger` in the warehouse"), not a single global lag number.
- Alert at the **decision deadline** minus the remediation time, not at an arbitrary threshold. If the 09:00 cut-off needs 20 minutes to remediate, the alarm is 08:40 and it says *which* entity is stale and by how much.
- **Make the alert name the next action.** "Connector `dbz-prod-core` stopped reporting for 14 minutes; last committed LSN; runbook step 3 = check slot retained WAL" is an alert. "Lag high" is a reason to mute the channel.
- **Instrument the failure that is silent.** A shared PostgreSQL replication slot causes data loss with no PostgreSQL warning (verified warning in Debezium's PostgreSQL docs, §4.1); no metric derived from the connector will show it. The only detection is a reconciliation — a count or checksum per table — run on a schedule. That is the one control that catches the whole §1.3 failure class, and it is the control most programmes omit because it looks like the batch they were trying to leave.

### 8.5 The incident shapes, in order of how often they actually happen

1. **A DDL landed and a consumer failed.** The connector is fine; the downstream transform cannot parse the new column, or the target rejected the schema change. Detection is downstream, not in CDC. Fix needs a migration, not a restart. See §9.
2. **Someone stopped a connector and nobody noticed until reporting.** Detection depends on §8.4's freshness metric. This is the modal incident.
3. **The snapshot never finished.** Detection: snapshot metrics not progressing. Mitigation: chunking; and a rule that a snapshot over a size threshold is scheduled, not automated.
4. **Agent job stopped on SQL Server / capture agent stopped on Db2.** Detection must be source-side; the connector looks healthy. This is the incident that proves CDC monitoring is not one dashboard.
5. **Retention exceeded.** Detection: source-side backlog at 100% of the cap, or a "position no longer available" error. Fix: a resnapshot, i.e. incident 3, at the worst possible time.
6. **Silent hole** (shared slot; a filter misconfigured to exclude a table; a table added to the database but not to the connector's include list; a consumer skipping a poison message). Detection: only reconciliation. Fix: backfill from an extract; and a governance change so the next added table is not missed. **This is the failure that matters**, and it is the reason §14 asks what a bank's control function would say on the morning after.

### 8.6 The runbook, in nine lines

1. Which connectors, which tables, which offsets, where they are stored, who may read them.
2. The retention cap and its alarm, per source, with the DBA's name against it.
3. What a restart does in each `snapshot.mode`/equivalent you have configured — printed from the docs, not remembered.
4. The resnapshot procedure, with its source-load impact and approval path.
5. The reconciliation job: what it compares, how often, and where its failure goes.
6. The freshness watermark per critical table, and the deadline it is measured against.
7. Source-side health checks (SQL Server Agent jobs, Db2 capture agent, Oracle supplemental logging per table, PostgreSQL slot cdc flag).
8. The schema-change procedure — see §9 — with a named owner on both sides.
9. The escalation that says out loud: "if lag is not closed by 08:40, the report is late, and here is who is told."

---

## 9. Schema Change and the Migration Problem

### 9.1 Why this is where CDC programmes fail

Not because the software is bad, but because **a schema change is a contract change between two teams, and CDC turns it into a runtime event.** In batch, a schema change is a job that fails at the next run, in a place where a human is looking at a log. In CDC, it is a change event emitted at 02:00, consumed by anything that is listening, on a stream that must not stop.

### 9.2 DDL through CDC, per DBMS

| Source | Is DDL in the log/change mechanism? | What the product does with it | Verified? |
|:---|:---|:---|:---|
| MySQL / MariaDB | **Yes** — "even with row-based logging, the server writes DDL statements such as `CREATE TABLE` and `ALTER TABLE` to the binlog as SQL statements" | Parses DDL, updates in-memory table schemas, and records each DDL with its binlog position in the schema history topic; emits schema change events | Yes — Debezium 3.8 MySQL docs |
| PostgreSQL | **No** — "logical decoding does not support DDL changes. This means that the connector is unable to report DDL change events back to consumers" | Schema is re-read on refresh; defaults "may appear 'late'… or 'early'" depending on when the refresh happened relative to buffered records; the docs call the behaviour "unexpected, but… still safe" because only the schema definition is affected | Yes — Debezium 3.8 PostgreSQL docs |
| Db2 (LUW, capture agent) | Change tables mirror the source structure | Connector stores schema snapshots keyed to the LSN of schema-changing operations in the schema history topic; **and** "if you update the schema of a Db2 table that is in capture mode, it's important that you also update the schema of the corresponding change table. You must be a Db2 database administrator with elevated privileges" | Yes — Debezium 3.8 Db2 docs |
| SQL Server | Change tables "mirror the column structure of the tracked source tables" | CDC and DDL interaction is a documented operational concern (change table plus capture instance); I did not read the specific DDL-handling procedure this pass | Partially — Microsoft Learn CDC overview |

The asymmetry is stark enough to plan around: **a team that validates on MySQL and deploys on PostgreSQL has experienced none of the schema behaviour it will get.** On MySQL, DDL is an event with a schema history entry. On PostgreSQL, DDL is *nothing* in the stream — the row data starts carrying a new column and the connector discovers it at a refresh. On Db2, DDL is a *DBA task* that must be mirrored into the change table.

### 9.3 Schema registries and compatibility

Where the downstream is Kafka, the schema registry (the compatibility policies — backward/forward/full — are covered in [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) §6.3–§6.4) is the contract. Two distinctions that matter for a CDC programme:

- **The registry validates the event's schema; it does not validate the source's**. A DDL that adds a nullable column is usually compatible by construction. A DDL that changes a type (e.g. decimal precision) or renames a column is a break, and the registry's refusal is a *good* outcome: it stops the consumer before corrupt data lands.
- **The schema history topic and the registry are not the same thing.** Debezium's schema history topic is an internal reconstruction aid for the connector (its documentation says "the database schema history topic is for internal connector use only" in the Db2 connector docs, checked 19 Dec 2026), and it may additionally emit schema change events to a topic "intended for consumer applications". Losing the history topic in a cluster rebuild is a different incident from losing the registry: the first breaks the connector's ability to decode, the second breaks the consumer's ability to accept.

### 9.4 Adding a column at 02:00

Walk it through, because the timing is the lesson:

- **02:00 — DDL commits** (`ALTER TABLE ADD COLUMN`). MySQL: the statement is in the binlog at position *P*. PostgreSQL: nothing enters the stream. Db2: the table changes; the change table has *not* changed yet.
- **02:00:30 — the connector reads the change.** MySQL: it parses the DDL, appends to schema history, and the next row event has one more field. PostgreSQL: the connector's schema is stale until a refresh; the docs describe defaults appearing "early" "if a schema refresh is triggered while the connector has records waiting to be processed" and the value "may appear 'late'" depending on the plug-in — a behaviour that is safe but which any consumer doing strict field-count validation will reject. Db2: the row event is built from the change table, which still has the old structure until a DBA alters it.
- **02:01 — the consumer reacts.** A schema registry with backward compatibility accepts a nullable addition. A warehouse auto-schema feature may add the column and start writing nulls, which is correct for an additive change and *silently wrong* for a rename that looks additive.
- **08:00 — the analyst asks why a column is empty** and nobody can see a failure anywhere, because there was none: no error, no alarm, just a definitional gap between two teams.

The only control that catches this is a **schema-change contract** — a change-management step that says: this DDL, this table, this consumer, this owner, this test — with the CDC pipeline listed as an affected system. It is boring, it is not a product feature, and it is the reason §9's title is "the migration problem" and not "the schema problem".

### 9.5 The migration problem proper

Three migration situations get conflated, and each has a different mechanism:

1. **Migrating the source DBMS** (e.g. Oracle → PostgreSQL). CDC is used to keep the new source in sync during the transition; the hard part is the **cutover**, where the change stream must be drained exactly at the point the application switches writers. This is the strongest legitimate use of CDC in a migration, and it is why "migration" is the first word in the DMS and GoldenGate product descriptions.
2. **Migrating the target** (warehouse swap, lakehouse move). CDC's job here is trivial in principle and painful in practice, because re-establishing position at the target means a re-snapshot or a replay from the log, and the log may not reach back far enough. This is a §2.3 problem, and the mitigation is a target-side design that treats the change stream as one source among many (which is what the lakehouse patterns in [data/paimon_iceberg_delta_comparison.md](data/paimon_iceberg_delta_comparison.md) buy you).
3. **Validating any of it.** A row count at the end proves nothing about the interval. Oracle's family includes a **verification** product (GoldenGate Veridata, verified as a named product on Oracle's documentation index, checked 19 Dec 2026) because comparing source and target *while they diverge* is a product-sized problem. If you do not have a verifier, your §8.4 reconciliation job is the verifier, and it should be built on day one, not after the first incident.

---

## 10. CDC and the Mainframe

### 10.1 The question the mainframe forces you to answer

[legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) owns the mainframe integration problem — the batch window, the transaction monitors, the absence of a REST endpoint on a 1985 COBOL program. From this guide's angle the question is narrower and more concrete: **for each source on the z/OS estate, what exactly is "the log", and who is allowed to read it?**

| Source | What passes for "the log" | What a CDC product must be able to do | Verified during this pass? |
|:---|:---|:---|:---|
| **Db2 for z/OS** | Db2's own recovery log (active/archive), read by a log-capture agent that understands Db2 log records | Read Db2 log records with authority to start capture, maintain change tables or an equivalent, and prune them; cope with the log's record formats — Debezium's Db2 connector cannot be used with z/OS versions that use 6-byte LSNs and marks z/OS support **incubating** | Yes for the Debezium constraint (19 Dec 2026); Db2 log internals not retrieved |
| **IMS** | IMS logging (OLDS/OLDP/SLDS in the IMS manuals; the system log and its archive) | Capture via IMS log records or an IMS exit; a functional-I/O-level understanding of the database | **No** — not verified at source this pass |
| **CICS** | CICS journal and system log streams; recoverable resource updates are journaled by the CICS log manager | Capture via CICS exits/journals, then map to the underlying VSAM/DB2 changes | **No** — not verified at source this pass |
| **VSAM** | **Nothing of its own.** VSAM is a file access method; change capture comes either from the CICS journal that recorded the update, or from comparing file states | Either a transaction-monitor capture (which sees the CICS-side change) or a file-comparison/snapshot-differential approach — which is the second CDC method in [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) §6.2 returning with a mainframe accent | **No** — not verified at source this pass |

The three unverified rows are stated as background and flagged in §16; the important architectural point does not depend on them: **on the mainframe "log-based CDC" is a family of different capture points, and only one of them (Db2) is a database log in the sense §2 means.**

### 10.2 The products, verified

- **IBM Data Replication** — the IBM answer, with a CDC Replication path and Q Replication/SQL Replication, and documented CDC for Db2 (marketing page and InfoSphere Data Replication 11.4.0 documentation set, checked 19 Dec 2026). For a bank that already runs Db2 z/OS, this is the default incumbent and the one that most needs a challenger, because "default" is how lock-in happens.
- **Fivetran's Db2 for z/OS connector — Beta, and gated to Enterprise and Business Critical plans** (Fivetran billing-and-plans docs, checked 19 Dec 2026). On the evidence of this pass, Fivetran is not yet a serious z/OS answer; it is an answer in progress, and the pricing page's "700+" does not change that.
- **Debezium's Db2 connector** — tested with Db2 for Linux; z/OS support **incubating**; unusable with z/OS versions using 6-byte LSNs (Debezium 3.8 Db2 docs, checked 19 Dec 2026). An open-source z/OS path exists on paper and is not yet a production bet.
- **Qlik Replicate** — a long-standing enterprise replication product with mainframe endpoints in its endpoint matrix; I did **not** retrieve that matrix during this pass and therefore make no claim about which z/OS sources it covers (see §16).
- **Precisely Ironstream** — listed as a mainframe CDC product in [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md)'s matrix; **I could not verify it at source during this pass** (the product URLs I tried on precisely.com returned 404 on 19 Dec 2026). It is entirely possible the product exists and is named differently now; I simply did not establish it, so I do not assert it. See §16.
- **IBM Db2 Analytics Accelerator for z/OS** — a different shape of answer, verified: "a high-performance component tightly integrated with Db2 for z/OS" delivering "high-speed processing of complex Db2 queries", deployable on IFL engines on IBM Z or LinuxONE, with "data synchronization" as a named feature — "an efficient, integrated approach to synchronize Db2 for z/OS data for faster business insights" (ibm.com/products/db2-analytics-accelerator, checked 19 Dec 2026). **This is the bet that avoids CDC entirely**: you buy the thing that keeps a copy in sync, on the same machine, under the same security model, and you do not own a pipeline, an offset or a connector. For regulatory reporting on Db2 z/OS (§14), this is a serious third option that a connector-count comparison would never surface.

### 10.3 Why a core banking CDC programme starts with what the log contains

Four questions, in this order, before any product demo:

1. **Does the log carry the images you need?** A log that records "row changed" without before-images cannot support deletions or key changes. On Db2 this is a table-space-level recording attribute — the answer is in the Db2 administration manual for your version and must be checked per table space, not assumed (background, not verified in this pass; see §16). If the answer is no, the answer to "can we do CDC on this table" is no, and the fix is a change to the table space, which is a DBA change with a rollout.
2. **How long is it kept, and who owns the archive?** Mainframe log/archive retention is a capacity-and-policy decision made by the z/OS systems programmers, not the data platform team. A CDC programme that has not had that conversation will discover its replay window at the first outage.
3. **Who is permitted to read it?** Log-reading products are authorised (APF-authorised) software running with elevated authority, installed by the systems programming team and subject to change control. That is a procurement *and* a security review, and it is usually longer than the POC.
4. **Which capture point matches which source?** Db2 log for Db2; the transaction monitor for CICS/IMS-owned data; a comparison for VSAM exposed outside CICS. A single "CDC product" often means three capture mechanisms, three authorities, and three failure modes — which is why mainframe CDC programmes are big.

### 10.4 What a bank should conclude

If the estate is Db2 z/OS and the need is analytics or regulatory reporting, the honest ordering is: (a) the DBMS vendor's own replication (IBM Data Replication) if you need CDC semantics; (b) the accelerator/offload path (IBM Db2 Analytics Accelerator) if you need *data*, not *streams*; (c) the transaction-monitor products if the data lives in IMS/CICS/VSAM; (d) the open-source path only once `db2.platform=ZOS` is out of incubating and your z/OS is not on 6-byte LSNs. Anything else in this list should be treated as a pilot until it can show you a reference site on your DBMS version.

---

## 11. Cost and Licensing

> **All figures in this section are planning ranges, not quotes.** They are cited to the vendor's own published page where one exists, dated, and labelled. Where a vendor publishes no price, the entry says so rather than guessing. Any arithmetic is explicitly hypothetical.

### 11.1 The pricing models in the market

| Model | Who uses it | What it charges for | Published evidence (checked 19 Dec 2026) | What it punishes |
|:---|:---|:---|:---|:---|
| **Open-source licence** | Debezium (Apache 2.0), Maxwell, Canal (licence files not read this pass) | Nothing — you pay in compute and people | Debezium `LICENSE.txt` = Apache License 2.0 | Nothing financially; everything operationally |
| **Per-processor / enterprise licence** | Oracle GoldenGate, Qlik Replicate, Striim, IBM Data Replication, Fivetran HVR | Software, support, and editions | Oracle publishes a price list and a cost estimator for GoldenGate; the other four publish no price on the pages retrieved | Capex; per-core growth; the commercial negotiation |
| **Per-instance-hour / per-capacity unit** | AWS DMS (instances), DMS Serverless (DCU-hours) | The compute you provision, whether or not data flows | DMS pricing page: max DCU "sets the price you are willing to spend per hour" | Idle time; over-provisioned instances |
| **Per active row (MAR)** | Fivetran | Distinct rows synced per calendar month, per destination/table/activation | MAR definition and counting rules; Free tier 500,000 connector MAR/3,500 activation MAR; $5 base charge per standard connection between 1 MAR and 1M MAR; declining rate by volume and plan | Fan-out (same row, multiple destinations counts again); large dims; **not** width |
| **Per gigabyte + per connector instance** | Estuary | GB captured and delivered; each active source/destination per hour | $0.50/GB and $100/month per connector instance ($50 after the sixth); Developer free to 10 GB and 2 connectors; published page last updated 13 Oct 2026 | Width; re-reads; multiple destinations in bytes |
| **Per capacity unit ("Data Workers")** | Airbyte (Pro, Enterprise Flex) | Dedicated compute capacity | Pricing page describes capacity-based pricing on Pro/Enterprise Flex and volume-based on Standard/Plus | Idle capacity; volume spikes are *not* charged |
| **Custom enterprise** | Striim, IBM, Qlik, HVR | Negotiated | No price published on the pages retrieved | Everything, in a CFO's favourite way |

### 11.2 What the numbers mean for two shapes of estate

**Hypothetical illustration only — not a quote, not a benchmark.** Take two estates, both 20 tables, both to one warehouse:

- **Estate A — narrow and churny**: a 12-column ledger with 40 million distinct rows touched per month, plus 19 small reference tables. Under MAR pricing the bill tracks ~40 million-plus rows per month, one MAR each however many times they change (the definition in §6.1 is "distinct rows… counted once per month"). Under GB pricing, if an incremental load moves a few hundred MB a month, the variable component is close to nothing and the per-connector charge dominates.
- **Estate B — wide and stable**: a 300-column customer master, 2 million rows, fully re-sampled monthly, plus 19 small tables. MAR is only ~2 million-plus rows (cheaper than Estate A on MAR). GB is large, because the bytes are 25× per row. Per-instance/capacity pricing is indifferent to both, which is why it is popular for unpredictable volumes.

The point is not which is cheaper. It is that **"CDC is cheap" and "CDC is expensive" are statements about a schema shape, not a product.** Before any procurement, export `information_schema.columns`, count rows per table, count destinations, and multiply. If a vendor's calculator will not let you paste the width, that is information.

### 11.3 The costs that are not on the invoice

Ranked by how often they exceed the licence in a first year:

1. **People.** Someone must own the pipeline at 02:00 and someone must own the source-side change. In a bank that is usually two teams and a change board.
2. **Re-snapshots.** Each one is source capacity (§8.3) at a time not of your choosing. Budget capacity, not just time.
3. **The DBA's retention budget.** The WAL/binlog/archive you cause to be retained is real storage on a tier-0 system, and it is the DBA's problem to explain.
4. **Source DBMS capability changes.** Supplemental logging, `wal_level=logical`, SQL Server CDC enablement, Db2 capture agents — each is a change to a tier-1 system with a rollback plan, a testing cycle and, in a bank, an audit trail.
5. **Reconciliation.** The §8.4 control that catches silent holes is a batch job with its own compute. It is the line item everyone deletes and then re-adds after the first incident.
6. **Egress and transfer** for cloud-managed products, which is a line item that appears in the second month's bill and never in the proposal.

### 11.4 A note on licence terms I did not verify

I read the Debezium licence (Apache 2.0) at source. I did **not** read the licence files of Maxwell, Canal or Airbyte's open-source distribution during this pass, and I did not read the current commercial terms of GoldenGate, Replicate, Striim, HVR, DMS, IBM Data Replication or the Fivetran/Airbyte/Estuary plans beyond their published pricing pages. Licence *terms* (as opposed to *prices*) are where procurement surprises live — for example whether a self-hosted product is licensed per node, per source, per target or per CPU. Read the order form; do not infer it from this table. See §16.

---
## 12. The Case Against CDC

This section is printed as strongly as §1.3, because a comparison guide that only argues for its subject is a brochure. If anything below is true of your estate, the burden of proof is on CDC, not on batch.

### 12.1 A nightly extract has no offset to lose

That sentence is the whole case, so start with it. A batch extract re-derives its working set from the source every run. It carries no position, no history topic, no slot, no change table, no trail file. If it fails, it fails **visible and bounded**: the job fails at a scheduled time, someone reruns it, and the worst outcome is a day of staleness. There is no stateful object whose loss turns the next run into a partial load that nobody notices.

CDC's worst outcome is unbounded and invisible: a hole. §1.3's example — a shared PostgreSQL replication slot, each change delivered to exactly one competing consumer, "no warnings… data loss silent and difficult to detect" (Debezium 3.8 PostgreSQL connector docs, checked 19 Dec 2026) — is not a rare misconfiguration. It is the shape of the whole technology: the stream is the only record, and if the stream loses its place, the loss is indistinguishable from "nothing changed".

### 12.2 Most reporting requirements are not real-time requirements

Reports are daily. Regulatory submissions are periodic. Management information is discussed in meetings. The genuine intraday consumers are a short list: payments/settlement monitoring, fraud decisioning, treasury and intraday liquidity, operational dashboards for service desks, and personalisation in consumer channels. §14 is about one of those, because that is the only kind of case where CDC's risk is worth carrying.

A useful test, applied honestly: **write down the staleness tolerance in minutes, and the name of the person who would notice if it were exceeded.** If the answer is "a day" or "nobody until month-end", CDC is buying risk you did not need. §14 shows the version of this test that passes.

### 12.3 The extra runtime is another system, permanently

CDC is not one component, it is a stack: connectors (with their own JVM, memory, and rebalance behaviour), a bus or a vendor server, a position store, a schema mechanism, a monitoring path, credentials that rotate, TLS certificates that expire, agent versions that need patching, and an upgrade path that must be tested against a database that itself gets upgraded. Every one of those is a thing that breaks at 03:00 and a thing your change board must approve.

The comparison to a batch job is unkind to batch — but only on latency. On *number of moving parts*, batch is one scheduler you already own.

### 12.4 It is a new single point of failure on someone else's critical path

The regulatory report in §14 probably already has a batch dependency. Adding CDC does not remove it — it adds a dependency *in front of it*. If the change stream stops at 08:45, the report does not fall back to yesterday's batch; it has a hole in today's. You have increased the number of ways the report can be wrong, in exchange for a tighter cut-off. That trade is only good when §12.2 passes.

### 12.5 The DBA inherits a retention obligation they did not ask for

§2.1 and §8.2 already established the mechanics: WAL retained by a slot can fill `pg_wal` (PostgreSQL's own documentation warns about exactly this); MySQL's binlog expiry is a 30-day default that anyone can shorten; Db2 change tables must be pruned; SQL Server change tables grow. In every case the person who receives the alarm is a DBA, whose incentives are entirely about the availability of the source — which is correct, and which means **your pipeline is the first thing they will sacrifice** when the disk is full. You can design around this (a cap, an alarm, a written retention agreement) but you cannot design it away.

On the mainframe the DBA burden is not just capacity: it is change control on an APF-authorised log-reading product and on Db2 table-space attributes (§10.3). That is a multi-month conversation, not a ticket.

### 12.6 There is a new alert that nobody will read

See §8.4. A lag metric in offsets cannot be actioned by a business owner; a freshness watermark can, but almost no programme starts with one; and the failure that matters (§8.5 case 6) produces no metric at all. The honest count of CDC deployments whose only detection mechanism is a reconciliation job that someone wrote reluctantly is higher than the market's brochures suggest.

### 12.7 Schema change becomes a distributed-systems problem

§9. On MySQL a DDL is an event; on PostgreSQL it is invisible; on Db2 it is a DBA action on a second object; on all of them it is a contract between teams that no product enforces. A batch job that fails on a schema change fails once, loudly, in a place with a log file and an owner. A CDC consumer that fails on a schema change may fail once, or may accept the change and be subtly wrong, or may simply stop receiving rows for the affected table.

### 12.8 You will still run batch

Reconciliation, backfill, restatement, the monthly close, the regulator's own extract format — all of these are batch. CDC replaces the *latency* of a pipeline; it does not remove the need for a job that can compare, recompute and restate. So the realistic outcome is **batch plus CDC**, which is the cost line most proposals omit: you are not choosing one, you are choosing to own both.

### 12.9 The strongest version of the case

Put it in the voice of the person who will oppose the project, because that person is usually right:

> "We have a nightly extract that has run for nine years. It fails about twice a quarter and we fix it in an hour. It has never given us a number we could not explain. You are proposing to replace it with a pipeline whose failure mode is *missing rows that look like no change*, running against a database whose DBA has already told you he will not extend the log retention, to produce a report that is read at 10:00 by people who would have read yesterday's copy at 10:00 if you had told them. Show me the requirement that says five minutes of staleness is unacceptable, show me who will be on call for it, and show me the reconciliation you have already built. Then we can talk about products."

Every word of that is defensible. §13 and §14 are the two answers to it: §13 says when the answer is "you're right, we won't", and §14 says what an answer that survives the objection looks like.

---

## 13. When Not to Use CDC at All

The list, with the reason and the substitute. Each item is a case where I would expect the team to be able to justify *not* doing CDC in a design review.

### 13.1 Small tables

If a full extract of the table finishes in a fraction of the available window and fits comfortably in the target, full extract every run is **correct by construction**: it re-derives the state, it has no position, and a failure is a failed job. The threshold is not principled, it is operational: I have seen teams draw the line at "seconds to extract, megabytes to ship" and I have seen teams draw it at "the whole reference data set fits in memory". Choose a threshold, print it, and apply it. A CDC connector for a 12-row currency table is a maintenance liability purchased to avoid a millisecond.

### 13.2 Pre-aggregated reporting

If the deliverable is an EOD aggregate — balances per product per branch — and no consumer needs the row-level history, then CDC delivers detail you will immediately summarise. The aggregate can be computed by a query at the cut-off, in the target, from the source, with no intermediate state to lose. Add CDC when a consumer needs *event-level* granularity (a fraud model, a dispute, an audit trail), not when the consumer needs a number.

### 13.3 Sources without a usable log

The honest list of disqualifiers, each of which is a fact about the source rather than about the product:

- The DBMS's log cannot be made to carry what the reader needs, and the change to make it do so is not available (unsupported version; a vendor who will not certify the upgrade; a table space attribute nobody will change on a core system).
- Retention cannot be negotiated to exceed your repair time (see §8.2) — **if the DBA will not extend retention beyond an hour, you do not have CDC, you have a very fast batch with a fragile position.**
- The data is behind an application API with no database access (a SaaS system, a vendor package that forbids direct log access). Then the answer is the vendor's event feed, an outbox, or polling — not CDC.
- The source is a data warehouse or a file share rather than a transactional system: there is no log to read, and the "change" is a new partition.

### 13.4 Cases where a queue or a simple trigger beats it

- **Transactional outbox.** If the application already writes, use the outbox pattern so the event is written in the same transaction as the state change. The mechanism is owned by [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) §10; the reason it beats CDC here is that the *meaning* of the change (what business event this was) is written by the application, rather than reconstructed downstream (§2.1). CDC's advantage — no application change — is irrelevant when you own the application.
- **Application-emitted domain events.** The same argument, stronger. If you control the code and the event matters, emit it.
- **Triggers for low volume, low latency tolerance.** A trigger writing to a change table is a poor man's change-data table, with the same shape and none of the vendor's tooling; per [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) §6.2 the method captures deletes only if you design for it (a soft-delete flag), it re-creates on schema change, and it adds write overhead. But on a tiny, slow-changing table with a simple consumer, a trigger plus a polling job is a day's work and no new runtime. Say so out loud rather than building a Kafka cluster for it.
- **Polling with an `updated_at` column** is the same class of solution and is defensible when the churn is low and the requirement is minutes, not seconds. The failure mode — missing deletes and missing in-place updates to the timestamp column itself — must be written down before it is chosen.

### 13.5 When "correct" outranks "current"

Some reporting must be **reproducible as of a date** — a submission you can re-run and get the same answer. Batch with an explicit as-of parameter gives you that for free. A change stream gives you a moving target unless you build a time-travel or snapshot layer on top (which is what the lakehouse formats in [data/paimon_iceberg_delta_comparison.md](data/paimon_iceberg_delta_comparison.md) provide, at which point you are no longer buying CDC for correctness).

### 13.6 When nobody will own the reconciliation

If the answer to "who runs the row-level comparison that would catch a silent hole?" is "we were hoping the vendor's dashboard did that", do not start. This is a governance answer, not a technical one, and it is the single best predictor I know of whether a CDC programme will end in a restatement.

---

## 14. The Cymbal Bank Worked Example: The 09:00 Intraday Liquidity Cut-Off

> **All figures in this section are hypothetical** — invented for the exercise to make a comparison concrete. No real bank, system, latency, volume or cost is described. Where a number would be a quote in a real procurement, it is labelled planning range and remains hypothetical.

### 14.1 The banking mechanic

Cymbal Bank's Treasury/ALM function produces an **intraday liquidity position** each morning at **09:00 Singapore time**, covering the bank's settlement balances and its committed-but-unsettled obligations across the payment and settlement systems. The position must be **as at 08:45** and no older: the internal standard is **data age ≤ 5 minutes at 08:45**, i.e. the position must be resolved to no earlier than 08:40 and closed by 08:50 so that the 09:00 pack is produced from a complete cut. This is the intraday-liquidity monitoring discipline that [banking/financial_risk_compliance_systems_guide.md](../banking/financial_risk_compliance_systems_guide.md) attributes to BCBS 248; this guide takes the *operational* requirement from it — a cut-off, a freshness tolerance, and a named recipient. If the tolerance is breached, the breach is recorded and escalated; a restatement after 09:00 is a reported event, not a closed ticket.

The mechanic is chosen deliberately: it is the case where §12.2's test **passes**. Someone would notice within minutes; the number is used to make funding decisions the same morning; and the 5-minute tolerance is written down.

### 14.2 The hypothetical estate

- **Core banking**: Oracle Database 19c, two primary instances (retail ledger; payments/settlement), 20,000 TPS at the 08:30–09:00 peak and 1,500 TPS overnight (hypothetical).
- **Sources for the position**: 9 tables in the payments instance and 6 in the ledger instance; one of them (committed facilities) **was added by a release six weeks ago**.
- **Target**: a liquidity mart on the reporting warehouse, feeding the 09:00 pack.
- **Estate constraint**: the Oracle DBAs will approve **supplemental logging on the 15 in-scope tables only** — not database-wide — and will not extend the archived-log retention beyond what exists today.
- **The batch today**: an extract at 08:20 finishes around 08:35 and is loaded by 08:50. It satisfies "by 09:00" but **not** the 5-minute tolerance at 08:45 (the data is 25–40 minutes old by the time the pack is produced). Batch fails the written standard; that is why a project exists.

### 14.3 Solution A — Debezium on Kafka Connect, Oracle connector, LogMiner adapter

**Mechanism.** Debezium's Oracle connector reads the redo logs through Oracle's LogMiner interface; supplemental logging must be enabled for the captured tables (Oracle's own LogMiner documentation includes the section "How to Configure Supplemental Logging for Oracle GoldenGate", and notes that from Oracle Database 21c the database supports enabling logical replication and supplemental logging of individual tables — checked 19 Dec 2026). §14.2's hypothetical 19c estate is exactly the case where the DBA's per-table approval is a meaningful constraint rather than a formality. Position lives in the **Kafka Connect offsets topic**. Snapshot: `initial` per §3.1; the 15 tables are small enough for a fresh snapshot in a maintenance window.

**What happens on a normal morning (hypothetical).** Streaming lag at 08:45 is 4–20 seconds. The freshness watermark for each of the 15 tables is checked at 08:46; all pass. The pack is produced at 09:00 from data no older than about 30 seconds. **Tolerance met.**

**Failure 1 — the table that nobody added to the include list (hypothetical).** Six weeks ago a release added the committed-facilities table. The connector's `table.include.list` was not updated — a change-management miss, not a product bug. From that day the liquidity mart has been computing committed facilities as **zero**, and the total position has been **understated every morning**. Nothing failed. No alert fired: the connector is healthy, the streaming metrics are excellent, and the new table has no freshness watermark because it was never registered. On the morning it is discovered (a Treasury analyst notices the facility line is flat), the exposure is six weeks of restated positions.

**Failure 2 — the restarted snapshot at 08:52 (hypothetical).** An operator runs an ad hoc resnapshot of a newly added table. The connector restarts mid-snapshot. Per the documented behaviour (§3.1), "if the connector fails, is rebalanced, or stops after Step 1 begins and before Step 5 completes, upon restart the connector begins a new snapshot" — so instead of resuming, the scan starts again, on the payments instance, at 08:52, during the peak. The source shows a scan and a transaction holding snapshot isolation; the ledger's insert latency degrades (hypothetical: from 40 ms p95 to 350 ms p95), which is itself a business incident at peak. Recovery: abort the snapshot, wait until 09:15, re-run chunked. **The cut-off is missed and a source-side incident is created by the remedy.**

**Cost of failure at the cut-off, in three currencies (hypothetical).**

| Currency | Failure 1 (silent understatement) | Failure 2 (cut-off miss + source impact) |
|:---|:---|:---|
| Regulatory/reporting | Six weeks of restated intraday positions; escalation to the risk committee; a control failure logged | One day's position late; breach recorded; pack produced from the 08:20 batch with an explicit staleness note |
| People/time | 2–3 weeks of reconciliation and restatement; a change-management review | 40 minutes of on-call engineer plus DBA time; a post-incident review |
| Money (hypothetical) | Not the licence; the remediation and the control finding | Not the licence; the incident and the peak-hour degradation on a tier-1 system |

Note what the money column does **not** say: neither failure costs an incremental licence fee. That is the shape of CDC's risk: **you pay for the failure in credibility, not in invoice.**

### 14.4 Solution B — Oracle GoldenGate (extract/replicat, trails), with Veridata for verification

**Mechanism.** An extract on each primary writes to **trail files**; a replicat applies to the mart. Position is the trail — inside the product, on the host, managed by the DBA's existing GoldenGate runbook (Oracle documents extract, initial-load extract, trail distribution and replicat as the product's own workflow, checked 19 Dec 2026). Verification: Oracle's family includes **GoldenGate Veridata** (a named product on Oracle's documentation index, checked 19 Dec 2026), which performs source/target comparison — the §9.5 "verify while they diverge" capability, as a licensed component.

**What happens on a normal morning (hypothetical).** Lag 1–10 seconds; the DBA team already operates trails for other feeds, so the retention and purging policy exists (hypothetical: 72 hours of trail retention, agreed in writing). Tolerance met.

**Failure 1 — the table nobody added to the extract (hypothetical).** The same change-management miss produces the same silence: an extract parameter group that was not updated means the table is not captured. **This failure is product-independent** — which is the most important finding of the entire worked example. What differs is the *detection*: a scheduled Veridata compare of the in-scope tables against source would have flagged the row-count mismatch on day one, if the table had been added to the compare set — and the same "if" applies to the Debezium reconciliation job. **Neither product detects a table it was never told about.** Only a governance control that ties "table added to the source schema" to "table added to the CDC scope" catches this, and in both solutions that control is a human process.

**Failure 2 — the restarted load at 08:52 (hypothetical).** The remediation path differs materially. A new table's initial load is a separate, bounded operation in GoldenGate's model (an initial-load extract and its replicat, per the documented workflow), and a restart resumes from the trail rather than re-reading the table. So the 08:52 incident becomes: start the bounded load; the existing streams keep their positions; no re-scan of a table already captured. **The cut-off is not missed.** The source impact is a bounded read of one table, scheduled or throttled by the DBA who already owns the runbook.

**Cost of failure at the cut-off (hypothetical).** Failure 1 unchanged (silence is a governance problem, not a product one): restatement, escalation, weeks of work. Failure 2: 20 minutes of DBA time, no source degradation, no cut-off breach. Plus a permanent cost the Debezium option does not have: a per-processor-style enterprise licence and a product the DBA team must own — a planning range, negotiable, and **not** a number I will invent.

### 14.5 Side by side at the cut-off

| At 08:45 on a reporting morning | Solution A: Debezium on Kafka Connect | Solution B: GoldenGate + Veridata |
|:---|:---|:---|
| Where the position is | Kafka Connect offsets topic | Trail files on the source host |
| Who operates it | Data platform team (plus Kafka) | Oracle DBAs (existing runbook) |
| A table never added to scope | Silent understatement until someone notices | Silent understatement until a compare catches it — **same** |
| Resnapshot / new-table load at peak | Restart during snapshot re-scans from the beginning (documented) | Bounded initial-load extract, existing streams unaffected |
| Detection of a schema change | Depends on Oracle-side DDL handling and consumer validation | Depends on compare + consumer validation |
| Verification product | Build the reconciliation job | Veridata is a licensed component — configure the compare set |
| Incremental licence | **None** (Apache 2.0 verified) | Enterprise licence — planning range, negotiated |
| Incremental headcount | Platform engineering + Kafka operations | DBA time within an existing team |
| Failure currency | Credibility (silence), plus source-load incidents from remediation | Credibility (silence), plus licence cost |

### 14.6 The verdict that is deliberately not a verdict

Nothing in the table says "choose B". What it says is:

- **Solution B removes one specific, documented, peak-hour failure mode** (remediation that re-scans a live source) because its position store and its initial-load path are separable, and because its family includes a verifier. That is a real advantage, bought with a licence and with a DBA-owned product.
- **Solution A is viable** if the estate already runs Kafka, if the team will build the reconciliation job on day one, and if the resnapshot runbook says *never during the peak* — a runbook rule that costs nothing and prevents Failure 2 entirely. The Apache-2.0 licence means the money saved can be spent on the reconciliation that both options need.
- **Neither option fixes Failure 1.** That is a governance control: a schema-scope register, with an owner, checked whenever a table is created in the source. A bank that does not have this will have the six-week understatement with either product, and the choice of product is irrelevant to that outcome.
- **There is a third option, and it is not embarrassing.** The 5-minute tolerance at 08:45 might be satisfiable by a **targeted incremental extract at 08:47 of the 15 liquidity tables only**, with a query tuned for the peak and a hard 3-minute budget — no new runtime, no offset, no connector, and a failure that is a failed job at 08:50 with 10 minutes of slack. If the tables are small (§13.1) and the source can serve a 15-table read at peak, that option may beat both products on every axis except fashion. **Test it before buying anything**; it is the cheapest experiment in this guide.
- **And the z/OS variant.** Had the ledger been Db2 for z/OS (as in many banks), the real shortlist would have been IBM Data Replication or the Db2 Analytics Accelerator path (§10.2), because the open-source route is incubating and constrained (§10.1) and the managed route is Beta and Enterprise-gated. The worked example's shape — cut-off, tolerance, named recipient — would not change; the product shortlist would change completely. **That is §1.3's thesis in one sentence: choose by the DBMS and the log.**

---

## 15. Claims Audit

Verdicts: **Verified** = read at the vendor's or project's own documentation during this pass; **Vendor-reported** = a third-party recognition or capability asserted on the vendor's page, not independently confirmed; **Unverified** = I could not confirm at source; **Wrong** = a claim I found to be false during this pass.

| # | Claim | Verdict | Source and date checked |
|:--:|:---|:---|:---|
| 1 | Debezium is licensed under Apache License 2.0 | Verified | github.com/debezium/debezium `LICENSE.txt` and README, 19 Dec 2026 |
| 2 | Debezium's current stable documentation series is 3.8, dated 17 Dec 2026 | Verified | debezium.io/documentation, 19 Dec 2026 |
| 3 | Debezium 3.8 lists 16 source connectors, 6 of them incubating | Verified | debezium.io 3.8 source connectors index, 19 Dec 2026 |
| 4 | Debezium can run on Kafka Connect, as Debezium Server (to Kinesis/Pub-Sub/Pulsar), or embedded as Debezium Engine | Verified | Debezium 3.8 Architecture page, 19 Dec 2026 |
| 5 | Debezium's `snapshot.mode` includes `always`, `initial`, `initial_only`, `no_data`, `when_needed`, `configuration_based`, `custom` | Verified | Debezium 3.8 PostgreSQL connector docs, 19 Dec 2026 |
| 6 | A connector that dies mid-initial-snapshot starts a new snapshot on restart | Verified | Debezium 3.8 PostgreSQL connector docs, 19 Dec 2026 |
| 7 | Debezium's MySQL connector maintains a schema history topic with DDL statements and binlog positions; rewinding an offset before the available history means it "cannot safely decode rows" | Verified | Debezium 3.8 MySQL connector docs, 19 Dec 2026 |
| 8 | PostgreSQL logical decoding does not support DDL; the connector cannot report DDL change events | Verified | Debezium 3.8 PostgreSQL connector docs, 19 Dec 2026 |
| 9 | Sharing a PostgreSQL replication slot between connectors risks silent data loss with no PostgreSQL warning | Verified | Debezium 3.8 PostgreSQL connector docs, 19 Dec 2026 |
| 10 | Snapshot isolation options: repeatable read blocks concurrent DDL and index creation; read committed is less consistent but lighter on the source | Verified | Debezium 3.8 PostgreSQL connector docs (isolation property), 19 Dec 2026 |
| 11 | Debezium's Db2 connector reads Db2 **change-data tables** maintained by the capture agent; schema changes require a DBA with elevated privileges | Verified | Debezium 3.8 Db2 connector docs, 19 Dec 2026 |
| 12 | Debezium Db2 is tested with Db2 for Linux; z/OS support is incubating and unavailable on z/OS versions using 6-byte LSNs | Verified | Debezium 3.8 Db2 connector docs, 19 Dec 2026 |
| 13 | "Debezium reads the DBMS transaction log on every supported database" | **Wrong** | It reads change-data tables on Db2, not the log — Debezium 3.8 Db2 docs, 19 Dec 2026 |
| 14 | Maxwell is a MySQL CDC engine (zendesk/maxwell); Canal is Alibaba's MySQL binlog subscription component | Verified | github.com/zendesk/maxwell and github.com/alibaba/canal, 19 Dec 2026 |
| 15 | SQL Server CDC is driven by SQL Server Agent and stores changes in change tables; scope is SQL Server and Azure SQL Managed Instance | Verified | learn.microsoft.com CDC overview (updated 20 Jul 2026), read 19 Dec 2026 |
| 16 | PostgreSQL replication slots retain WAL and can fill `pg_wal`; `max_slot_wal_keep_size` caps retained WAL | Verified | PostgreSQL 19 documentation §26.2, 19 Dec 2026 |
| 17 | MySQL `binlog_expire_logs_seconds` defaults to 2592000 (30 days); auto-purge is on by default; `PURGE BINARY LOGS` is manual | Verified | MySQL 8.4 Reference Manual §19.1.6.4, 19 Dec 2026 |
| 18 | Oracle LogMiner queries online and archived redo logs; `continuous_mine` is desupported from 19c; supplemental logging is documented for GoldenGate; per-table supplemental logging from 21c | Verified | Oracle Database 26 "Using LogMiner…", 19 Dec 2026 |
| 19 | Oracle GoldenGate is currently documented as **26ai** (Release 26), offered as managed cloud service or on-premises, with trails as its own data store; Data Fabric announced | Verified | docs.oracle.com GoldenGate get-started; oracle.com/integration/goldengate, 19 Dec 2026 |
| 20 | Qlik Replicate is a current Qlik product for replication/CDC with auto-generated target schemas | Verified | qlik.com/us/products/qlik-replicate, 19 Dec 2026 |
| 21 | Qlik is a Leader in the 2026 Gartner MQ for Data Integration Tools (11th consecutive year) | Vendor-reported | qlik.com Replicate page, 19 Dec 2026 |
| 22 | Striim offers Striim Cloud (managed, AWS/Azure/GCP) and Striim Platform (self-managed) | Verified | striim.com, 19 Dec 2026 |
| 23 | HVR is "a self-hosted version of Fivetran", documented as HVR 6 with an HVR 5 upgrade path | Verified | fivetran.com/docs/hvr, 19 Dec 2026 |
| 24 | Fivetran prices on MAR = distinct rows per month, counted once per row per month, counted separately per destination/table/activation; $5 base charge for standard connections; Free tier 500,000 connector MAR / 3,500 activation MAR | Verified | fivetran.com/docs/usage-based-pricing; fivetran.com/pricing, 19 Dec 2026 |
| 25 | Fivetran lists 700+ connected sources and gates Oracle, Oracle EBS/RAC/RDS, SAP ERP on HANA, SAP OData, Db2 z/OS (Beta), Db2 LUW (Beta) to Enterprise/Business Critical | Verified | fivetran.com/pricing; fivetran.com/docs/usage-based-pricing/billing-and-plans, 19 Dec 2026 |
| 26 | Airbyte advertises 700+ connectors, with volume-based pricing on Standard/Plus and capacity-based ("Data Workers") on Pro/Enterprise Flex; max sync 1 hr / 15 min / 5 min by tier | Verified | airbyte.com/pricing, 19 Dec 2026 |
| 27 | Estuary publishes $0.50/GB + $100/month per connector instance ($50 after the sixth), Developer free to 10 GB/2 connectors, 200+ connectors | Verified | estuary.dev/pricing (page dated 13 Oct 2026), 19 Dec 2026 |
| 28 | AWS DMS Serverless prices on a maximum DCU setting and publishes a pricing calculator | Verified | aws.amazon.com/dms/pricing, 19 Dec 2026 |
| 29 | AWS publishes zero-ETL integrations between specific services (the retrieved page: Amazon Aurora MySQL with Amazon Redshift) | Verified | aws.amazon.com/rds/aurora/zero-etl, 19 Dec 2026 |
| 30 | IBM's product is named **IBM Data Replication** (with an AI Edition), while the documentation set is still **InfoSphere Data Replication 11.4.0** with "CDC Replication" and "Q Replication and SQL Replication" topics | Verified | ibm.com/products/data-replication; ibm.com/docs/en/idr/11.4.0, 19 Dec 2026 |
| 31 | IBM is a Leader in the 2026 Gartner MQ for Data Integration Tools (21st consecutive year) and 2026 IDC MarketScape | Vendor-reported | ibm.com/products/data-replication, 19 Dec 2026 |
| 32 | IBM Db2 Analytics Accelerator for z/OS is tightly integrated with Db2 for z/OS, runs on IFLs, and includes data synchronization | Verified | ibm.com/products/db2-analytics-accelerator, 19 Dec 2026 |
| 33 | A sibling `technology/kafka_guide.md` exists and owns the bus | **Wrong** | No `kafka_guide.md` under `technology/` on 19 Dec 2026 — it lives at `banking/kafka_guide.md`; the technology-level bus material is in `kafka_alternatives_guide.md` / `kafka_virtualization_guide.md` |
| 34 | "A connector catalogue of 350 is the market number" | **Wrong** (for this market) | 16 (Debezium 3.8), 700+ (Fivetran), 700+ (Airbyte), 200+ (Estuary) — all read 19 Dec 2026 |
| 35 | The mainframe CDC entry in the sibling integration guide's matrix — Precisely Ironstream | Unverified | precisely.com product URLs returned 404 on 19 Dec 2026; see §16 |
| 36 | IMS / CICS / VSAM logging mechanisms as described in §10.1 | Unverified | IBM documentation not retrieved this pass; see §16 |
| 37 | Db2 for z/OS table-space-level data-capture attribute as described in §10.3 | Unverified | Db2 administration manual not retrieved this pass; see §16 |

---

## 16. What Could Not Be Verified

Stated plainly, because a guide that only reports what it confirmed is a guide with an invisible bias.

1. **Precisely Ironstream.** [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md)'s matrix lists Precisely Ironstream for mainframe CDC. I tried four product/solution URLs on precisely.com during this pass; two returned a 404 page and two failed to return content at all (19 Dec 2026). I therefore **cannot confirm** that the product exists under that name today, that it is still sold, or that it covers IMS/CICS/VSAM as the matrix implies. It is likely I was hitting a blocked or re-organised site rather than a withdrawn product; I did not establish which. **This is the single most important thing to re-verify before reusing this guide's §10 shortlist**, because the sibling guide's matrix and this guide's §10 currently disagree by omission.
2. **Qlik Replicate's endpoint matrix, including mainframe endpoints.** The marketing page confirms the product and its positioning; the supported-endpoints list is behind help.qlik.com paths I could not retrieve. Whether Qlik Replicate captures Db2 z/OS, IMS or VSAM — and by what mechanism — is unverified here.
3. **Striim's position store, snapshot handover, and pricing.** The site confirms product existence, two deployment shapes and marketing scope. Internals and price are not published on the pages retrieved.
4. **Managed Debezium offerings.** Several platform vendors package Debezium as a managed service; I verified none of the current packaging, tiers, SLAs or prices, and §5.7 therefore makes no vendor claims. A reader choosing a managed Debezium path must verify the operator's snapshot/DDL/position behaviour directly — §3 gives the questions.
5. **Maxwell's and Canal's licences, and their schema-change handling.** I read their repository descriptions and activity, not their licence files, and I did not read documentation on DDL handling, resnapshot or offset storage. §7.1 marks these cells "—" deliberately.
6. **Airbyte's open-source licence and the CDC depth of individual connectors.** Airbyte's pricing page was read; the licence of its open-source distribution and the per-connector maturity of its 700+ connectors were not. "700+ connectors" is a marketing number in a guide whose thesis is that marketing numbers decide nothing.
7. **HVR's self-hosted pricing and licence terms; and the acquisition date of HVR by Fivetran.** I deliberately did not state an acquisition date: the operational fact, from Fivetran's own documentation, is "HVR is a self-hosted version of Fivetran". Terms (per-node? per-source?) are unverified.
8. **IBM Data Replication's edition structure, z/OS specifics and Q Replication mechanics.** The marketing page and the documentation landing page were read; the edition matrix, the z/OS prerequisites, and Q Replication's transport and delivery guarantees (ordering, exactly-once) were not — so §5.6 describes Q Replication's *shape* and flags its mechanics as unverified rather than specifying them.
9. **Db2 for z/OS data-capture attributes.** §10.3's statement that before-image availability is a table-space-level setting is background knowledge, not something I read in an IBM manual during this pass. Treat it as a prompt to check, not as a verified constraint.
10. **IMS, CICS and VSAM logging mechanisms** described in §10.1 (log types, journal records, the absence of a native VSAM journal). Not retrieved at source; the rows are marked unverified in the table itself.
11. **SQL Server CDC's default retention and the exact DDL procedure for change tables.** The Agent/change-table model is verified; the retention configuration and the documented "what happens to CDC when you add a column" procedure were not read.
12. **Oracle's archived-log deletion policy and GoldenGate's licence metric.** The product and its documentation family are verified; the retention policy (and therefore the replay window) and the exact licensing metric (per processor? per core?) were not verified — and I decline to state a per-core figure I did not read.
13. **Fivetran's price per million MAR.** Published as a declining, plan-dependent rate in graphs rather than a text figure on the pages retrieved. The counting rules, the $5 base charge and the free-tier thresholds are verified; the unit price is not quoted here on purpose.
14. **Whether any of these products' "exactly-once" claims hold for the specific sink you will use.** §3.4 argues this is a pipeline property. I verified no end-to-end exactly-once claim at source for any product, and assert none.

Two things I want to have verified and could not, stated as a wish list for the next pass: **Debezium's Oracle connector LogMiner adapter behaviour on a 19c database with per-table (not database-wide) supplemental logging**, which §14.3's hypothetical assumes; and **the current state of Precisely's mainframe CDC portfolio**, which would resolve §16.1.

---

## 17. Glossary, Cross-References, and The Close

### 17.1 Glossary

- **Binlog (binary log)** — MySQL's log of data and schema changes, used for replication and point-in-time recovery; retention governed by `binlog_expire_logs_seconds` (30-day default, verified).
- **Capture agent (Db2)** — the database-side component that writes change-data tables which a reader (e.g. Debezium's Db2 connector) consumes; distinct from a log reader.
- **CDC (change data capture)** — capturing row-level changes from a source and propagating them; the three methods are in [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) §6.
- **Change-data table (CD table)** — Db2's table of captured changes, maintained by the capture agent; schema must be kept in step by a privileged DBA (verified).
- **Cut-off** — in this guide, the wall-clock time by which a reported position must be closed, e.g. the 08:45 intraday liquidity cut (§14).
- **DCU** — AWS DMS capacity unit; on DMS Serverless the chosen maximum DCU sets the ceiling of both capacity and hourly spend (verified).
- **Freshness watermark** — a per-entity measure of the age of the newest applied change; the only lag metric a business owner can act on (§8.4).
- **Hub repository (HVR)** — the database HVR uses to store its replication catalogue and state; a requirement of the HVR architecture (verified from HVR 6 requirements docs).
- **Idempotent apply** — re-applying a change event by key yields the same row state; the practical substitute for end-to-end exactly-once (§3.4).
- **LSN (log sequence number)** — the position of a record in a database log; Debezium's Db2 connector tracks change tables by LSN and cannot be used with z/OS versions that use 6-byte LSNs (verified).
- **MAR (monthly active rows)** — Fivetran's billing unit: distinct rows synced in a month, counted once per row per month, counted separately per destination/table/activation (verified).
- **Position / offset** — the recorded resume point of a capture process; where it lives is the key architectural question (§8.2).
- **Replica identity** — PostgreSQL table setting determining what before-image information is available to logical decoding for updates and deletes (verified).
- **Replication slot** — PostgreSQL object that retains WAL for a consumer; the mechanism that makes the bet possible and can fill `pg_wal` (verified).
- **Schema history topic** — Debezium's internal Kafka topic recording DDL and its log position so the connector can rebuild a table's schema at a start position (verified).
- **Snapshot (initial vs incremental vs blocking)** — the history-catch-up read; incremental is chunked with watermarks, blocking pauses streaming; modes tabulated in §3.1 (verified).
- **Supplemental logging** — Oracle's additional log content required for logical replication/GoldenGate; enablement can be per-table from 21c (verified).
- **Tombstone** — a null-value record used with log compaction to propagate a deletion; Kafka-side mechanics are owned by [kafka_alternatives_guide.md](kafka_alternatives_guide.md).
- **Trail file** — Oracle GoldenGate's own on-disk store of extracted changes; the product's position mechanism (verified as a documented product object).
- **WAL (write-ahead log)** — PostgreSQL's log; retention governed by replication slots, `wal_keep_size`, and archived WAL configuration (verified).

### 17.2 Cross-references

- [data_integration_frameworks_guide.md](data_integration_frameworks_guide.md) — the CDC **method** taxonomy (§6), the reference Kafka pipeline (§6.3), and the challenges table (§6.4). This guide assumes it.
- [kafka_alternatives_guide.md](kafka_alternatives_guide.md) — the bus, topic design, replay and retention. (There is no `kafka_guide.md` in this repository; verified absence noted in §15.)
- [event_stream_processing_guide.md](event_stream_processing_guide.md), [apache_flink_guide.md](apache_flink_guide.md) — processing semantics on top of the change stream.
- [late_arriving_data_guide.md](late_arriving_data_guide.md) — late and out-of-order change events; corrections and backfill.
- [message_queue_data_loss_guide.md](message_queue_data_loss_guide.md) — delivery semantics, DLQs, and the transactional outbox (§10) that beats CDC when you own the application.
- [legacy_integration_patterns_guide.md](legacy_integration_patterns_guide.md) — mainframe integration patterns and the estate context for §10.
- [ddia_study_companion_guide.md](ddia_study_companion_guide.md) — the theory: logs, replication, exactly-once and its limits.
- [data/paimon_iceberg_delta_comparison.md](data/paimon_iceberg_delta_comparison.md) — where the change stream lands and how merges, deletions and time travel are actually implemented.
- [../banking/financial_risk_compliance_systems_guide.md](../banking/financial_risk_compliance_systems_guide.md) — the intraday liquidity monitoring context (BCBS 248) behind §14's cut-off.
- [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md), [../banking/posting_engine_core_banking_guide.md](../banking/posting_engine_core_banking_guide.md), [../banking/core_banking_processes_guide.md](../banking/core_banking_processes_guide.md) — the cores and their posting mechanics that a change stream must faithfully carry.
- [../banking/financial_fraud_detection_at_scale_guide.md](../banking/financial_fraud_detection_at_scale_guide.md) — the other legitimate low-latency consumer: fraud decisioning with its own staleness tolerance.

### 17.3 The Close

A CDC product is a bet on a log. The log belongs to a DBA's retention policy, a vendor's change agenda, and a schema that will change at 02:00 without asking you. Every product in this guide is a different arrangement about who pays when that bet fails: the open-source option pays in attention, the commercial option pays in licence and in a second runtime, the SaaS option pays in a per-row or per-gigabyte tariff, and the mainframe option pays in a procurement cycle the length of a quarter. None of those is correct. What is correct is to name the bet before the purchase, write down the staleness tolerance in minutes with a person's name beside it, build the reconciliation on day one, and remember that a nightly extract has no offset to lose.

Where CDC wins, it wins on the same three properties every time: deletes, latency inside a written tolerance, and a change stream that a downstream consumer can replay. Where it loses, it loses on the same three: an estate with no quiet hour to snapshot, a source whose log nobody will extend, and a failure mode — the missed change nobody noticed — that only a human process, not a connector, can catch.

**Pick the log, not the logo.** If the log cannot be read, ordered and retained, no connector count will save you; if it can, the simplest product that respects it will.

---

*End of guide — the final word: **pick the log, not the logo.***

*— Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore — December 2026*
