# Apache Fineract Performance, Tuning and Sizing: A Comprehensive Guide

> **A comprehensive guide to the performance shape of Apache Fineract — the close-of-business batch deadline, the interactive REST path, the tables that decide your storage bill, the connection-pool arithmetic of a multi-tenant estate, the indexing and partitioning levers that actually exist, and an honest account of what cannot be measured from a repository.** Verified against the Apache Fineract source (develop branch) and the official documentation on 31 December 2026.

**Author:** Jack Liu Shurui, Solution Architect — Cymbal Bank, Singapore
**Path:** `banking/fineract_performance_guide.md` | **Version:** 1.0 — December 2026
**Classification:** Technology Research — Core Banking Engineering

**Companion guides:** [Apache Fineract](apache_fineract_guide.md) (the platform umbrella) · [The Database Models of Apache Fineract](fineract_database_models_guide.md) (the schema) · [Interest Background Jobs in Apache Fineract](fineract_interest_background_jobs_guide.md) (the scheduler and the interest jobs) · [Interest Engines in Core Banking](interest_engines_core_banking_guide.md) · [Posting Engine](posting_engine_core_banking_guide.md) · [Core Banking Systems](core_banking_systems_guide.md) · [Core Banking Processes](core_banking_processes_guide.md) · [Capacity Sizing](../technology/capacity_sizing_guide.md)

---

## Table of Contents

1. [Overview: The Missing Chapter](#1-overview-the-missing-chapter)
2. [What "Performance" Means in a Ledger Core](#2-what-performance-means-in-a-ledger-core)
3. [The Tables That Decide Your Sizing](#3-the-tables-that-decide-your-sizing)
4. [Close of Business: The Batch Deadline](#4-close-of-business-the-batch-deadline)
5. [The COB Arithmetic](#5-the-cob-arithmetic)
6. [Indexes and Query Plans](#6-indexes-and-query-plans)
7. [Connection Pools, Threads and the JVM](#7-connection-pools-threads-and-the-jvm)
8. [Caching](#8-caching)
9. [Partitioning and Archival](#9-partitioning-and-archival)
10. [Multi-Tenancy and the Pool Arithmetic](#10-multi-tenancy-and-the-pool-arithmetic)
11. [The Reporting Path](#11-the-reporting-path)
12. [Sizing the Host](#12-sizing-the-host)
13. [Load Testing and the Benchmark Discipline](#13-load-testing-and-the-benchmark-discipline)
14. [Upgrades as a Performance Event](#14-upgrades-as-a-performance-event)
15. [The Case Against Tuning, and the Case For It](#15-the-case-against-tuning-and-the-case-for-it)
16. [A Cymbal Bank Worked Example](#16-a-cymbal-bank-worked-example)
17. [The Claims Audit](#17-the-claims-audit)

---

## 1. Overview: The Missing Chapter

### 1.1 The Gap, Measured

Three dedicated Fineract guides already stand beside each other — 984, 708 and 503 lines, 20, 14 and 14 `##` headings — and between them they explain what the platform is, what its schema is, and how its scheduler and interest machinery work. A term count across those three files (measured for this guide, 31 December 2026) shows what none of them touches:

| Term | `apache_fineract_guide` | `fineract_database_models_guide` | `fineract_interest_background_jobs_guide` |
|---|---|---|---|
| `performance` | 0 | 0 | 0 |
| `tuning` | 0 | 0 | 0 |
| `connection pool` | 0 | 0 | 0 |
| `index` | 0 | 3 | 0 |
| `cache` | 1 | 9 | 0 |

None of the three carries a claims audit or a "What Could Not Be Verified" section; the three `index` hits are incidental uses of the word, and the nine `cache` hits are descriptive ("Fineract caches computed balances in the row"). Fineract is covered in breadth and un-covered in exactly one dimension: **performance, tuning and sizing**. That is this guide's job.

### 1.2 The Boundary, Stated Plainly

[apache_fineract_guide.md](apache_fineract_guide.md) owns what Fineract is — its §10 (multi-tenancy), §11 (deployment and configuration) and §17 (production considerations) are cross-referenced here, never repeated: §10 below is the *arithmetic* of the pool, not the tenant model, and §14 treats an upgrade as a *measured performance event*, not a governance checklist. [fineract_database_models_guide.md](fineract_database_models_guide.md) owns the schema: this guide takes its table names and growth drivers as given and gives them performance treatment. [fineract_interest_background_jobs_guide.md](fineract_interest_background_jobs_guide.md) owns the scheduler and the interest jobs — cross-reference its §6 (scheduler configuration) and §10 (troubleshooting); this guide owns the arithmetic, the sizing and the tuning around them. [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md), [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) and [core_banking_systems_guide.md](core_banking_systems_guide.md) own the engine and product landscape; [../technology/capacity_sizing_guide.md](../technology/capacity_sizing_guide.md) owns generic capacity planning. Where this guide contradicts a sibling it says so and gives the source — there is one such case, on the database default (§6.6).

### 1.3 The Thesis

In a ledger core, **performance is a shape, not a number.** Fineract's performance is dominated by two workloads with different clocks: the **interactive REST path**, a thin CRUD-plus-schedule-recompute layer over a few very wide tables, which grows with *concurrency*; and the **close-of-business (COB) batch**, one pass per active loan per period over the same records, which grows with *portfolio size* and whose wall clock has a hard deadline — the next business day's opening.

> **Tune the batch first.** It has a deadline you cannot negotiate and a slope you can compute. The interactive path is a pool/heap/index problem, solved by measuring p99 at a concurrency you actually expect.

And a third claim that reframes most "Fineract is slow" conversations: **everything that looks like a tuning problem is usually a data-growth problem.** The loan transaction and schedule tables grow with loans × periods × products. A box twice as large buys a constant factor; partitioning, archival and COB parallelisation buy a slope. The second half of the guide adds the cost no single-tenant benchmark shows: in a multi-tenant estate **connections = tenants × pool size**, and that number is unmanageable long before CPU is. Section 15 prints the case *against* all of this at full strength and does not resolve it.

### 1.4 "How Do I Make Fineract Fast?" — One Paragraph

Measure your COB wall clock at your portfolio size and divide: that is your per-loan cost, the single number everything else hangs on (§5). If COB fits your window with margin, stop — you have no performance problem, you have a reporting problem, and §11 is your section. If COB does not fit, the levers in order of return are: raise the worker count with `LOAN_COB_PARTITION_SIZE` and `FINERACT_MODE_BATCH_WORKER_ENABLED` (§5.4); move reporting and BI off the primary database onto a read replica (§11.3); find and fix the two or three queries with no usable index, using `EXPLAIN` rather than intuition (§6); then attack row growth with archival of closed loans and date partitioning (§9). Set the Hikari pool to something you can defend per tenant and multiply by your tenant count before you set it (§10). Everything else — heap flags, GC choice, cache sizes — is the last five percent, and it is the five percent everyone starts with.

Everything marked **verified** below was read at source during this pass (31 December 2026) and is dated; **flagged** means version-dependent, inferred or a rule of thumb; what **could not be verified** is listed in §17.2 with the URL that failed. No benchmark number here is presented as measured: where a time appears it is a **named input** (for example *t_loan*) that you are expected to measure on your own data.

---

## 2. What "Performance" Means in a Ledger Core

### 2.1 Four Clocks, Not One

| Clock | Workload | Grows with | Deadline | The number that matters |
|---|---|---|---|---|
| **1. Interactive REST** | One API call: read a loan, post a repayment, approve a client | Concurrency (in-flight requests) | Human patience (~a second) | p99 latency at a stated concurrency |
| **2. Close of business** | One pass per active loan per period | Portfolio size, linearly | The next business day's opening | Batch wall clock and its slope per 100k loans |
| **3. Reporting / BI** | Ad-hoc SQL over `stretchy_report`, extracts, dashboards | Table size and query shape | "Soon" — but it competes for the same IOPS | Scan volume and rows read |
| **4. Month-end / period-end** | Batch and reporting coincide: GL closure, arrears recalculation, statements | Portfolio size *and* reporting load | A regulatory calendar date | The sum of clocks 2 and 3, on one database |

Clocks 1 and 2 do not scale alike: doubling concurrency does not change COB, doubling the portfolio doubles COB and barely moves a p99 that is already pool-bound. An operator who tunes one and reports the other has measured nothing. Clock 4 is the one that breaks banks, because it is the day the batch budget and the reporting budget are spent from the same account.

### 2.2 The Shape of the Interactive Path

Fineract's write path is **small and row-heavy**. A repayment through `POST /v1/loans/{id}/transactions?command=repayment` produces, in one transaction: a **`m_loan_transaction`** row (20 columns, 5 indexes — verified) with its four `_portion_derived` allocation columns; **`m_loan_transaction_repayment_schedule_mapping`** rows, one per installment the payment is allocated across (8 columns, 3 indexes — verified), so a payment clearing six installments writes six; updates to **`m_loan_repayment_schedule`** (33 columns — verified) for the `*_completed_derived` columns on the installments touched; an update to the **`m_loan`** row's `_derived` balances, which are maintained in the row rather than computed on read ([fineract_database_models_guide.md](fineract_database_models_guide.md) §5.1); **`acc_gl_journal_entry`** rows for the double-entry side (28 columns, 12 indexes — verified), several lines when the payment splits across principal, interest, fee and penalty; a **`m_portfolio_command_source`** audit row (21 columns, 9 indexes — verified); and, when enabled, accrual-activity transactions dated to the installment due date rather than the COB date.

That is **the lending domain's inherent write amplification**: one user action, many rows, several very wide. A read of the same loan is cheap by comparison, which is exactly why Fineract caches derived balances in `m_loan`. Reads **fan out** — a loan detail screen touches `m_loan`, the schedule (36 rows for a three-year monthly loan), `m_loan_transaction`, `m_loan_charge`, `m_client`, `m_office` and the configuration lookups the cache exists to absorb (§8). Writes **chain**: each step above is a dependent write in one transaction, with foreign-key checks (368 constraints in the May 2022 snapshot) and index maintenance on each, so **a repayment's p99 is the sum of its row-writes plus lock waits**, not the cost of one insert. "Make the insert faster" is therefore not a lever; the levers are fewer indexes on the hot tables (§6.4), a bigger write cache and WAL budget (§12.3), and — first — not having a hundred million surplus rows in the table being written to (§9).

### 2.3 The Fourth Clock in Detail: Month-End

At month-end three things happen on the same database on the same night: the **GL closure** and retained-earnings work (`fineract.job.retainedEarning-chunk-size`, default 100 — verified); the **journal entry aggregation** job `JRNL_AGG` (`fineract.job.journal-entry-aggregation.exclude-recent-N-days`, default 1; `…chunk-size`, default **2000** in `application.properties` — the documentation page says 1000, see §17.1); and whatever the finance team runs as reports, the largest scan the system will see all month (§11). A sizing exercise that budgets the COB window and ignores month-end will pass acceptance testing eleven months a year.

---

## 3. The Tables That Decide Your Sizing

### 3.1 The Growth Drivers

Fineract has a handful of tables that grow without bound and a much larger set that do not. Table names and structure come from [fineract_database_models_guide.md](fineract_database_models_guide.md); the column and index counts are **verified** against the SchemaSpy analysis of `fineract_default` generated **Sun May 08 2022** at `fineract.apache.org/docs/database/` (read 31 December 2026 — that snapshot is MariaDB 10.6.7 and four and a half years old: treat the counts as shape, not gospel).

| Table | Cols | Indexes | Row per | Grows with | Bounded? |
|---|---|---|---|---|---|
| `m_loan` | dozens incl. `_derived` balances | PK + FKs | loan | Portfolio size | Yes — one row per loan ever |
| `m_loan_transaction` | 20 | 5 | monetary event | loans × events per period | **No** |
| `m_loan_repayment_schedule` | 33 | 2 (PK + `loan_id`) | **installment** | loans × installments in term | **No** |
| `m_loan_transaction_repayment_schedule_mapping` | 8 | 3 | transaction × installment allocation | loans × installments paid | **No** |
| `m_loan_installment_charge` | child of schedule | — | installment × charge | loans × installments × charges | **No** |
| `m_loan_interest_recalculation_additional_details` | child of schedule | — | recalculation event | loans × recalculations × installments | **No** |
| `acc_gl_journal_entry` | 28 | 12 | journal line (2+ per posting) | loans × events × lines | **No** |
| `m_loan_arrears_aging` | 7 | 1 (PK = `loan_id`) | **loan** | portfolio size, rewritten in place | Yes — but an UPDATE target every COB |
| `m_portfolio_command_source` | 21 | 9 | API command | API write volume | **No** |

Two entries are the ones operators forget, and both are verified structurally. **`m_loan_arrears_aging` has `loan_id` as its primary key** (indexes = 1): one row per loan, rewritten by the arrears step on every COB — it does not grow, it is *hot*, and at 500,000 loans that is 500,000 row updates plus index maintenance every night. **`m_loan_transaction_repayment_schedule_mapping` is the hidden multiplier**: its row count is not the number of transactions but the number of *(transaction, installment)* allocations.

### 3.2 Rows per Loan per Period — the Arithmetic

The unit of growth is not the loan and not the transaction. It is **loan × installment**. Illustrative case: a 36-installment loan (3 years monthly), accrual enabled, one installment-level charge, no interest recalculation, one repayment per installment.

| Source | Rows/installment | Over the loan's life | Basis |
|---|---|---|---|
| `m_loan_repayment_schedule` | 1 | 36 | one row per installment ([database guide](fineract_database_models_guide.md) §5.3) |
| `m_loan_installment_charge` | 1 per charge | 36 | child of schedule via `loan_schedule_id` (verified FK) |
| `m_loan_transaction` — accrual | 1 | 36 | COB step `ACCRUAL_ACTIVITY_POSTING` / `ADD_PERIODIC_ACCRUAL_ENTRIES` |
| `m_loan_transaction` — repayment | 1 | 36 | one per disbursement/repayment event |
| `…_repayment_schedule_mapping` | 1 | 36 | one per (transaction, installment) |
| `acc_gl_journal_entry` | 2–4 | 72–144 | double entry: at least two lines per posting event |
| **Total** | **≈ 7–8** | **≈ 250–290** | derived |

So 500,000 active loans with 36 installments in the current term is on the order of **125–145 million rows** across those five tables before a year of history. The rate — about **7–8 rows per loan per installment** — is the number to size on.

### 3.3 What a "Wide" Fineract Row Costs

Wide is a physical claim, so make it arithmetically. `m_loan_repayment_schedule` has **33 columns**, `acc_gl_journal_entry` **28**, `m_portfolio_command_source` **21**, `m_loan_transaction` **20** (all verified). Several are `DECIMAL(19,6)` — verified in the SchemaSpy listings, a 9-byte value — plus two audit timestamps and one or two `VARCHAR(100)`. For `m_loan_transaction`: 3 × BIGINT (24) + enum/BIT/DATE (~10) + ~6 × DECIMAL(19,6) (54) + a short `VARCHAR(100)` (~40) + 2 timestamps (16) + row header (~24) ≈ **170 bytes on the heap**; add ~5 index entries (~150) and a 70% page-fill/bloat allowance → **≈ 300 bytes amortised per row**. At that rate one active loan with a 36-installment term costs **on the order of 80 KB** across the growth tables, and 500,000 loans about **40 GB per term cohort** before history. Every figure is derived from an assumed row size you should replace with your own `pg_total_relation_size()` reading; the point is that the shape is loans × installments and the per-row multiplier is 300 bytes, not 30.

### 3.4 The Product-Configuration Multiplier

Growth is a property of the **product configuration** applied to the portfolio, not of the portfolio alone:

- **Installment-level charges** multiply `m_loan_installment_charge` — the FK `loan_schedule_id → m_loan_repayment_schedule.id` (verified) is the schema evidence that a charge instance is materialised per installment. Three charges where one was assumed triples that table.
- **Interest recalculation** multiplies `m_loan_interest_recalculation_additional_details` (child of schedule, verified by FK) and is also a COB *cost*: the `LOAN_INTEREST_RECALCULATION` step runs inside Loan COB for qualifying loans (§4.3).
- **Accrual per loan** adds a `m_loan_transaction` row per installment due plus GL lines; the `ACCRUAL_ACTIVITY_POSTING` step "adds each missing accrual activity transaction for all installments that are due on or before the COB date" — a first-run backfill proportional to how long the feature was off.
- **Number of periods**: a weekly 52-installment product writes 52 schedule rows per loan-year where a monthly one writes 12 — a **4.3×** storage and COB change with no change to the portfolio.

**Never size from the loan count.** Size from `loans × installments × charges` for the product mix you actually sell, and re-derive when a product goes live.

### 3.5 How to Measure Your Own Growth

The only credible growth measurement is your own database, monthly, as a time series:

```sql
SELECT relname, n_live_tup AS est_rows,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
       pg_size_pretty(pg_relation_size(relid))       AS heap_size
FROM pg_stat_user_tables
WHERE relname IN ('m_loan','m_loan_transaction','m_loan_repayment_schedule',
                  'm_loan_transaction_repayment_schedule_mapping','acc_gl_journal_entry',
                  'm_loan_installment_charge','m_loan_arrears_aging','m_portfolio_command_source')
ORDER BY pg_total_relation_size(relid) DESC;          -- plus n_tup_ins/n_tup_upd for the slope
```

Record four numbers every month and chart them: **rows in `m_loan_transaction`**, **rows in `m_loan_repayment_schedule`**, **rows in `acc_gl_journal_entry`**, and **total tenant database size**. The first two are the slope of the COB; the third is the write amplification you actually pay; the fourth gives you the date by which you must have done something else (§12.4 sets the cadence).

---

## 4. Close of Business: The Batch Deadline

### 4.1 What COB Is, and the Business Date Model

Close of business is the batch that **advances the business date**. Fineract keeps a *logical* date decoupled from the wall clock so a day can be closed before, at, or after midnight and a missed day can be replayed. Verified in the project's `architecture/business-date.adoc` (read 31 December 2026):

- **Business date** — the logical date of the current business day, no time part, managed by API or scheduled job; all business actions use it (posting/submitted, disbursal, transaction/value dates).
- **COB date** — the logical date *for job execution*, derived as **business date − 1 day**, "automatically modified alongside with the business date change".
- **The separation is the point**: "When the COB was triggered: all the jobs which processing the data must still accounted for actual business day; all the incoming transactions must be accounted to the next business day."

### 4.2 The Jobs That Run Under It

COB is not one job; it is a job with configurable **business steps**, plus ordinary jobs that must run in a defined group order. Verified from `architecture/batch-jobs.adoc` and `application.properties` (develop, read 31 December 2026):

| Job | Job key | Partitionable | Notes |
|---|---|---|---|
| Loan COB | `LOAN_CLOSE_OF_BUSINESS` / `LOAN_COB` | **Yes** | Closes loans for the COB date |
| Savings COB | `SAVINGS_CLOSE_OF_BUSINESS` / `SAVINGS_COB` | **Yes** | Documented separately as "Savings COB" |
| Working Capital Loan COB | `WORKING_CAPITAL_LOAN_COB_JOB` | **Yes** | A partitioned job in the properties file |
| Execute Standing Instructions | `EXECUTE_STANDING_INSTRUCTIONS` | **Yes** | The fourth partitioned job |
| Journal entry aggregation | `JRNL_AGG` | No (chunked) | Aggregates GL by account/product/office |
| Interest recalculation | `Recalculate Interest For Loans` | No | Now also a Loan COB step |

At the scheduler layer above the batch, the sibling jobs guide records per-tenant Quartz schedulers (`Scheduler{tenantId}`) with `concurrent=false` on the job detail factory — **a job definition is not re-entered while a previous run is still executing** — and cron expressions evaluated in the tenant timezone (cross-reference [fineract_interest_background_jobs_guide.md](fineract_interest_background_jobs_guide.md) §1.2 and §6). That guard is what prevents double-posting, and it is also a performance fact about deadlines: if yesterday's Loan COB is still running when today's trigger fires, today's run does not start. One overrun therefore costs you two days, not one.

Business steps live in **`m_batch_business_steps`** and are configurable via `GET/PUT /jobs/{jobName}/steps` and `GET /jobs/{jobName}/available-steps`; an invalid update answers `400`. Documented step names include `APPLY_PENALTY_FOR_OVERDUE_LOANS`, `LOAN_TAGGING`, `ACCRUAL_ACTIVITY_POSTING`, `LOAN_INTEREST_RECALCULATION`, `UPDATE_LOAN_ARREARS_AGING`, `CHECK_DUE_INSTALLMENTS`, `EXTERNAL_ASSET_OWNER_TRANSFER`. Two configuration points are often missed:

1. **`fineract.job.loan-cob-enabled`** (env `FINERACT_JOB_LOAN_COB_ENABLED`) defaults to **`true`** (verified). The docs' job table still says Loan COB is "Active by default: No" — the properties file is newer.
2. **`fineract.job.execute-missed-runs`** defaults to **`false`** (verified). When true, a completed Loan COB run triggers the catch-up `POST /loans/catch-up` starts — "one COB per day, from the day after the oldest closed loan up to the current COB date" — with documented side effects (periodic standing instructions lose skipped dates; retained earnings is wrong if the business date jumps a year end).

### 4.3 What a Scheduled Loan COB Actually Processes

> "A scheduled `Loan COB` run includes only the loans that are one day behind, and the loans that COB never closed." … "The step ignores non performing loans and charged-off loans."

Three consequences: the candidate set is **active loans whose `last_closed_business_date` is one day behind**, not every loan row — a loan further behind is never reached by a scheduled run and needs the catch-up endpoint (the most misdiagnosed "COB did nothing" incident); the per-loan work is a fixed **sequence of business steps inside one chunk transaction** (a business step is not a Spring Batch step: it is a small unit of work *inside* the item writer, applied per loan in order), so the number of enabled steps multiplies *t_loan*; and **arrears aging, delinquency classification, penalties and periodic accruals are now COB steps, not separate jobs** for a new tenant — changelog `0304_add_missing_loan_cob_business_steps.xml` makes five separate jobs inactive and moves the work into Loan COB, but only for a new tenant or where COB never ran. Two tenants on the same version can therefore have materially different COB per-loan cost: check `GET /jobs/LOAN_COB/steps` per tenant and record it in the runbook. Note the interest step's own bypass: it "ignores a loan if its interest was recalculated on the same business date", tracked in `m_loan.interest_recalcualated_on` (spelling as in the source).

### 4.4 Locking: the Interactive Path During COB

Verified from `architecture/loan-locking.adoc` (read 31 December 2026): **soft lock** — when COB has been kicked off but no worker has picked up that loan's partition, a real-time write is accepted after an **inline Loan COB** for that loan, "kind of like prioritizing it"; **hard lock** — once a worker picks up the loan in its chunk, real-time writes are **rejected with HTTP 409**. Locks live in **`m_loan_account_locks`** (and `m_savings_account_locks`), with `lock_owner` distinguishing the batch's chunk-processing owner from the inline-COB owner. A loan whose COB failed **stays locked** deliberately — "an intended behavior to mark loans which are not supposed to be used until they are fixed" — and `bypass_enabled` lets a repair call through. **Orphaned locks** are cleaned by a final step, `unlockProcessedLoansStep` → `AccountLockService#removeOrphanedLocksForProcessedAccounts`, deleting rows where the owner is a COB owner, `error IS NULL`, `lock_placed_on_cob_business_date IS NOT NULL`, and the loan's `last_closed_business_date` equals the lock's date; rows carrying an `error` are left in place.

**The performance reading:** during COB, part of your portfolio is *unwritable*, and which part moves as partitions are consumed. A branch network doing 09:00–18:00 business will see 409s on whichever loans the batch happens to be holding.

### 4.5 The Overrun: What Actually Breaks

If COB for day *D* has not completed when day *D+1* opens: **(1)** the business date cannot advance — everything the bank does on D+1 is booked to D; **(2)** transactions queue, but not in a queue — with the business date still on D, a repayment dated today is a *future date* relative to the business date and fails validation ("The transaction date cannot be in the future"), so the branch sees **rejections**, not latency; **(3)** loans in the batch's current chunks reject writes with 409, on a moving subset, so automation sees a different error from the one in (2); **(4)** the catch-up becomes the new normal — with `execute-missed-runs` true the next completed run starts a day-by-day catch-up, with it false (the default) somebody must call `POST /loans/catch-up`, and the documentation's warning is blunt: "If you do not, Fineract does not add accruals or penalties to the loans that are more than one day behind"; **(5)** a stuck loan makes it permanent — the docs note that the catch-up "first unlocks loans that are hard locked by a COB that failed", so "one loan that is stuck far in the past makes the catch-up run every day since its last closed date".

The incident that matters is therefore not "COB was slow" but **"COB did not complete, so the business day did not open"** — the four clocks of §2.1 collapse into one.

---

## 5. The COB Arithmetic

### 5.1 The Formula

Fineract's partitioned jobs split a candidate set into **partitions** of a configured size and hand them to workers. Verified defaults in `application.properties` (develop, read 31 December 2026) — the same block exists for `WORKING_CAPITAL_LOAN_COB_JOB`, `SAVINGS_COB` and `EXECUTE_STANDING_INSTRUCTIONS`:

| Property (`…partitioned-job-properties[0].`) | Env var | Default | Meaning |
|---|---|---|---|
| `job-name` | — | `LOAN_COB` | Which job this entry configures |
| `chunk-size` | (same `LOAN_COB_` pattern) | **100** | Items per Spring Batch chunk / transaction |
| `partition-size` | `LOAN_COB_PARTITION_SIZE` | **100** | Loans per partition |
| `poll-interval` | `LOAN_COB_POLL_INTERVAL` | **500** | Manager's poll interval (ms) |
| `skip-limit` | `LOAN_COB_SKIP_LIMIT` | empty | Skipped items per partition; **empty** binds to null, which makes `PropertyService#getSkipLimit` fall back to `chunk-size + 1` |

Also verified: `fineract.api.body-item-size-limit.inline-loan-cob` = **1000** (maximum `loanIds`/`savingsIds` list in an inline request), `fineract.job.stuck-partition-timeout` = **10m** ("Partition steps of a stuck job not updated for this long belong to a dead worker and are failed so the job can restart"), `fineract.job.stuck-retry-threshold` = **5**.

And the load-bearing comment, quoted in full:

> "NOTE: there is deliberately no thread-pool setting for COB. `LoanCOBWorkerConfiguration` and `WorkingCapitalLoanCOBWorkerConfiguration` register no task executor on the chunk-oriented step, so the business steps stay on the step thread and in the chunk transaction (see FINERACT-2621), and the knob does not exist rather than merely defaulting to 1. **Scale COB by lowering partition-size and adding worker instances.**" — `application.properties`, develop, 31 December 2026

So:

```
N_partitions = ceil(L_active / partition_size)
T_partition  ≈ partition_size × t_loan + c_overhead
T_wall       ≈ (L_active × t_loan) / W + overhead(W)
```

**L_active** = loans the run will close (one day behind plus never-closed, §4.3) — measure it, do not use the portfolio count. **t_loan** = mean per-loan COB time in seconds: a **named, measurable input**, the sum of the enabled business steps, dominated by the widest step (usually accruals or interest recalculation). No published benchmark for it survives contact with a real product configuration and this guide does not invent one. **W** = partitions processed **concurrently** = the number of **batch worker instances** actually picking up work — not threads, since a worker runs one partition at a time on the step thread. **c_overhead** = per-partition cost: partition-state update, the manager's poll round-trip (500 ms default), the chunk commit.

Partition size does not change total work; it changes **granularity** — smaller partitions get more workers busy and bound the damage of a failed partition, at the price of more partition-state rows and more polling. `poll-interval` is a real knob at high partition counts: 500,000 loans at `partition-size = 100` is **5,000 partitions**.

### 5.2 The Worked Table — Portfolio × per-Loan Time

**Every number is derived from the formula with `partition_size = 100`, `W = 1` worker, no overhead. These are not measurements**: they are what the formula says for a given *t_loan*. Use the table to find how large your *t_loan* may be.

| Active loans | *t_loan* = 10 ms | *t_loan* = 50 ms | *t_loan* = 250 ms |
|---|---|---|---|
| 100,000 | 1,000 s = **0.28 h** | 5,000 s = **1.39 h** | 25,000 s = **6.94 h** |
| 500,000 | 5,000 s = **1.39 h** | 25,000 s = **6.94 h** | 125,000 s = **34.7 h** |
| 1,000,000 | 10,000 s = **2.78 h** | 50,000 s = **13.9 h** | 250,000 s = **69.4 h** |

Divide any cell by *W*: at 500,000 loans and *t_loan* = 250 ms, four workers give 8.7 h — still over an 8-hour window. At 500,000 loans and 50 ms, four workers give 1.74 h.

### 5.3 The Point at Which the Batch Exceeds an 8-Hour Window

Invert the formula: the batch exceeds 28,800 s when `L_active > 28,800 × W / t_loan`.

| *t_loan* | W = 1 | W = 4 | W = 8 |
|---|---|---|---|
| 10 ms | 2,880,000 loans | 11,520,000 | 23,040,000 |
| 40 ms | 720,000 | 2,880,000 | 5,760,000 |
| 50 ms | **576,000** | 2,304,000 | 4,608,000 |
| 250 ms | **115,200** | 460,800 | 921,600 |

Read the 50 ms row: **at 50 ms per loan, a single-worker COB crosses the 8-hour line at about 576,000 active loans.** That is the whole capacity argument for Fineract's batch, and it is why "will Fineract scale to my portfolio" is a question back: *what is your t_loan, and how many batch workers will you run?* Note what does **not** appear in the formula: CPU cores, heap, GC. They influence *t_loan* and nothing else. A single-threaded batch is a single-threaded batch; 64 cores do not make one step thread faster. The batch's slope is set by *W* (an architectural choice) and *t_loan* (a code and configuration property), and by nothing you can buy.

### 5.4 Parallelisation: What Fineract Actually Supports

Verified from `architecture/batch-jobs.adoc` and `deployment/instance-type.adoc`: **partitioning** (manager splits, workers execute, manager tracks completion; "partitioned job execution is multitenant meaning that the workers will receive which tenant it should do the processing for"); **remote partitioning** over **any JMS-compatible broker** or **Apache Kafka** (`fineract.remote-job-message-handler.jms.*`, `.kafka.*`, topic `job-topic`, 10 partitions by default; `…spring-events.enabled=true` by default for in-JVM distribution); **instance types** — `fineract.mode.batch-worker-enabled` / `batch-manager-enabled` (both default true), with the docs recommending "1 master batch instance and multiple worker batch instances"; **failure tolerance** — a dead worker's partition is taken by another worker, and a manager that dies after partitioning has the job marked FAILED and restarted.

**What I could not verify:** the *key* by which Fineract splits the loan set (office hierarchy, loan-id range, or otherwise). The docs describe partitioning only generically; `application.properties` exposes no partition-key property; the partitioner class was not read. Anything depending on office-aligned partitions must be checked against the class that builds them in your version (§17.2).

### 5.5 The Non-Parallel COB Costs

Two things make the linear model pessimistic. **A failing chunk is replayed item by item**: "When one loan fails, Spring Batch rolls the chunk back and writes each of its loans again in a transaction of its own, so only the failing loan is skipped" — a chunk of 100 that fails costs 100 individual transactions, and the properties file explains why there is no retry limit (a retry inside the chunk transaction cannot succeed). **`skip-limit` defaults to empty, not to a number** — on purpose, so it falls back to `chunk-size + 1`: raise the chunk size without raising `LOAN_COB_SKIP_LIMIT` and you raise fault tolerance implicitly. And **journal entry aggregation is a separate clock** in the same window, chunked, excluding the most recent day by default, with its own tracking table recording `records_processed`, `start_time` and `end_time` — the one place in the product that gives you a COB-adjacent timing series for free.

---

## 6. Indexes and Query Plans

### 6.1 What Fineract Ships

Verified from the SchemaSpy analysis (`fineract.apache.org/docs/database/tables/*.html`, generated 8 May 2022, read 31 December 2026) — the complete index list per table:

| Table | Indexes | Composition |
|---|---|---|
| `m_loan_transaction` | **5** | PRIMARY(`id`); UNIQUE(`external_id`); `office_id`; `payment_detail_id`; `loan_id` |
| `m_loan_repayment_schedule` | **2** | PRIMARY(`id`); `loan_id` |
| `acc_gl_journal_entry` | **12** | PRIMARY(`id`); `account_id`; `reversal_id`; `createdby_id`; `lastmodifiedby_id`; `client_transaction_id`; `loan_transaction_id`; `office_id`; `payment_details_id`; `savings_transaction_id`; +2 |
| `m_loan_arrears_aging` | **1** | PRIMARY(`loan_id`) |
| `m_portfolio_command_source` | **9** | PRIMARY(`id`); `action_name`; `checked_on_date`; `entity_name + resource_id`; `checker_id`; `maker_id`; `made_on_date`; `office_id`; `processing_result_enum` |
| `m_loan_transaction_repayment_schedule_mapping` | **3** | PRIMARY(`id`); `loan_repayment_schedule_id`; `loan_transaction_id` |
| `stretchy_report` | **2** | PRIMARY(`id`); UNIQUE(`report_name`) |

The pattern is the most important thing to understand about Fineract's physical design: **the indexes are foreign-key indexes.** They exist because the schema carries FK constraints (368 in the snapshot) and the database created one per constraint. They are almost all single-column. There are essentially no *query-shaped* composite indexes on the big tables, and two gaps follow directly: **`m_loan_transaction` has no index on `transaction_date`** (anything that starts from *time* — a reporting extract, an accrual sweep, a "today" screen — is a scan), and **`m_loan_repayment_schedule` has no index on `duedate`** (it is reachable only through `loan_id`, consistent with COB's per-loan access and hostile to any "all installments due today" report). `m_portfolio_command_source` is the one table with genuinely query-shaped indexes — `made_on_date`, `checked_on_date`, `entity_name + resource_id` — because the maker-checker inbox is a real screen with real filters.

### 6.2 The Project's Own Index Work Is Ongoing

From the GitHub issue search API (`repo:apache/fineract index in:title`, `total_count` 19, read 31 December 2026): FINERACT-2181 "Remove suboptimal indexes" and "Add missing indexes (with check and concurrently)"; FINERACT-2348 "Add missing indexes"; FINERACT-2081 index on the calendar instance table and the GL annual summary table; **FINERACT-2684 "Create indexes concurrently (postgres)"**; FINERACT-3001 "Index the per-loan columns of Working Capital loan tables"; FINERACT-3068/3070 migrating index-metadata lookups to QueryDSL.

**Index inventory is version-specific and moving.** A guide that says "Fineract has no index on X" is stale the quarter after it is written. Re-check on your version, and check *use* as well as existence:

```sql
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'm_loan_transaction';
SELECT relname, indexrelname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes WHERE relname IN ('m_loan_transaction','acc_gl_journal_entry')
ORDER BY idx_scan ASC;   -- idx_scan = 0 on a big table is a candidate for FINERACT-2181's treatment
```

### 6.3 The Queries That Hurt

In the order they bite: **`m_loan_transaction` aggregated by date** — no date index (§6.1) → sequential scan whose cost is proportional to lifetime history, not to the query window; at 40 million rows this is the query that turns a month-end report into an outage. **`acc_gl_journal_entry` by office and date** — `office_id` is indexed, the date columns are not, so the date predicate is applied after fetching every line for that office; journal entry aggregation exists precisely because this shape is expensive, and its own documentation says "Indexing: Ensure proper indexes exist on `aggregated_on_date`, `office_id`, and other filtering columns" and "Partitioning: Consider partitioning large journal entry tables by date". **Client text search** — the shape FINERACT-3430 exists to fix, and the best-documented plan failure in the project: from the merged PR, `POST /api/v2/clients/search` compared a text against five columns with `LOWER(col) LIKE '%text%'`; "a B-tree index cannot serve `'%text%'`, and the `EXISTS` inside the `OR` stops PostgreSQL from combining indexes, so the count and the page query each read every client. The cost grows with the table, not with the matches: **about 3.4 s per search at 3 million clients, more than a minute estimated at 100 million.**" **Per-loan detail reads** — well served by the `loan_id` indexes; if a loan screen is slow the cause is row count for that loan or N+1 round trips, not missing indexes. **Arrears queries by date or bucket** — `m_loan_arrears_aging` is keyed on `loan_id` only, so "portfolio at risk" is a full scan *bounded by the portfolio and not by history*, which is the good news inside Fineract's design.

### 6.4 How to Read a Plan

**Rule 1: the plan is evidence; latency is not.** `EXPLAIN (ANALYZE, BUFFERS)` shows where the time went; a `Seq Scan` reading 40 million rows is not fixed by a bigger pool. **Rule 2: statistics are part of the plan.** The FINERACT-3430 changeset contains the clearest statement in the codebase:

> "PostgreSQL keeps statistics for the expressions of an index, but only ANALYZE collects them. Without these statistics the planner does not know how many clients a text matches, and it can select a slow plan for a text that matches most of the clients. **For a large table, autovacuum can start ANALYZE only after a long time. Thus Liquibase runs ANALYZE after it creates the indexes.**" — `db/changelog/tenant/parts/0301_add_client_text_search_trigram_indexes.xml`, read 31 December 2026

The PR's measured consequence of missing statistics: "the planner … estimated 960 rows for a text that matched all 3 million clients and the API call took **5.2 s instead of 1.8 s**" — a factor of three, with the index present. And the best benchmark this guide could find in the repository, from the same PR (PostgreSQL 18, 3 million clients, 1 million identifiers, API calls, median of 7, merged 2026-12-19):

| Query | Before | After (QueryDSL + trigram indexes) |
|---|---|---|
| text, 111 matches | ~3.4 s | **24 ms** |
| text, 11,000 matches | ~3.5 s | **41 ms** |
| text, 100,000 matches, spread across the table | ~3.4 s | 941 ms |
| text, no match | ~4.2 s | **12 ms** |
| text, 2 characters (index cannot help) | ~2.6 s | 2.8 s (unchanged JPA query) |

Read the last row before planning an index: the path is unchanged for short texts "because a trigram index cannot help a shorter text". A tuning win is always conditional on the predicate.

### 6.5 The Write Cost of an Added Index on a Hot Ledger Table

Illustrative, with assumptions shown: 500,000 active loans, 7 rows per loan per installment (§3.2), 12 installments a year → **≈ 42 million rows/year** across the growth tables, of which roughly two thirds are `m_loan_transaction`-shaped (≈ 28 M inserts/year, ≈ 2.3 M/month).

| Per added secondary index | Cost |
|---|---|
| Leaf entry per row | ≈ 16–24 bytes of index tuple; 1 leaf page touched per insert (plus splits) |
| New index pages per year | 2.3 M / ~350 entries per 8 KB page ≈ 6,600 pages ≈ **50–65 MB/year** |
| **WAL per insert** | one index record, ≈ 100–200 B → **≈ 0.3–0.5 GB/year** on top of the heap's |
| Buffer pressure | upper levels and hot leaves compete with the heap in `shared_buffers` |

The storage number is nothing. **What matters is the per-insert latency and the WAL volume**, because insert latency is on the interactive path's critical section (§2.2) and WAL is on your IOPS budget (§12.3). Four extra indexes on `m_loan_transaction` quadruple the index maintenance for that table. **The discriminator is the read:write ratio of the query shape, not the size of the table**: an index on a table receiving ~2.3 M inserts a month and queried by date once a month, for a report that could run on a replica, is a bad trade; an index that removes a sequential scan from the repayment path is a good one.

### 6.6 Database Specifics: PostgreSQL First, MySQL Deprecated

**Verify this before you plan: the database story changed, and three sources disagree.**

| Source | Says | Read |
|---|---|---|
| `architecture/persistence.adoc` | "**Fineract officially supports PostgreSQL.**" FSIP-9: "MySQL and MariaDB support exists and is deprecated -- it will eventually be removed entirely". Flyway to 1.6.x, Liquibase from 1.7.0. JPA with **EclipseLink**; "there are cases where the performance is a key element … therefore you can easily find native SQLs as well"; "there are places where entity relationships are configured with `EAGER` fetching strategy … the long-term goal is to use the `LAZY` fetching strategy for every single relationship" | 31 Dec 2026 |
| `fsip/fsip-009.adoc` | "FSIP-009: Standardize on PostgreSQL — Only support Postgres. Remove MariaDB and MySQL support." **Status: Accepted.** Motivation: "Leverage Postgres-specific features … sequences/identity columns for primary keys; **native table partitioning**; safer and more efficient transaction integrity support; **more advanced indexing options**" | 31 Dec 2026 |
| `application.properties` | `spring.datasource.hikari.driverClassName` default `org.postgresql.Driver`; `jdbcUrl` `jdbc:postgresql://localhost:5432/fineract_tenants`; `fineract.tenant.port` 5432 | 31 Dec 2026 |
| `appendix/properties-pool.adoc`, `properties-database.adoc` | Defaults `org.mariadb.jdbc.Driver`, port 3306, password `mysql` | **stale** |
| [fineract_database_models_guide.md](fineract_database_models_guide.md) §2.1 | "Primary engine: MySQL … PostgreSQL has been supported since the Liquibase migration era" | describes the 2022 snapshot |

The shipping code and the properties file are PostgreSQL; the appendix pages still document MariaDB defaults; the sibling database guide describes MySQL as primary because it was verified against the 2022 MariaDB snapshot. **Treat PostgreSQL as the target.** The repository still ships `docker-compose-mysql.yml` and `docker-compose-mariadb.yml` for tests.

PostgreSQL specifics (verified against the PostgreSQL 18 documentation, 31 December 2026): `max_connections` default "**typically 100**"; `superuser_reserved_connections` **3** ("the connection slots reserved by this parameter are intended as final reserve for emergency use"); `autovacuum_max_workers` **3** — **cluster-wide**, shared by every tenant database on that cluster; `autovacuum_naptime` 1 min; `autovacuum_vacuum_scale_factor` **0.2**; `autovacuum_analyze_scale_factor` **0.1**; thresholds 50/50; `autovacuum_vacuum_insert_threshold` 1000; `autovacuum_vacuum_max_threshold` 100,000,000.

Two derived conclusions, both load-bearing. **The scale factors are poison at ledger scale**: at 0.1, AUTOANALYZE on a 40-million-row table wants 4 million row changes first — the root cause of the §6.4 anecdote — so `ANALYZE` after any bulk load is mandatory, and you should set per-table storage parameters on the growth tables rather than raising global values. **`autovacuum_max_workers = 3` is shared across all tenant databases on the cluster**: in a 40-tenant estate, three workers vacuum forty `m_loan_transaction` tables — a sizing conclusion no single-tenant benchmark will surface.

**`fillfactor`**: ledger tables are append-only in practice (`m_loan_transaction`, `acc_gl_journal_entry` are never updated except reversal flags), so lowering fillfactor from the default 100 buys nothing there and costs storage. The tables that *are* updated in place — `m_loan` (`_derived` balances), `m_loan_repayment_schedule` (`*_completed_derived`), `m_loan_arrears_aging` (rewritten every COB) — are where a lower value (80–90) can trade space for HOT updates that avoid index writes; verify with `pg_stat_user_tables.n_tup_hot_upd`. **MySQL/MariaDB, if you are on it**: deprecated (§6.6). Note that the `dataSourceProperties` block in `application.properties` (`cachePrepStmts`, `rewriteBatchedStatements`, `useServerPrepStmts`, `useLocalSessionState`, `cacheResultSetMetadata`, `cacheServerConfiguration`, `elideSetAutoCommits`, `maintainTimeStats` — all verified present) is written for the MySQL/MariaDB driver and is inert on Postgres. Do not port it.

### 6.7 The Rule

**Measure with `EXPLAIN`, never "add an index because it is slow."** An index costs an insert on every write (§6.5); a plan can be wrong with the index present because statistics are missing (§6.4); and the index inventory is version-specific and moving (§6.2). The sequence is: capture the plan → identify the scan → check whether an index would be *selective* for the actual predicates → quantify the insert cost on that table → decide. Four steps, one of which is arithmetic.

---

## 7. Connection Pools, Threads and the JVM

### 7.1 The Connection Pool: Verified Keys and Defaults

Fineract is a Spring Boot application (plugin **4.1.1** at tag `1.16.1`, **4.1.4** on develop — verified in `build.gradle`) and its pool is **HikariCP**, configured through `spring.datasource.hikari.*`. Verified in `application.properties` (develop, 31 December 2026); values match `appendix/properties-pool.adoc` except where noted:

| Property | Default | Note |
|---|---|---|
| `…driverClassName` | `org.postgresql.Driver` | The appendix still says `org.mariadb.jdbc.Driver` — stale |
| `…jdbcUrl` | `jdbc:postgresql://localhost:5432/fineract_tenants` | **This is the tenants-registry pool** |
| `…minimumIdle` / `…maximumPoolSize` | **3** / **10** | |
| `…idleTimeout` / `…connectionTimeout` | 60000 / **20000** ms | The number in your 500s when the pool is exhausted |
| `…maxLifetime` / `…keepaliveTime` | 1800000 / 120000 ms | "Applies to the tenant store **and to the tenant connection pools**" (documented) |
| `…leakDetectionThreshold` | **0** (disabled) | |
| `…transactionIsolation` / `…autoCommit` | `TRANSACTION_READ_COMMITTED` / true | |
| `fineract.tenant.config.min-pool-size` / `max-pool-size` | **-1** / **-1** | Per-tenant keys present with deliberately negative defaults |
| `fineract.tenant.config.leak-detection-threshold` | 0 | |

**Flagged:** `-1` is plainly a sentinel meaning "not configured" and the natural reading is that each tenant pool falls back to the HikariCP values above (`maximumPoolSize = 10`, `minimumIdle = 3`). But neither `application.properties` nor the appendix documents the resolution rule, and I did not read the tenant-datasource builder. **Treat "each tenant pool defaults to 10" as an inference, verify it from `pg_stat_activity` on your own estate** (§10.5 gives the query). This is the most consequential unverified number in the guide (§17.2).

### 7.2 The Nested-Transaction Trap (Verified, and Widely Missed)

The project's own pool documentation opens with a warning that changes how you size the pool: "Size the effective tenant connection pool together with scheduler concurrency. Jobs such as Pay Due Savings Charges use `REQUIRES_NEW` transactions: if an enclosing transaction retains a connection, the inner transaction needs another connection from the same pool. For `N` concurrent callers each holding one connection and requesting one more, **at least `N + 1` connections are needed to avoid pool locking from this pattern alone** … **a one-connection pool cannot support this nested-transaction case.**" (`appendix/properties-pool.adoc`). Read it as arithmetic: a pool of size *P* serves at most **P − 1** concurrent callers if each opens a `REQUIRES_NEW` transaction while holding its outer connection. The strongest argument against "set the pool to 1 and let the database work": a one-connection tenant pool is **deadlocked by design** for those jobs.

### 7.3 Tomcat Threads and the Pool They Share

Verified defaults: `server.tomcat.threads.max` **200**, `threads.min-spare` 10, `max-connections` **8192**, `accept-count` 100, `max-keep-alive-requests` 100; context path `/fineract-provider`, port 8443, TLS on by default. Compare: **200 request threads, 10 connections per tenant.** Under load the shape is not "the database is slow": every thread takes a request and asks Hikari for a connection; ten get one; 190 wait; after `connectionTimeout` (**20,000 ms**) the waiter throws `SQLTransientConnectionException`; the API returns 500s after a 20-second hang, at a concurrency entirely within Tomcat's configured capacity. **200 threads over 10 connections is not a queue, it is a cliff.** The responses are to raise the per-tenant pool to a defensible number (§10) and to bound concurrency at the gateway — and to notice that the pool is **per tenant**, so 200 concurrent requests spread over 40 tenants is ~5 per tenant, which fits comfortably. **The concurrency argument is per tenant, not per JVM.**

### 7.4 The JVM: Version, Heap, Collector

**Verified:** the Gradle build requires a **Java 25 toolchain** — `languageVersion = JavaLanguageVersion.of(25)`, in `build.gradle` at tag `1.16.1` and on `develop`. Any statement elsewhere implying Java 17 is out of date. **Verified:** the repository ships **no heap or GC defaults** — `config/docker/env/fineract.env` contains exactly one line, `FINERACT_NODE_ID=1`; `config/docker/compose/fineract.yml` sets user, mounts, a 256 MB `/tmp` tmpfs and a healthcheck, no `JAVA_OPTS`; `application.properties` has no heap flag. **Heap sizing is entirely yours.**

**Flagged** (JDK behaviour, not re-verified this pass): a JVM in a container with a cgroup limit sizes max heap at about 25% of it unless told otherwise, and a server-class machine on a modern JDK defaults to **G1** (the default since JDK 9). So in a 4 GB container a default JVM claims ~1 GB heap — which can be *correct* (the database should get the memory to cache the ledger) but must be a decision: set `-XX:MaxRAMPercentage` explicitly and write down why. G1 is a reasonable default for an interactive ledger; ZGC/Shenandoah buy shorter pauses for throughput and headroom, legitimate on a large-heap COB instance and a poor choice for a small read instance. **Do not change the collector and call it tuning** — it moves *t_loan* only if GC pause time was a meaningful fraction of it, which you can check from GC logs first. The monolith's **memory floor** (derived) is a fixed cost per JVM carrying every module (`fineract-core`, `fineract-cob`, `fineract-command*`, `fineract-accounting`, `fineract-loan`, `fineract-savings`, `fineract-report`, `fineract-querydsl`, … — verified module list in `build.gradle`) plus JPA/EclipseLink, the tenant context, per-tenant connection metadata and the scheduler. That floor is the real reason to run 1 write + 1 manager + *N* batch workers + *M* read instances rather than one big instance: you pay the floor more times and get isolation. Budget it generously (a few GB of RSS before load, growing with heap and tenant datasources) — the exact figure is a measurement on your build.

### 7.5 Why "Pool > CPU" Is Usually Wrong

Connections cost memory on the database: "PostgreSQL sizes certain resources based directly on the value of `max_connections`. Increasing its value leads to higher allocation of those resources, including shared memory" (verified, PG 18 docs). A pool larger than the number of concurrent runnable statements does not increase throughput — it increases concurrency against the same cores and lock manager, and in a ledger most write contention is row-level locks on hot rows (`m_loan`, `m_loan_arrears_aging`), where more concurrency means more waiting. And the pool is per tenant, multiplied by tenant count (§10): a "safe" per-tenant pool of 30 across 40 tenants is 1,200 connections, twelve times a default `max_connections`. The defensible rule: **size the pool per tenant to the concurrency you actually expect for that tenant**, plus the `REQUIRES_NEW` headroom of §7.2, and check the sum against `max_connections` before you deploy.

### 7.6 The Read Replica: What It Fixes and What It Cannot

Verified properties: `fineract.tenant.read-only-name/-host/-port/-username/-password/-parameters` (env `FINERACT_DEFAULT_TENANTDB_RO_*`). From `deployment/instance-type.adoc`: "If the instance is read-only, the DataSource connection used for the tenant will be read-only. **If the instance is read-only and the configuration for the read-only datasource is not set, the application startup will fail.**" Instance types are `fineract.mode.read-enabled` / `write-enabled` / `batch-worker-enabled` / `batch-manager-enabled` (all default true); read on with write and batch off "runs in read-only mode" and disables event sending and receiving.

A replica **fixes** read APIs on read instances (the documented topology: "1 write and 1 batch instances and … multiple read instances with read replicas") and, if pointed there deliberately, reporting and BI scans (§11). It **cannot fix**: **reads inside a write transaction** — a command that writes then reads its own rows must use the primary, and replica lag is worst exactly during heavy write bursts, which here means COB; **batch** (COB writes); **the write path's own reads** (every validation that reads `m_loan` before writing it, including the inline COB path of §4.4); and the `m_loan`/`m_loan_arrears_aging` update storms, which are writes. A replica halves your read load and none of your write load. If "Fineract is slow" means "the COB takes ten hours", a replica is irrelevant.

---

## 8. Caching

### 8.1 The Caches Fineract Ships

**Verified** in `application.properties` (develop, 31 December 2026):

| Property | Default | Meaning |
|---|---|---|
| `fineract.cache.default-template.ttl` | **1m** | Default time-to-live |
| `fineract.cache.default-template.maximum-entries` | **1000** | Default per-cache entry cap |
| `fineract.cache.custom-templates.userTFAccessToken.ttl` / `.maximum-entries` | 2h / 10000 | A named, longer-lived cache |
| `fineract.jpa.expressionQueryCacheMaxSize` | 20 | "0 = disable the cache; >0 = eagerly create it with that size" |
| `fineract.jpa.updateCallCacheMaxSize` | 10 | Same comment |

The default cache is deliberately **short-lived (60 s) and small (1,000 entries)** — a *correctness* default for configuration data that changes rarely but changes; anything you rely on being cached longer than a minute is not cached. And the official documentation for these keys is a placeholder: `appendix/properties-cache.adoc` (read 31 December 2026) has a table whose every cell is literally `Column 1, row 1` / `TBD`, so the *names and defaults* are verified from the properties file while the *which-caches-exist* semantics could not be verified (§17.2). The umbrella guide's §10.3 characterises Fineract's caching as "Spring cache abstraction (per-tenant caches for configuration lookups)" — the right characterisation: the caches are for **configuration lookups** (products, offices, currencies, codes, accounting mappings), not for balances or transactions.

### 8.2 Why Caching a Balance Is Wrong in a Ledger

**Fineract already caches them** — the `_derived` columns on `m_loan` *are* the cache ([fineract_database_models_guide.md](fineract_database_models_guide.md) §5.1), so an application-level cache is a **third copy** and the third copy is the one that diverges. **The events that change a balance are broad**: maker-checker approval, a backdated transaction (the business date model of §4.1 explicitly permits a transaction for a prior business date), a reversal (`is_reversed` flags rather than deletes, so the balance moves *back*), a write-off, a reschedule, an inline COB (§4.4), a catch-up run — a cache invalidated on "transaction posted" is wrong on at least one of those paths. **The business date is transactional context**: a cached balance is a balance *as of some business date*, and the business date can be advanced, rolled back by a catch-up, or set by an operator, so a cache keyed only on `loan_id` has no date in its identity. **Tenant isolation lives in a `ThreadLocal`** (the tenant is resolved per request from the `Fineract-Platform-TenantId` header — [fineract_database_models_guide.md](fineract_database_models_guide.md) §2.1), so a JVM-wide cache keyed without the tenant identifier is a **cross-tenant data leak**, not merely a stale read. Caching configuration is different: it changes rarely, via an API you control, and a 60-second TTL bounds the damage.

### 8.3 Invalidation on Configuration Change

The existing caches are invalidated by TTL and, for configuration lookups, by the module that owns the lookup. For anything you add: **invalidate on the write, with TTL as the backstop** — relying on a one-minute TTL means a minute of wrong product data after an interest-rate change on a live product, which is a *money* bug, not a latency bug. And **never widen a TTL to improve a latency measurement without re-running the money tests**: the default is 60 seconds for a reason that is not performance.

### 8.4 "Restart Is a Cache Flush"

Three specific reasons, all verified. **The scheduler may resume itself**: `fineract.job.reset-scheduler-on-bootup-enabled` defaults to **`true`**, and the docs explain that "`POST /scheduler?command=stop` suspends the scheduler of a tenant (`scheduler_detail.is_suspended`) … so **a restart silently starts the scheduler that was stopped**" — set it `false` *before* you need it. **A restart is a cold start where warm caches were a small win**: the default caches are 60 seconds and 1,000 entries, nearly cold by construction, so you are restarting a multi-GB JVM to clear a cache that would have expired before the JIT re-warmed. **In a multi-tenant estate a restart is N tenants' worth of disruption** — every open partition, every in-flight command, every tenant's connection metadata rebuilt — and with the instance types of §7.6, restarting the write instance does not restart the read instances, so "restart to flush" does not even flush consistently. The remedy for a genuinely wrong cache is a targeted invalidation, not a restart.

---

## 9. Partitioning and Archival

### 9.1 The Table Sizes That Justify Partitioning

Partitioning is not free: it changes the primary key (§9.2), forces every referencing FK to change, and multiplies catalogue objects.

| Table | Partition when | Why |
|---|---|---|
| `m_loan_transaction` | When a date-range query reads a large fraction of the table *and* lifetime history is several years — tens of millions of rows and growing, with date-bounded predicates | Date-bounded access is the one common predicate the shipped indexes cannot serve (§6.1) |
| `acc_gl_journal_entry` | Similarly; the journal-entry-aggregation docs say "Consider partitioning large journal entry tables by date" | GL queries are almost always date-bounded |
| `m_loan_repayment_schedule` | Rarely — accessed by `loan_id`, which is indexed, and a closed loan's schedule is never read again except for history | Only helps if you drop partitions; dropping them is archival (§9.3) |
| `m_loan`, `m_loan_arrears_aging` | **No** — one row per loan, accessed by `id`, and arrears is *rewritten for every loan every COB* | Would spread a rewrite storm across partitions for no read benefit |

Fineract's own plans anticipate partitioning — FSIP-009 lists "**native table partitioning**" among the reasons to standardise on PostgreSQL (verified, §6.6) — but **Fineract ships no partitioning**: no `PARTITION BY` appears in the schema, and the schema material lists no partitioned tables. Partitioning a tenant database is a **site modification you own**, and one a future Liquibase changeset may collide with.

### 9.2 What to Partition On, and the Caveat That Bites

Candidates in order: **date** (`transaction_date` / `submitted_on_date` on `m_loan_transaction`; the posted date on `acc_gl_journal_entry`) — aligns with the predicates, with the business-date model (§4.1, one partition per business day or month) and with retention; **office** (`office_id` is an indexed column on both tables, verified) — aligns with branch reporting but not with COB's per-loan access pattern; **product** — reachable only through `m_loan`, the weakest candidate and the one most likely to need a schema change.

**The caveat, verified against the PostgreSQL 18 documentation (§5.12.2, read 31 December 2026):** "To create a unique or primary key constraint on a partitioned table, the partition keys must not include any expressions or function calls and **the constraint's columns must include all of the partition key columns.**" Apply it to `m_loan_transaction`: its primary key today is **`id` alone**; partition by `transaction_date` and the primary key **must become (`id`, `transaction_date`)** — or you drop the primary key, which you should not do on a ledger table. And **eight tables carry a foreign key to `m_loan_transaction.id`** (verified from the SchemaSpy children list): `acc_gl_journal_entry.loan_transaction_id`, `m_account_transfer_transaction.from_loan_transaction_id` and `.to_loan_transaction_id`, `m_guarantor_transaction.loan_transaction_id`, `m_loan_charge_paid_by.loan_transaction_id`, `m_loan_collateral_management.transaction_id`, `m_loan_transaction_repayment_schedule_mapping.loan_transaction_id`, `m_note.loan_transaction_id`. Under declarative partitioning **each of those FKs must also carry the date column** to reference the composite key — a schema change across eight tables in a schema owned by Liquibase changelogs. And every query joining on `loan_transaction_id` must supply the date for partition pruning, or it scans all partitions. This is the honest cost of the strongest lever, and it is why §9.3 matters more than §9.1 for most banks.

### 9.3 What Fineract Provides for Archival

Verified by absence (a weak form of evidence, flagged as such): the 2022 `fineract_default` table list (222 tables) shows **no archive table family** — no `m_loan_archive`, no `*_hist`/`*_archive` pages in the sections read. The only closing mechanisms are the status changes on `m_loan` (`CLOSED_OBLIGATIONS_MET` 400, `CLOSED_WRITTEN_OFF` 500, `CLOSED_RESCHEDULE_OUTSTANDING_AMOUNT` 600 — [database guide](fineract_database_models_guide.md) §5.1) and the COB bookkeeping column `last_closed_business_date`. Archival is **a project you build**: select closed loans whose last activity is older than the retention threshold; copy their rows in `m_loan_transaction`, `m_loan_repayment_schedule`, `…_repayment_schedule_mapping`, `m_loan_installment_charge` and the associated `acc_gl_journal_entry` lines into an archive schema or database; delete from the live tables in FK-safe order (the schema ships **`deletionOrder.txt`** at `fineract.apache.org/docs/database/deletionOrder.txt`, described in the SchemaSpy header as "Useful for purging data from databases" — read 31 Dec 2026); leave the `m_loan` row in place, or archive it too and accept that the loan's history disappears from the API. Two things make it harder than it reads: the loans must be **closed**, a business state and not a date; and deletions must respect every FK, which is why `deletionOrder.txt` exists.

### 9.4 Audit Rows Are Not Deletable

`m_portfolio_command_source` (21 columns, 9 indexes — verified) records deliberate change: `action_name`, `entity_name`, `resource_id`, `maker_id`, `checker_id`, `made_on_date`, `checked_on_date`, `processing_result_enum` ([database guide](fineract_database_models_guide.md) §8). It is the maker-checker and audit trail, and regulatory retention in a bank is set by the regulator and the audit committee, not by storage cost: **do not delete these rows** — if the table becomes a performance problem, note that it already has good indexes on `made_on_date` and `checked_on_date`, so bound your queries by date. Watch the audit-adjacent switches too: `fineract.loan.status-change-history-statuses` defaults to `NONE` — verified, with the properties file's comment "\"NONE\" disables the feature and no entries will be created, \"ALL\" enables the feature for all loan statuses" — so turning it to `ALL` on a large portfolio adds a row on every loan status transition. And remember that Fineract reverses by flagging (`is_reversed`) rather than deleting, with the command journal holding the who and why: an archival project that deletes these rows has deleted the evidence that the ledger was ever correct.

### 9.5 "Archival Is Not a Performance Feature"

Stated as a position. **Archival shrinks the table; it does not speed up the loan** — an archived loan's detail screen leaves the database and a live loan's screen is exactly as fast as before; what improves is the *scan-bound* workload (date-range reports, index height by a little). **Archival does not improve COB throughput** when the candidate set is "loans one day behind" (§4.3): the batch visits active loans and archival removes closed ones, which are not in the candidate set — a 500,000-loan portfolio with 1.5 million lifetime loans archives a million of them and the COB is **unchanged**. This is a common and expensive misunderstanding. And **the archival cost is paid once and wrongly** if the retention rule is wrong: deleting is not reversible the way a code change is. Where archival *is* the right answer: when `EXPLAIN` shows a sequential scan over a table that is mostly closed loans, when the index working set no longer fits in `shared_buffers`, and when `pg_total_relation_size` grows faster than the cohort model of §3.2 predicts. Those are measurements, and §3.5 tells you how to take them.

---

## 10. Multi-Tenancy and the Pool Arithmetic

### 10.1 One Database per Tenant Is the Model

Fineract's tenant isolation is at the database level — the sibling guide's ground ([apache_fineract_guide.md](apache_fineract_guide.md) §10) and [fineract_database_models_guide.md](fineract_database_models_guide.md) §2.1: one schema per tenant, the same DDL N times, **no `tenant_id` column anywhere**; the registry `fineract_tenants` holds table `tenant_server_connections` mapping each tenant identifier to its connection (host, port, database, credentials) and its timezone; requests carry the tenant in the `Fineract-Platform-TenantId` header. What this guide adds is the consequence nobody puts in a slide: **the pool is created per tenant, per JVM.**

### 10.2 The Pool Arithmetic

Verified inputs: the **tenants registry** is a single Hikari pool (`spring.datasource.hikari.*`, default `maximumPoolSize` 10) pointed at `jdbc:postgresql://localhost:5432/fineract_tenants`; **each tenant** gets its own pool sized by `fineract.tenant.config.max-pool-size` / `min-pool-size`, default `-1` (inferred to mean "inherit 10 / 3" — §7.1, flagged); `maxLifetime`/`keepaliveTime` apply to "the tenant store **and the tenant connection pools**", confirming the per-tenant pool exists as a distinct object; and **each running instance** (write, batch manager, batch workers, read instances) has its own pools, because each is a JVM. So for **T** tenants and **J** instances:

```
connections_max  ≈  J × ( 10 + T × pool_per_tenant )
connections_idle ≈  J × T × min_per_tenant
```

| Tenants | Instances | Max connections | Idle floor (min-idle 3) |
|---|---|---|---|
| 1 | 1 | 20 | 3 |
| 40 | 1 | 410 | 120 |
| 40 | 3 (write + batch + read) | **1,230** | 360 |
| 50 | 1 | 510 | 150 |
| 200 | 1 | **2,010** | 600 |
| 200 | 3 | **6,030** | 1,800 |

Compare that with PostgreSQL's shipped `max_connections` default of "**typically 100**" (verified, PG 18 docs). **A forty-tenant estate on one JVM, with default settings, already wants 410 connections against a database that ships expecting 100**; at 200 tenants you are at 2,010, and the number is a product of three settings you chose. Three conclusions: **set `fineract.tenant.config.max-pool-size` explicitly** (leaving it at `-1` and inheriting 10 is a decision by default: at 200 tenants, a pool of 4 is 800 connections, a pool of 2 is 400); **count the instances, not just the tenants** — the read instances each hold their own per-tenant pools against the replica, so a 40-tenant estate with three read instances has 1,200 connections to the *replicas* even though the primary sees 410, and reads scale out and then fail to connect; **`min-pool-size` is the idle floor** — 200 tenants × 3 idle connections is 600 connections held by tenants with no traffic today, and each costs the database a process and a slot (§7.5).

### 10.3 Tenant-per-Region

Because `tenant_server_connections` stores host/port per tenant, you can place tenants on different database servers — even different regions ([apache_fineract_guide.md](apache_fineract_guide.md) §10.2) — and the arithmetic above becomes per-region. The costs, which the sibling guide does not enumerate: **one registry** — `fineract_tenants` is a single pool to a single database, so if the registry is in region A and a tenant's database in region B, a Fineract instance in region C makes at least two round trips per tenant resolution (how often the registry is queried per request versus cached I did not verify — §17.2 — and that is the number that decides whether cross-region tenancy is viable); **no cross-tenant transaction**, inherent to database-per-tenant and worse the more regions you span; and **the operational count compounds** — regions × tenants × instances, in connections and in monitoring.

### 10.4 The Shared-Schema Alternative, and Why Fineract Does Not Do It

The obvious fix for the connection arithmetic is a shared schema with a `tenant_id` column: one pool, one database, connections independent of tenant count. Fineract does not offer it, for architectural reasons ([database guide](fineract_database_models_guide.md) §2.1: "one schema per tenant, **no `tenant_id` column pollution**"): **per-tenant schema evolution** (each tenant is migrated independently by Liquibase and can sit on a different version during a rolling upgrade — a shared schema has one version); **per-tenant restore** (restoring tenant A to yesterday is a database restore today, and data surgery in a shared schema); **per-tenant timezone, locale, chart of accounts and product catalogue**, all living inside the tenant's schema; and **blast radius** — a shared schema makes every query, plan and lock global, and in this system `m_loan_arrears_aging` is rewritten for every loan every COB (§3.1), which on a shared schema is one table with T × L rows in it. The honest trade: Fineract chose isolation over connection efficiency and you pay in connections. If your constraint is `max_connections`, the answer is a smaller per-tenant pool; if the constraint is that one PostgreSQL cluster cannot hold 2,000 connections, the answer is tenant-per-region — which is what the model was designed to allow.

### 10.5 The Connection-Exhaustion Failure Mode

In the order the operator sees it: **(1)** PostgreSQL reaches `max_connections` — new connections are refused ("FATAL: sorry, too many clients already"), and once only the reserved slots remain only superusers can connect (verified, PG 18: `superuser_reserved_connections` default 3, "intended as final reserve for emergency use"), so your DBA gets in and ordinary tenants do not; **(2)** Hikari cannot grow a pool — a new tenant's first request tries to create a connection and fails, so the symptom is "tenant 37 is broken", not "the database is full"; **(3)** existing pools hold what they have — Hikari will not shrink below `minimumIdle`, and eviction only happens at `idleTimeout` (60,000 ms), so recovery takes up to a minute per pool; **(4)** `connectionTimeout` (20,000 ms) turns it into latency, so p99 goes from milliseconds to 20 seconds and *then* to errors, which looks like "Fineract is slow" (§7.3) when the database is out of slots.

```sql
SELECT datname, state, count(*) FROM pg_stat_activity GROUP BY datname, state ORDER BY 3 DESC;
SELECT usename, count(*) FROM pg_stat_activity GROUP BY usename ORDER BY 2 DESC;
SHOW max_connections;
```

Run that during business hours and during COB. If per-tenant counts sit at the pool maximum, the pool is a real constraint; if most sit at the `minimumIdle` floor, the pool is a connection-slot tax you can reclaim.

---

## 11. The Reporting Path

### 11.1 Fineract's Own Reporting Surfaces

**Verified** from the schema snapshot and the repository: **`stretchy_report`** / `stretchy_parameter` / `stretchy_report_parameter`, where `stretchy_report` has `report_name`, `report_type` (VARCHAR 20), `report_subtype`, `report_category`, **`report_sql` TEXT(65535)**, `core_report`, `use_report`, `self_service_user_report` — **a report is a stored SQL string executed at runtime against the OLTP database**; **`m_report_mailing_job`**, `scheduled_email_campaign` and `sms_campaign` (verified FK children of `stretchy_report`) — reports are **scheduled jobs**, running in the scheduler alongside COB; the **`fineract-report`** module (in `build.gradle` at tag `1.16.1` and on develop); the sanctioned pre-aggregation **`m_journal_entry_aggregation_summary`** with its `JRNL_AGG` job and tracking table; and report export (`fineract.report.export.s3.enabled=false`, `…s3.bucket=`, verified).

Note what is **not** there. `fineract-report/dependencies.gradle` (read 31 December 2026) has Spring Web, Jersey multipart, Guava, Gson, Jackson path, Swagger annotations, Retrofit, Springdoc, MapStruct, Resilience4j and JPA **with `org.hibernate` excluded** plus EclipseLink — and **no JasperReports dependency**. The classic Fineract reporting story (Table / SQL / Jasper / Pentaho report types with an external report service in `c_external_service`) belongs to older versions; the snapshot still shows `c_external_service` and `c_external_service_properties`, and `report_type` can still carry a non-SQL type. **Whether Jasper or Pentaho is a supported report engine on 1.16.1 could not be verified** — flagged, and recorded in §17.2 alongside the sibling's claim of a "separate reporting database connection" in `tenant_server_connections`, which the current configuration (a **read-only** datasource, §7.6) does not describe.

### 11.2 Why a BI Query on the Primary Takes the Interactive Path Down

The mechanism is more specific than "the database is busy", and it is arithmetic on verified defaults: a report is `report_sql` — arbitrary SQL — executed through the same tenant datasource as every API call; **a running report holds one of the tenant's pool connections for its entire duration**, so at the default pool of 10, **three concurrent reports remove 30% of that tenant's interactive connection capacity**, and a four-minute report holds its connection for four minutes; with 200 Tomcat threads queued behind 7 remaining connections (§7.3) the report has not made the database slow, it has made the *queue* longer, which is different and worse. And the report's scan reads pages that are in `shared_buffers`, **evicting the working set of the hot indexes** (§6.1), so the ledger's own reads start missing the buffer cache. That is the "it was fine until finance ran the portfolio report" incident. The second-order effect is worse in a multi-tenant estate: the report holds a *tenant* connection but consumes a *cluster* `autovacuum_max_workers` (§6.6) and a *cluster* `max_connections` slot (§10.2), and competes for the IOPS COB needs that night.

### 11.3 The Two Correct Patterns

**Pattern A — read replica.** Give reporting its own Fineract read instance (or its own read-only credentials, if the BI tool queries directly), pointed at the replica via `fineract.tenant.read-only-*` (§7.6). Costs: **freshness** — the replica lags, and the lag is worst during COB, exactly when someone wants a report "after the run"; **reports that must be exact-as-of-now** cannot use it (reconciliations, position checks, anything compared to a live balance); **coverage** — every tenant needs a replica, 40 tenants means 40 more databases and 40 more pools per read instance (§10.2); **writes inside reports** are prohibited, and a report that calls a write API (some do, to "refresh" a summary) fails on a read-only datasource by design.

**Pattern B — a reporting database.** Extract (logical replication, CDC, or the external-events stream — `fineract.events.external.enabled=false` by default, verified) into a warehouse or read-model and run BI there. Costs: a pipeline to build and own, a freshness contract to define, and the risk that the extract becomes the load. Benefit: the largest scans of the month (§2.3) never touch the ledger's buffer cache, pool or IOPS again — and the 40-tenant extract is one pipeline instead of 40 replicas.

### 11.4 The Rule

**Reports are not the core's job.** A ledger core's contract is to post transactions correctly and close the day on time. A `report_sql` column of type TEXT(65535) is an invitation to make the core do work it was never sized for. The defensible architecture is that the core answers "what is the state of account X" and the reporting layer answers "what happened to all accounts between A and B", from data copied out of the core by a route the core does not depend on. The product already provides the precursor: the journal entry aggregation summary exists because "aggregate the GL for all accounts and dates" is too expensive to ask of the ledger directly.

---

## 12. Sizing the Host

### 12.1 Three Envelopes

| Envelope | Set by | The number that sizes it |
|---|---|---|
| **CPU** | Interactive concurrency (real, not configured) + COB workers | vCPU per JVM; **one batch worker = one vCPU at least, and a worker cannot parallelise a partition** (§5.1) |
| **Memory** | JVM heap + off-heap + the database's cache | Heap per JVM × instances; `shared_buffers` and the index working set on the database |
| **IOPS / storage** | Write amplification × rows + WAL + backups | Rows inserted per day (§3.2), WAL bytes per row, the backup window (§12.5) |

The envelopes couple in one direction that matters: **the memory envelope buys you the CPU envelope.** `shared_buffers` holds the hot indexes; if it does not, every insert pays an IOPS and both *t_loan* and p99 rise. Filling every GB of the host with JVM heap and leaving the database nothing is the most common way to make Fineract slow.

### 12.2 A Sizing Table, With Every Assumption Stated

**Illustrative arithmetic, not a product recommendation.** Each assumption is a number you should replace with your own measurement.

| Assumption | Illustrative value | How to measure |
|---|---|---|
| Active loans closed per COB, *L_active* | 500,000 | `SELECT count(*) FROM m_loan WHERE status_enum = 300` plus the COB candidate filter |
| Per-loan COB time, *t_loan* | **40 ms** | §5.2 — your COB wall clock × W / L_active |
| Batch workers *W*; COB window | 2; 4 h (20:00–00:00) | your deployment and business day |
| Pool per tenant *P*; concurrent requests per tenant | 10 (§7.1 default); 20 | your setting; gateway metrics at peak |
| vCPU per batch worker JVM; heap per JVM | 4; 4 GB | your own benchmark |
| Rows per loan per installment; bytes per row | 7.5 (§3.2); 300 B (§3.3) | monthly `count(*)` and `pg_total_relation_size` deltas |

| Envelope | Arithmetic | Illustrative answer |
|---|---|---|
| COB wall clock | `500,000 × 0.040 s / 2` = 10,000 s | **2.78 h** — fits a 4 h window with ~1.2 h margin |
| Batch vCPU / heap | 2 workers × (4 vCPU, 4 GB) | **8 vCPU, 8 GB** |
| Write instance | p99 at 20 concurrent per tenant; pool-bound, so CPU is not the constraint | **4–8 vCPU, ~8 GB RSS** |
| Database memory | `shared_buffers` + OS cache must hold the hot index leaves of §6.1 | **2–4× the hot index size** |
| Rows/month; storage/year | 3.75 M rows; 45 M rows/year × 300 B | **~3.75 M/month; ~13.5 GB/year** |
| WAL | 45 M rows × ~200 B | **~0.9 GB/month** on top of heap writes |

Two notes on reading it. **The CPU column is the least interesting** — the 10-connection default pool means interactive CPU is rarely the constraint, which is why §7.3 calls 200-over-10 a cliff and not a bottleneck. **The storage column is the one that fails a business case**: 13.5 GB a year sounds trivial until the 36-installment cohort of §3.2 and a weekly product multiply it, and until you add WAL, replicas and the 40 tenants of §10.2.

### 12.3 IOPS and Storage: Write Amplification

One repayment writes ~7 rows (§2.2) across up to 5 tables, each with 3–5 indexes — on the order of **20–30 index-maintenance operations per user action**. At 500,000 loans with monthly installments the *average* write rate is low (3.75 M rows a month ≈ 1.4 rows/s), but the **peak is the COB**, where all of it happens in a couple of hours, in 100-loan chunks, in transactions. So the IOPS envelope is sized by `rate of COB writes × write amplification`, plus WAL, plus checkpoints — and **if you have one batch worker you cannot use more than one worker's worth of database IOPS**: adding IOPS without adding workers changes nothing; adding workers without IOPS makes *t_loan* worse. That pair is the practical form of "the second half is where the constraint lives": **CPU, IOPS and workers must be raised together or not at all.** The observable signal that you got it wrong is that adding a worker does not reduce `T_wall` — at which point the database, not the JVM, is the parallel bottleneck.

### 12.4 The Growth Re-Check Cadence

| Frequency | What to record | Trigger to act |
|---|---|---|
| **Monthly** | Row counts and sizes of the §3.1 tables (§3.5 SQL); `n_tup_ins` / `n_tup_upd` | A month-over-month jump not explained by new loans |
| **Monthly** | COB wall clock per job, per tenant (the run history; the jobs guide §10) | Wall clock up 10% twice in a row at flat portfolio → *t_loan* is rising |
| **Quarterly** | `L_active × t_loan / W` against the window; re-derive *t_loan* | Projected wall clock within 20% of the window |
| **Quarterly** | Per-tenant connection counts (`pg_stat_activity`) against the pool settings | Any pool at its maximum during normal load |
| **Annually, or on any product launch** | The §3.2 model with the *current* product mix | A weekly-installment or multi-charge product changes the slope |
| **Every upgrade** | The §14.5 before/after benchmark | Any regression in *t_loan* or p99 |

A sizing exercise is a measurement with a date on it, and the date expires at the rate the portfolio grows.

### 12.5 The Backup Window Is Part of Sizing

Backups compete with everything else the host does, and in Fineract they are unusually awkward: you must back up **`fineract_tenants` and every tenant database** ([apache_fineract_guide.md](apache_fineract_guide.md) §11.5), and the registry points at the tenant databases, so the pair is only consistent at a common point. Illustrative: 1.0 TB of total tenant data at 100 MB/s compressed dump throughput (500 GB/h) is a **~2 h** naive full-dump window — against a 4 h COB window, with month-end reporting on the same night. That is the argument for the pattern the siblings already recommend: a **physical base backup plus WAL archiving** (point-in-time recovery) taken from a replica, so "the backup" is continuous rather than an event and the nightly job is a small incremental plus a restore drill. Whichever you choose, put it in the sizing table as an IOPS and window consumer — and remember that in a 40-tenant estate the backup window is 40 times the largest tenant's, not one tenant's.

---

## 13. Load Testing and the Benchmark Discipline

### 13.1 What to Measure

Four numbers and no others. **p50 and p99 of the interactive APIs at a stated concurrency, per tenant** — not average, not throughput alone, and always with the concurrency attached: "Fineract handles 500 requests per second" is unfalsifiable; "`POST /loans/{id}/transactions?command=repayment` is p99 380 ms at 20 concurrent requests per tenant with a pool of 10" is a measurement. **COB wall clock at a stated portfolio**, plus the *L_active* it processed and the *W* it ran with — from these three *t_loan* is derived (`T_wall × W / L_active`), and that is the number you carry into every future sizing. **The slope per 100k loans** — run the batch at two portfolio sizes or two tenants of different size and divide the difference: the slope is `100,000 × t_loan / W` seconds, the intercept is fixed overhead, and a slope plus an intercept predicts the next year where a single measurement does not. **The row counts** of the §3.1 tables at test time: a benchmark without its dataset's row counts is not reproducible and not comparable next quarter.

### 13.2 The Instruments

JMeter or k6 against the REST API (external, not shipped) for the interactive envelope, driven with the same tenant header your channels use. Fineract's own Micrometer registry: `management.prometheus.metrics.export.enabled=true` by default, exposure includes `health,info,prometheus`, and `management.metrics.web.server.max-uri-tags=1000` (the Boot default of 100 is raised deliberately because "it is below the number of API endpoints"). **Enable the histogram first**: `management.metrics.distribution.percentiles-histogram.http.server.requests` defaults to **`false`**, and without it Prometheus gives averages and counts — **no p99**. That one line is the difference between a latency measurement and a latency guess; note also that 1,000 URI tags × every metric is real heap and real scrape volume. Tracing and OTLP export are off by default (`management.tracing.enabled=false`, `management.otlp.metrics.export.enabled=false`). The Spring Batch state tables and `job_run_history` give the COB wall clock per job per run, and `m_journal_entry_aggregation_tracking` records `records_processed`, `start_time`, `end_time`. A JMH plugin is declared in `build.gradle` at both `1.16.1` and develop (`me.champeau.jmh` 0.7.3) — upstream micro-benchmarks of algorithms, not of the REST path. **What I did not find** (flag): a shipped HTTP load-test harness in the module list — the modules are test and integration suites (`integration-tests`, `fineract-e2e-tests-core/runner`, `twofactor-tests`, `oauth2-tests`), functional rather than load.

### 13.3 Test on Your Data Volume and Your Product Configuration

**A Fineract benchmark run on the demo dataset measures the demo dataset.** Data volume: the planner chooses plans by statistics (§6.4), so a 10,000-loan dataset is index-driven and a 40-million-row `m_loan_transaction` is not — a benchmark at 1% of production volume is a benchmark of a different system. Product configuration: §3.4 — installment-level charges, accrual per loan, interest recalculation and the installment frequency multiply both storage and *t_loan*, and Fineract's own COB steps are configurable per tenant (`m_batch_business_steps`), so a tenant with `LOAN_INTEREST_RECALCULATION` enabled has a materially different *t_loan* from one without; a benchmark on a tenant with no business steps enabled measured the framework, not your batch. Tenant count: §7.3 and §10.2 — 200 threads against 10 connections behaves differently when 40 tenants are resolving datasources than when one is. And the concurrency you expect, including the branch network at 09:00, the COB at 20:00, and — if you can simulate it — both at once.

### 13.4 The Benchmark Discipline: Copy the Project's Own Best Example

PR #7261 (FINERACT-3430, merged 2026-12-19) is the best-documented performance change in the repository this pass, and its *method* is worth copying more than its result: it states the dataset ("PostgreSQL 18, 3 million clients (1 million identifiers)"); the access path ("through the API", not psql); the repetition and statistic ("median of 7 calls"); the baseline caveat, unprompted ("'Before' is the old count + page query in psql, measured on an earlier data set of the same size, **so compare it only roughly**"); where the result degrades (the 100,000-matches rows, with an explanation: "the time depends on where the rows are"); and where the change does not apply ("2 characters → 2.8 s (JPA query, unchanged)"). That is the standard: a benchmark that does not state version, dataset, method, statistic and the conditions under which it fails is an anecdote.

### 13.5 What a Benchmark Cannot Tell You

**How it scales to 10× your portfolio** — you measured a point on a slope, not the slope. **What happens at month-end** — batch and reporting on one database is a different system from either alone (§2.3). **What an upgrade will do** — a new Liquibase changeset can add a business step to Loan COB and change *t_loan* without touching your code (§14.3). **What 40 tenants will do** — pool arithmetic, autovacuum workers and `max_connections` are cluster-level (§6.6, §10.2) and a single-tenant benchmark cannot see them. **Whether your failure mode is latency or rejection** — a benchmark that records only latency misses the 409s of §4.4 and the 500s of §7.3, which are what users actually experience. **And whether the result matters** — if COB has three hours of margin and p99 is 300 ms at 20 concurrency, the benchmark's most important finding is that you should stop benchmarking.

---

## 14. Upgrades as a Performance Event

### 14.1 Every Upgrade Runs Liquibase

**Verified** (`architecture/persistence.adoc`): Flyway was used up to 1.6.x; **from 1.7.0 the schema is managed by Liquibase**, with database-specific changesets gated by Liquibase contexts — `mysql`, `postgresql`, `tenant_store_db`, `tenant_db`, and `initial_switch`, which is "a technical context and should *NOT* be used". Liquibase's bookkeeping lives in `DATABASECHANGELOG` (1,034 rows in the 2022 snapshot — a proxy for how many changesets a tenant database has accumulated). `spring.liquibase.enabled` defaults to **`true`** and only **write** instances migrate ("Liquibase data migration is allowed only for write instances", `deployment/instance-type.adoc`); the sibling guide's §11.2 covers the `liquibase-only` profile that makes this a deliberate step. `fineract.liquibase.skip-changesets` takes entries as `<FILENAME>::<ID>::<AUTHOR>`, marks them `MARK_RAN`, "applies to the tenant store and to all tenants", and carries a pointed caution: **"Do not remove a changeset from the list to make Liquibase run it. Liquibase does not run a changeset that has the `MARK_RAN` status."** A skipped migration is a permanent decision, and a later changeset that depended on it will fail.

### 14.2 Changesets That Change Performance

Not hypothetical. `0301_add_client_text_search_trigram_indexes.xml` (develop, read in full 31 December 2026) is a **performance changeset**, and it does all of this — a DBA should expect any of it on any upgrade: `CREATE EXTENSION IF NOT EXISTS pg_trgm`, guarded by a precondition checking the extension is available *and* installable (it is trusted, so a database owner without superuser can create it) with `onFail="CONTINUE"` so a database that cannot install it **skips the change and retries at the next start**; five `CREATE INDEX CONCURRENTLY IF NOT EXISTS … USING gin (lower(col) gin_trgm_ops)` on `m_client` (4) and `m_client_identifier` (1) — `CONCURRENTLY` means **no write block** but takes longer and cannot run in a transaction (the changesets are marked `runInTransaction="false"`); and `ANALYZE m_client; ANALYZE m_client_identifier;` to refresh statistics so the planner will actually choose the new indexes — the §6.4 lesson as code. The general lesson: **an upgrade can add an index, an extension, a table and an `ANALYZE` to a table you care about, and you find out at upgrade time unless you read the changesets first.** The project's index-PR history is in §6.2.

### 14.3 An Upgrade Can Change the COB Without Changing Your Code

The strongest evidence in this pass. `0304_add_missing_loan_cob_business_steps.xml` adds **six business steps** to `LOAN_CLOSE_OF_BUSINESS`. Per the documentation: it adds a step only if the job does not have it; "If Loan COB did not run, the upgrade adds the steps. This is the condition of each new tenant"; "If Loan COB ran, the upgrade does not change the steps". And the steps do real work on the first run — `ACCRUAL_ACTIVITY_POSTING` "adds each missing accrual activity transaction for all installments that are due on or before the COB date"; `CAPITALIZED_INCOME_AMORTIZATION` and `BUY_DOWN_FEE_AMORTIZATION` add "one amortization transaction for the full amount that is not yet amortized up to the COB date"; `LOAN_INTEREST_RECALCULATION` recalculates interest. The same changelog makes five separate jobs inactive on a new tenant because their work moved into COB, and makes Loan COB active. Read that as performance: **an upgrade can add a one-off backfill of unbounded size to your next COB, and can move five jobs' worth of work into the batch.** A COB that took 2 hours can take 10 on the first run of the new version, once, because of a backfill — and then settle at a higher steady state because the work moved rather than disappeared. Mitigation, cheap: before any upgrade record `GET /jobs/LOAN_COB/steps`; read the changelog parts for changesets touching `job` or `m_batch_business_steps`; and run the first post-upgrade COB with the window open, monitored like a batch you have never run before — because in a real sense you haven't.

### 14.4 The Upgrade-Window Arithmetic, and One Verified Bottleneck

**Tenants are migrated sequentially, by design** — verified in `application.properties`:

```
# This is intentionally restricted to a single thread due to an outstanding Liquibase thread-safety issue: https://github.com/liquibase/liquibase/pull/7227
fineract.task-executor.tenant-upgrade-task-executor-core-pool-size=1
fineract.task-executor.tenant-upgrade-task-executor-max-pool-size=1
fineract.task-executor.tenant-upgrade-task-executor-queue-capacity=${FINERACT_TENANT_UPGRADE_TASK_EXECUTOR_QUEUE_CAPACITY:100}
```

A single thread upgrades every tenant, so **upgrade time ≈ Σ(per-tenant migration time), not max(...)**: for 40 tenants at 4 minutes each, ~2.7 hours — plan the window on the sum. (Queue capacity 100 also means more than 100 queued tenant upgrades are refused, not merely delayed.) And **per-tenant migration time is dominated by the data-touching changesets**: a changeset adding an index to `m_loan_transaction` on a 40-million-row table is not a metadata operation, and `CONCURRENTLY` makes it longer. There is no setting that makes it faster; the only levers are `fineract.liquibase.skip-changesets` (permanent, §14.1) or more hardware. Add margin for the backfills of §14.3 and check the window still fits alongside the backup (§12.5).

### 14.5 Capturing a Before/After Benchmark

**Before:** per-tenant row counts and sizes (§3.5 SQL); `EXPLAIN (ANALYZE, BUFFERS)` for the five queries of §6.3; the current COB wall clock, *L_active* and *W*, and the derived *t_loan*; `GET /jobs/LOAN_COB/steps` per tenant; p99 for 3–5 representative API calls at a stated concurrency. **Upgrade a copy of production**, never production first: restore the backup, run the write-instance-only migration, then one full COB on the copy. **After:** the same five measurements on the same queries and the same portfolio — and **re-run `ANALYZE`** on the growth tables after the migration before taking the after-measurement, because "before ANALYZE" is not the production steady state. **Store the numbers with the version tag** alongside the changelog IDs that ran, and **re-test the first COB after go-live** (§14.3) with the window open. "Test the upgrade on a copy of production" is not a slogan here: it is the only way to see the two effects a staging environment with 1% of the data hides — the index-creation time (§14.4) and the backfill (§14.3).

### 14.6 The Version History (Verified)

From the GitHub releases API (`releases?per_page=40&page=1`, read 31 December 2026): **1.16.1 — 2026-10-26** (2 days after 1.16.0), 1.16.0 — 2026-10-24, 1.15.0 — 2026-07-14, 1.14.0 — 2025-12-22, 1.13.0 — 2025-10-20, 1.12.1 — 2025-07-29, 1.12.0 — 2025-07-21, 1.11.0 — 2025-03-06, 1.10.1 — 2024-12-16, 1.9.0 — 2024-01-17. Note what is absent: **there is no release tagged 1.10.0** — the 1.10 line appears only as 1.10.1. The documentation site's stable docs reported version **1.16.1**, "Built on Thu Oct 29 14:01:03 PDT 2026" (`fineract.apache.org/docs/stable/`, read 31 December 2026).

**The performance reading of that cadence:** roughly two to four minor releases a year, each a Liquibase migration (§14.4) and possibly a COB change (§14.3). An upgrade cadence of "whenever we get to it" means you take three or four migrations, three or four sets of new index changesets and possibly a changed batch in one window, with one benchmark. Pin, test, and take them one at a time.

---

## 15. The Case Against Tuning, and the Case For It

Both cases are printed at full strength. **No correct option is declared** — the right answer depends on facts (portfolio, tenant count, product mix, regulatory calendar, in-house capability) this guide cannot have.

### 15.1 The Case Against the Thesis

**Most "Fineract is slow" complaints are a bad query plan, not a batch.** The best-documented performance change in the repository this pass is a **trigram index** on five `m_client` columns: ~3.4 s → 24 ms at 3 million clients (PR #7261, merged 2026-12-19, verified). A 140× improvement on the *interactive* path, from an index and a statistics refresh, with nothing to do with close of business. If the largest measured win in the project year is an index, "tune the batch first" has the priority wrong: the operator who spends the quarter on COB parallelisation and never runs `EXPLAIN` on a slow screen has optimised the thing that was not broken.

**The community has already done the big performance work; the remaining wins are small.** Already exists, all verified here: partitioned COB jobs with configurable chunk and partition sizes, remote partitioning over JMS or Kafka, three instance types, a manager/worker batch topology, configurable COB business steps, a journal-entry aggregation job with its own summary table, a QueryDSL migration effort, index changesets created `CONCURRENTLY` with `ANALYZE` attached. The *architecture* of Fineract's performance is settled and is the project's, not yours. What is left for an operator is configuration — pool sizes, chunk sizes, worker counts, a couple of indexes. A guide that presents this as a domain where a bank can win something has mistaken configuration for engineering.

**Premature tuning of a 200-loan portfolio is theatre.** Do the arithmetic of this guide's own formula at a small institution: 20,000 active loans at *t_loan* = 40 ms is 800 seconds — **thirteen minutes** — on one worker. The eight-hour window is never approached; partitioning, worker instances, a message broker and a batch manager are pure cost. And Fineract's actual constituency is financial inclusion and microfinance institutions, exactly that size. A 5,000-loan MFI that reads §10 and adds two batch JVMs, a Kafka topic and a connection-count spreadsheet has been sold operational complexity it will pay for in staff time every month, in exchange for a batch it never needed to shorten.

**Above a certain size, the honest answer is a different product.** The thesis assumes the binding constraint is the batch and that the batch can be tuned into compliance. But a bank needing continuous, real-time accounting — the ledger correct as of the millisecond, not as of last night's run — has a requirement **no amount of partitioning satisfies**, because a nightly COB is the design. For that bank the honest advice is not "parallelise the batch" but "this architecture is the wrong shape for you", and the effort spent on Fineract tuning will exceed the effort of a migration over any horizon beyond two years. This guide has no argument against that position, and its own §4.1 shows why: the business date is *designed* to lag the wall clock.

**The strongest lever is the one you have to build and own.** The thesis says the answer is partitioning and archival, not a bigger box. But Fineract ships **no partitioning** (§9.1), and partitioning `m_loan_transaction` forces a composite primary key and changes on **eight** referencing tables (§9.2); it ships **no archival tables** (§9.3), so archival is a bespoke project that must respect every foreign key and be signed off by compliance because the audit rows cannot go (§9.4). So "the real answer" is a schema-change project plus a data-deletion project, both maintained against future Liquibase changesets that assume the stock schema. That is not a tuning lever; it is a fork in all but name — and forks are the classic open-source trap.

**A guide that needs measured inputs is less useful than one that does not.** This guide cannot tell you whether your COB fits, because it will not invent a *t_loan*; it can tell you the formula and hand you the measurement burden. A practitioner who wants a safe default — "pool 10, heap 4 GB, one worker until it breaks" — gets less comfort here than from a vendor's sizing sheet. There is a real argument that a checklist of defaults, honestly labelled as defaults, serves more banks than an arithmetic framework most programmes will never populate. And the machinery has a cost the arithmetic does not show: percentile histograms on a 1,000-URI-tag registry, a load test re-run at production data volume, a monthly row-count series, a quarterly re-baseline, a benchmark before and after every upgrade. Most banks will do it once, put the numbers in a deck, and never update them — and the deck will then be wrong, quietly, for years.

### 15.2 The Case For the Thesis

**The batch has a hard deadline and a computable slope, and the computation is falsifiable before you go live.** Verified defaults make the formula concrete: `LOAN_COB_PARTITION_SIZE=100`, no thread pool on the COB step, one partition per worker at a time (FINERACT-2621, in `application.properties`). At *t_loan* = 50 ms and one worker, the 8-hour window is crossed at **576,000 active loans** (§5.3) — computable from a two-hour test on your own data, *before* you launch the product that produces those loans. Nothing in the "it's just a query plan" view can make that prediction; a plan view is inherently retrospective. A bank that knows its growth rate and this threshold knows the **date** its architecture fails. That is the only kind of performance forecast that has ever prevented an incident.

**The failure mode is systemic, and its blast radius is the bank's day, not a screen.** A slow report is an annoyance. A COB that does not finish means (verified, §4.5) the business date does not advance, transactions dated today are rejected as future-dated, loans in the batch's current chunks reject writes with HTTP 409, the arrears and delinquency of loans more than one day behind are never updated unless someone calls `POST /loans/catch-up`, and one stuck loan makes the catch-up run every day from its last closed date. That is not a performance degradation; it is the core failing to open. Priority should follow blast radius, and here the radius is the whole institution. "Tune the batch first" is a statement about *which failure you cannot survive*, not about which one is most common.

**The data-growth claim is structurally verified, not a hypothesis.** Seven to eight rows per loan per installment (§3.2), a 4.3× difference between weekly and monthly products (§3.4), eight tables holding a foreign key to `m_loan_transaction` (§9.2), 33- and 28-column rows (§3.3), and a primary key making `m_loan_arrears_aging` an update target for every active loan every night (§3.1). These are properties of DDL. An institution that has not read them will size storage from "1 million transactions a month" and be wrong by a factor of the installment count. No amount of query-plan attention changes a row count.

**The pool arithmetic cannot be tuned away — it is a product, not a sum.** Connections ≈ instances × (10 + tenants × pool) (§10.2): 1,230 at 40 tenants and three instances with default settings, 6,030 at 200 tenants and three instances, against a PostgreSQL that ships expecting 100 (`max_connections`, verified). No index, plan, GC flag or heap size changes a product of three configured numbers. And the failure is not graceful — connections are refused, the API hangs for `connectionTimeout` = 20,000 ms, then returns 500s (§10.5, §7.3), so the incident presents as "Fineract is slow" and the fix is a config file. Every operator of a multi-tenant estate needs this arithmetic whether or not they ever run a benchmark.

**The community's work did not remove the operator's problem; it moved it.** Partitioning is unshipped and would require a composite primary key and eight FK changes; archival has no tables to archive into; tenant upgrades run on a **single thread** by design (`tenant-upgrade-task-executor-core-pool-size=1`, verified, with the Liquibase thread-safety issue in the comment) so a 40-tenant upgrade window is the *sum* of its tenants' migrations; `autovacuum_max_workers=3` is cluster-wide and shared by forty tenant databases, with a 0.1 analyze scale factor that on a 40-million-row table demands 4 million changes before statistics refresh; and 200 Tomcat threads sit over a pool default of 10. Every one of those is an operator-facing consequence the project's code improvements did not touch. The project improved *code*; the *shape* is still yours.

**The thesis is compatible with the case against it — the disagreement is about defaults, not about method.** Read §1.4 again: measure your COB wall clock first, and if it fits your window with margin, stop. That instruction *is* the against-case's positions 1 and 3, arrived at by arithmetic instead of assertion; nobody here proposes tuning a batch without measuring it. The real disagreement is narrower and worth naming: **(a)** where a bank's *default* attention goes when it has measured nothing (the against-case says "the slow screen you can see", the thesis says "the deadline you cannot negotiate"); and **(b)** what a bank that cannot fit the window should do — tune, or leave. Position (b) is a strategic judgement about product fit, not a performance question, and no arithmetic in this guide resolves it.

### 15.3 What the Two Cases Share

Both agree that you **measure before changing anything** (the against-case's best evidence, a 140× win from one index, required `EXPLAIN` and a statistics refresh to find), that you **do not add indexes without counting the inserts** (§6.5), that you **keep reporting off the primary** where you can (§11.2), and that **configuration is not engineering**. What remains genuinely undecided: whether the batch or the interactive path deserves the next engineering hour; whether partitioning and archival are worth a fork-adjacent project; and whether a bank above some size should be on Fineract at all. **This guide does not declare a correct option on any of the three.**

---

## 16. A Cymbal Bank Worked Example

**Cymbal Bank**, Singapore-incorporated: **500,000 active loans**, **1.2 million accounts** (loan and savings), a **daily COB**, a **monthly peak** when GL closure and finance reporting coincide, and membership of a **40-tenant** group platform estate. **Every number below is labelled [given], [derived] or [illustrative]**: the [given] numbers are the three above plus verified product defaults; the two assumptions that matter most (*t_loan*, bytes per row) are named inputs you would replace with measurements.

### 16.1 The COB Wall Clock

| Input | Value | Label |
|---|---|---|
| Active loans closed per COB, *L_active* | 500,000 | [given] |
| Per-loan COB time, *t_loan* | **40 ms** | [illustrative] — must be measured (§5.2) |
| Batch workers *W*; `LOAN_COB_PARTITION_SIZE` | 2; 100 | decision; [given] verified default |
| Partitions per run | 500,000 / 100 = **5,000** | [derived] |
| Seconds per partition / partitions per worker | 100 × 0.040 = **4.0 s**; 2,500 | [derived] |
| **COB wall clock at 2 workers** | 2,500 × 4.0 s = 10,000 s = **2.78 h** | [derived] |
| Single-worker wall clock | 20,000 s = **5.56 h** | [derived] |

A 22:00–02:00 window (4 h) leaves **~1.2 h of margin** at two workers; one worker does not fit at all. **The date this changes** — inverting for the 4-hour window: `L_active(max) = 14,400 × W / t_loan = 14,400 × 2 / 0.040 = 720,000 loans`. Cymbal's window is crossed at **720,000 active loans**, 44% growth from today; at an illustrative 10% annual growth (`1.1⁴ ≈ 1.46`) that is **about four years**, i.e. 2030. That is the single most useful output of this worked example: Cymbal does not have a COB problem today, it has a 2030 COB problem, and the fix (a third worker, or a lower `partition-size` plus a third worker, or partitioning) has a lead time measured in quarters.

### 16.2 Workers and the CPUs the Estate Implies

Batch workers are JVMs running the step thread on one partition at a time, so a worker is a serial resource: illustratively at 4 vCPU per worker to hold *t_loan* at 40 ms, **2 workers = 8 vCPU** plus a batch manager (~2 vCPU) that does nothing but partition and poll. Adding the write instance (8 vCPU) and three read instances (4 vCPU each) gives **7 JVMs, 30 vCPU**, with PostgreSQL on 1 primary + 1 replica. Note the ratio the thesis predicts: **8 of the 30 JVM vCPU exist to run one batch, and 12 exist to answer reads** — the batch is a quarter of the estate's CPU and the whole of its deadline.

### 16.3 Transaction Rows per Month, and Storage Growth per Year

At 7.5 rows per loan per installment and 12 installments a year: 500,000 × 7.5 × 12 = **45 M loan-driven rows/year**. Assume 700,000 of the 1.2 M accounts are savings averaging one transaction a month: 700,000 × 1 × 12 = **8.4 M** — so **≈ 53 M growth rows/year (≈ 4.4 M/month)**. At 300 B amortised per row (§3.3): **≈ 16 GB/year**, and WAL at ~200 B per row inserted **≈ 0.9 GB/month**. The arithmetic that matters is not the 16 GB — it is **53 million rows a year on tables with a 0.1 autovacuum analyze scale factor** (§6.6): on a table at 40 million rows, AUTOANALYZE wants 4 million changes before it refreshes statistics, so 53 M rows a year is roughly a monthly statistics refresh by accident and no refresh at all after any bulk load. **The reason 16 GB is a problem is not the disk; it is the statistics.**

### 16.4 The Pool Arithmetic at 40 Tenants

| Scenario | Arithmetic | Connections to the primary |
|---|---|---|
| 40 tenants, 1 JVM, pool 10 (default) | 10 + 40 × 10 | **410** |
| 40 tenants, 4 JVMs on the primary (write, manager, 2 workers), pool 10 | 4 × (10 + 400) | **1,640** |
| 40 tenants, 4 JVMs, pool lowered to 3 | 4 × (10 + 120) | **520** |
| 40 tenants, 3 read instances, pool 3, to the **replicas** | 3 × (10 + 120) | **390 per replica** |
| PostgreSQL default `max_connections` | — | **100** (verified) |

**The decision the numbers force:** the defaults ask the primary for **1,640 connections** against a database configured for 100. The options in the order the arithmetic prefers them: **(1)** set `fineract.tenant.config.max-pool-size=3` explicitly — 520 connections to the primary — and raise `max_connections` to ~600, accepting that with a pool of 3 only two concurrent callers can hold an outer connection while one opens a `REQUIRES_NEW` transaction (§7.2), so this is only viable if per-tenant concurrency is low (in a 40-tenant estate with each tenant having its own users, it plausibly is); **(2)** reduce the JVMs that touch the primary — batch workers need it because they write, the manager and write instance need it, the read instances do not, which is why the instance-type split (§7.6) is a *connection* optimisation as much as a CPU one; **(3)** tenant-per-region (§10.3), halving the arithmetic per cluster at the cost of a split estate. **The pool size is a decision about `max_connections`, not a per-tenant performance setting**: choosing pool 10 because "more connections are faster" produced 1,640 connections and an outage.

### 16.5 The Index-vs-Write Trade-Off on One Hot Table

Cymbal's finance team asks for an index on `m_loan_transaction(transaction_date)` because a month-end report scans the table. Approximate inserts into that table: 1.5 M/month (repayment plus accrual per active loan) — so the index adds 1.5 M index inserts a month, ~0.23 GB/month of WAL at ~150 B each, one extra leaf-page touch per insert, and ~51,000 pages (≈ 400 MB) a year at ~350 entries per page. **The benefit is unmeasured until `EXPLAIN` is captured.** The trade, stated as §6.7: 400 MB a year of index and 0.23 GB a month of WAL is a rounding error; the cost that matters is per-insert latency on the repayment path, and the benefit is one report a month. So the arithmetic says **no** — *unless* the same date predicate is also hit by a COB query or a screen. The right next step is neither "add it" nor "don't": run `EXPLAIN (ANALYZE, BUFFERS)` on the report and on the COB's `m_loan_transaction` access, then decide. **The index is cheap in bytes and expensive in write-path latency; that asymmetry is the whole argument.**

### 16.6 The Decision the Numbers Change

**The COB is not Cymbal's binding constraint today** — 2.78 h against a 4 h window. The action is to keep measuring (monthly row counts, per-run wall clock) and re-derive *t_loan* quarterly; the trigger is 720,000 active loans, about four years away at 10% growth. **The connection arithmetic is a this-quarter problem** — 1,640 connections against a 100-default database; nothing else here is as urgent and the fix is one property plus one `postgresql.conf` value. **Reporting on the primary is the likely cause of any "Fineract is slow" ticket** — at pool 10, three concurrent reports remove 30% of the tenant's interactive capacity (§11.2); at pool 3 they remove 100%; **moving reporting and BI to a read replica is the change with the best return per hour of work**, and it also fixes the p99 complaint a load test will eventually reproduce. And the honest fourth finding: **partitioning the COB by office is the option the arithmetic does *not* support yet** — not needed for four years, Fineract ships no partitioning (§9.1), the partition key is unverified (§5.4), and the primary-key consequences for `m_loan_transaction` touch eight tables (§9.2). Do the cheap things now; put the expensive thing on the 2030 roadmap with the measurement that will justify it.

---

## 17. The Claims Audit

### 17.1 Verified, Flagged and Rejected

Read at source on **31 December 2026**, on the `develop` branch unless a tag or snapshot is named. First, the verified claims:

| Claim | Source |
|---|---|
| The three sibling guides have no claims audit and zero mentions of performance / tuning / connection pool; 0/0/0 (index 0/3/0, cache 1/9/0) | term counts over the three `banking/fineract_*.md` files |
| **PostgreSQL officially supported**; MySQL/MariaDB deprecated | `architecture/persistence.adoc`; FSIP-009 (status **Accepted**) |
| HikariCP pool; `maximumPoolSize` **10**, `minimumIdle` **3**, `connectionTimeout` **20000**, `maxLifetime` 1800000, `keepaliveTime` 120000, `leakDetectionThreshold` **0**, isolation `READ_COMMITTED`; tenants-registry `jdbcUrl` = `…/fineract_tenants` | `application.properties`; `appendix/properties-pool.adoc` |
| Per-tenant pool keys `fineract.tenant.config.min-pool-size` / `max-pool-size` default **-1** | `application.properties` |
| `REQUIRES_NEW` jobs need **N+1** connections for N callers; "a one-connection pool cannot support this nested-transaction case" | `appendix/properties-pool.adoc` |
| Tomcat `threads.max` **200**, `min-spare` 10, `max-connections` **8192**, `accept-count` 100, `max-keep-alive-requests` 100 | `application.properties`; `appendix/properties-tomcat.adoc` |
| **Deliberately no thread-pool setting for COB**; business steps run on the step thread; "Scale COB by lowering partition-size and adding worker instances" (FINERACT-2621) | `application.properties` comment block |
| Partitioned jobs `LOAN_COB`, `SAVINGS_COB`, `WORKING_CAPITAL_LOAN_COB_JOB`, `EXECUTE_STANDING_INSTRUCTIONS`: `chunk-size` **100**, `partition-size` **100**, `poll-interval` **500**, `skip-limit` empty (→ `chunk-size + 1`) | `application.properties` |
| `stuck-partition-timeout=10m`, `stuck-retry-threshold=5`, `loan-cob-enabled=true`, `execute-missed-runs=false`, inline-COB body limit **1000**, `in-clause-parameter-size-limit=1000` | `application.properties` |
| `reset-scheduler-on-bootup-enabled` default **true** — a restart silently resumes a stopped scheduler | `application.properties`; `architecture/batch-jobs.adoc` |
| Cache `default-template.ttl=1m`, `maximum-entries=1000`; `userTFAccessToken` 2h/10000; `expressionQueryCacheMaxSize=20`; `updateCallCacheMaxSize=10` | `application.properties` |
| **Java 25 toolchain** (`JavaLanguageVersion.of(25)`) | `build.gradle`, tag `1.16.1` **and** develop |
| No heap/GC defaults shipped — `config/docker/env/fineract.env` holds only `FINERACT_NODE_ID=1` | repository files |
| Spring Boot **4.1.1** (1.16.1) / **4.1.4** (develop); EclipseLink 5.0.2; JPA + native SQL where performance matters; legacy `EAGER` relationships | `build.gradle`; `architecture/persistence.adoc` |
| Business date is logical; **COB date = business date − 1 day**; incoming transactions book to the next business day while COB work books to the COB date | `architecture/business-date.adoc` |
| A scheduled Loan COB run processes **only loans one day behind** (and never-closed); a missed day needs `POST /loans/catch-up` | `architecture/batch-jobs.adoc` |
| Loan locking: soft (inline COB) vs hard (**HTTP 409**); `m_loan_account_locks`; orphan cleanup `unlockProcessedLoansStep`; failed loan stays locked (`bypass_enabled`) | `architecture/loan-locking.adoc` |
| A failing chunk is rolled back and replayed **one loan per transaction** | `architecture/batch-jobs.adoc` |
| Remote partitioning over **JMS or Kafka**; tenant-aware workers; a dead worker's partition is taken over | `architecture/batch-jobs.adoc`; `application.properties` |
| Instance types read/write/batch; read-only instance **fails to start** without the read-only datasource; Liquibase only on write instances | `deployment/instance-type.adoc` |
| Liquibase since **1.7.0** (Flyway to 1.6.x); contexts `mysql`/`postgresql`/`tenant_store_db`/`tenant_db`; `spring.liquibase.enabled` default true | `architecture/persistence.adoc`; `appendix/properties-database.adoc` |
| Tenant upgrades run on a **single thread** by design (Liquibase thread-safety issue); queue capacity 100 | `application.properties` |
| `0301_add_client_text_search_trigram_indexes.xml`: `pg_trgm`, 5 × `CREATE INDEX CONCURRENTLY` (GIN trigram on `lower(col)`), then explicit `ANALYZE`; `onFail="CONTINUE"` | changelog part, read in full |
| FINERACT-3430: 3.4 s → 24 ms at 3 M clients; without statistics the planner estimated 960 rows and the call took 5.2 s vs 1.8 s | PR #7261, merged **2026-12-19** |
| Index inventory: `m_loan_transaction` 5 (no date index), `m_loan_repayment_schedule` 2, `acc_gl_journal_entry` 12, `m_loan_arrears_aging` 1 (PK=`loan_id`), `m_portfolio_command_source` 9, `stretchy_report` 2 | SchemaSpy, snapshot 8 May 2022 (MariaDB 10.6.7) |
| 8 tables hold an FK to `m_loan_transaction.id`; `stretchy_report` holds `report_sql` TEXT(65535) | SchemaSpy table and children pages |
| `fineract-report` has **no JasperReports dependency** | `fineract-report/dependencies.gradle` |
| `JRNL_AGG`: `exclude-recent-N-days=1`, chunk **2000** (properties) vs **1000** (docs page); summary and tracking tables | `application.properties`; `features/journal-entry-aggregation.adoc` |
| PostgreSQL 18 defaults: `max_connections` "typically 100", `superuser_reserved_connections` 3, `autovacuum_max_workers` 3, naptime 1 min, vacuum scale 0.2, analyze scale 0.1, thresholds 50/50, insert threshold 1000, max threshold 100 M | postgresql.org docs 18 |
| A partitioned table's PK/unique constraint **must include all partition key columns** | postgresql.org docs 18, §5.12.2 |
| Metrics: Prometheus enabled by default; `percentiles-histogram.http.server.requests` default **false**; `max-uri-tags=1000` | `application.properties` |
| Releases 1.9.0 (2024-01-17) → 1.16.1 (2026-10-26); no 1.10.0 tag; docs stable = **1.16.1**, built Thu Oct 29 14:01:03 PDT 2026 | GitHub releases API; `fineract.apache.org/docs/stable/` |

**Flagged** — asserted here with a stated basis, but version-dependent, inferred, or a documented discrepancy:

| Claim | Basis, and why it is only flagged |
|---|---|
| Each tenant pool's effective default is **10** (from `-1`) | Inference from the `maxLifetime`/`keepaliveTime` note; the resolution rule is undocumented (§7.1) |
| Loan COB is **active by default** | `loan-cob-enabled=true` in `application.properties` (verified) **contradicts** the docs' job table ("Active by default: No") — take the properties file, and check your version |
| `JRNL_AGG` chunk size is **2000** | `application.properties` says 2000, `features/journal-entry-aggregation.adoc` says 1000 — take the properties file |
| JDK defaults: heap ~25% of a container limit; G1 the default collector | JDK behaviour, not re-verified against the JDK 25 documentation (§7.4) |
| A partition of 100 loans with no thread pool means `W` = worker instances | Derived from the verified comment plus the properties defaults; the worker's own concurrency is not observable from config alone |
| Tenants registry is cached per tenant rather than queried per request | Not read in this pass (§10.3) |

**Rejected** — claims this pass found to be untrue, superseded, or unsupported for current versions:

| Claim | Why rejected |
|---|---|
| "MySQL/MariaDB is Fineract's primary database" ([fineract_database_models_guide.md](fineract_database_models_guide.md) §2.1, from the 2022 MariaDB snapshot) | `persistence.adoc` says Fineract "officially supports PostgreSQL"; **FSIP-009 (Accepted)** removes MariaDB/MySQL support; `application.properties` defaults are PostgreSQL. True of the 2022 snapshot, not of current releases |
| "The appendix pool/database defaults describe the current default" | `properties-pool.adoc` / `properties-database.adoc` still give the MariaDB driver and port 3306 — stale against `application.properties` |
| "There is a per-job thread pool setting for COB to tune" | The knob "does not exist rather than merely defaulting to 1" (`application.properties`, FINERACT-2621) — scale with partition-size and worker instances |
| "Fineract ships table partitioning" | No `PARTITION BY` in the schema; FSIP-009 lists native partitioning as a *reason* to move to PostgreSQL, i.e. a capability to exploit, not a shipped feature (§9.1) |
| "Fineract ships archive tables for closed loans" | No archive table family in the 222-table snapshot; archival is a build (§9.3) |
| "There is a separate reporting database connection per tenant" ([apache_fineract_guide.md](apache_fineract_guide.md) §10.1) | Only a **read-only** tenant datasource exists in the current configuration and docs; no reporting datasource was found (§11.1, §17.2 #4) |
| "Jasper/Pentaho report engines ship with Fineract 1.16.1" | No JasperReports dependency in `fineract-report/dependencies.gradle`; unsupported either way pending §17.2 #5 |
| "Java 17 is the Fineract 1.16 runtime" | `build.gradle` at tag `1.16.1` requires a **Java 25** toolchain |

### 17.2 What Could Not Be Verified

Honest entries, in descending order of consequence. **The first changes the arithmetic of §10 — verify it first.**

| # | What could not be verified | Why, and what I did instead | Consequence |
|---|---|---|---|
| 1 | **How `-1` resolves for `fineract.tenant.config.max-pool-size` / `min-pool-size`** | Keys and `-1` defaults are in `application.properties`; neither `appendix/properties-pool.adoc` nor `properties-database.adoc` documents tenant-level pool sizes; the tenant-datasource builder was not read. Assumed inheritance of HikariCP's 10 / 3, on the strength of the note that `maxLifetime`/`keepaliveTime` "also apply to the tenant connection pools" | Every §10 figure is an inference — **run the §10.5 query on your estate before quoting them** |
| 2 | **The partition key of Loan COB partitioning** (office hierarchy vs loan-id range vs other) | Docs describe partitioning only generically; `application.properties` exposes `partition-size` and no key; the partitioner class was not read | Any plan assuming office-aligned partitions (§5.4, §16.6) is unverified |
| 3 | **Any published per-loan COB time (*t_loan*)** | No benchmark in the repository, the docs, or the issue search (`slow in:title` → `total_count: 0`). This guide refuses to invent one, so *t_loan* is a named input everywhere | Every COB figure in §5 and §16 is conditional on a measurement Cymbal has not taken — the intended design |
| 4 | **A "reporting database connection" in `tenant_server_connections`** | Claimed by [apache_fineract_guide.md](apache_fineract_guide.md) §10.1. What the current configuration and docs describe is a **read-only** tenant datasource (`fineract.tenant.read-only-*`); no `reporting`-named property was found | If planning a separate reporting datasource on the strength of the sibling guide, check the current `tenant_server_connections` DDL and the datasource wiring first |
| 5 | **JasperReports / Pentaho support on 1.16.1** | `fineract-report/dependencies.gradle` has no JasperReports dependency (verified), yet `stretchy_report.report_type` exists and legacy Fineract documented Jasper/Pentaho types with `c_external_service` config (tables still present in the 2022 snapshot). Which engines 1.16.1 supports could not be established | Do not promise a Jasper report in a design document until you have run one |
| 6 | **Whether the tenants registry is queried per request or cached per tenant** | Not read in this pass; it decides whether cross-region tenancy (§10.3) adds a round trip per API call or per JVM | Cross-region tenancy cost unquantified |
| 7 | **JDK defaults for heap and collector** (heap ~25% of a container limit; G1 default since JDK 9) | Stated as JDK behaviour, not re-verified against the JDK 25 documentation; the *Fineract* facts (no flags shipped, Java 25 toolchain) are verified | §7.4 is flagged accordingly |
| 8 | **Per-tenant COB behaviour differences beyond the changelog evidence** | `0304_add_missing_loan_cob_business_steps.xml` behaves differently for new vs existing tenants (documented); the step list must be read from `GET /jobs/LOAN_COB/steps` | Two "identical" tenants can have different *t_loan* — read the step list |

**URLs that failed or returned nothing during this pass:**

| URL | Result |
|---|---|
| `https://fineract.apache.org/docs/database/m_loan_transaction.html` | **404** — the correct path is `/docs/database/tables/m_loan_transaction.html` |
| `https://api.github.com/repos/apache/fineract/contents/fineract-report/src/main/java/org/apache/fineract/report` | **404** — path guess; the package root was not located (`dependencies.gradle` used instead) |
| `https://api.github.com/repos/apache/fineract/releases?per_page=30&page=2` | **Empty array** — all 23 releases fit on page 1; the history was taken from the single-page fetch |
| `https://api.github.com/search/issues?q=repo:apache/fineract+slow+in:title` | **`total_count: 0`** — a null result, not an error |
| `fineract-doc/.../appendix/properties-cache.adoc` | Fetched, but the content is a **placeholder** (every cell `TBD`) — cache keys verified from `application.properties` only |
| `fineract-doc/.../appendix/properties-pool.adoc`, `properties-database.adoc` | Fetched, but their **defaults are stale** (MariaDB driver, port 3306) against `application.properties` (PostgreSQL, 5432) — §6.6 |

Method note: `web_search` was not used in this pass. Every fact came from `web_extract` against direct `raw.githubusercontent.com`, `api.github.com`, `fineract.apache.org` and `postgresql.org` URLs, plus the cached seeds in `/tmp/fin_*.md`.

### 17.3 Glossary

| Term | Definition as used here |
|---|---|
| **COB** | Close of business — the batch that closes loans for the COB date and lets the business date advance: `LOAN_CLOSE_OF_BUSINESS` / `SAVINGS_CLOSE_OF_BUSINESS`, partitionable, with configurable business steps |
| **Business date** | Fineract's logical date, not tied to the wall clock; all business actions use it. **COB date = business date − 1 day** |
| **`m_loan_transaction`** | The loan journal: one row per monetary event, 20 columns, four `_portion_derived` allocation columns; indexed on `loan_id`, `office_id`, `payment_detail_id`, `external_id` (2022 snapshot) |
| **HikariCP** | The JDBC connection pool Fineract uses via Spring Boot: one pool for the tenants registry, one per tenant per JVM |
| **Connection pool** | A bounded set of reusable database connections; here per tenant, per JVM, default max 10 |
| **fillfactor** | A PostgreSQL table storage parameter: the percentage of a page filled on insert, leaving room for in-place (HOT) updates. Default 100 |
| **autovacuum** | PostgreSQL's background VACUUM/ANALYZE; thresholds are per-table fractions (`scale_factor` 0.2 / 0.1) plus fixed thresholds; `autovacuum_max_workers` is 3 and cluster-wide |
| **G1 / ZGC** | JVM garbage collectors; G1 is the server-class default on modern JDKs (latency-oriented), ZGC/Shenandoah trade throughput and memory for shorter pauses |
| **Read replica** | A replicated copy of a database used for read-only queries; in Fineract, a read instance with `fineract.tenant.read-only-*` configured. Cannot serve reads inside a write transaction |
| **Partition** | (a) a unit of batch work — up to `partition-size` loans, one worker, one thread; (b) in §9, a PostgreSQL physical table partition. The two senses are distinguished in the text |
| **Archival** | Moving closed loans' history out of the live tables. Not a Fineract feature: no archive tables exist in the schema |
| **Tenant** | One institution (or legal entity) with its own database, schema, chart of accounts and, per JVM, its own connection pool |
| **`_derived` column** | A cached balance on `m_loan`, `m_loan_repayment_schedule` and friends, maintained on write rather than computed on read |
| **Write amplification** | Ratio of database writes to user actions; here one repayment → ~7 rows across up to 5 tables plus their indexes |
| **t_loan / W** | This guide's symbols: mean per-loan COB time in seconds (a **named, measurable input**), and the number of partitions processed concurrently = batch worker instances |
| **`stretchy_report`** | Fineract's report-definition table (`report_name`, `report_type`, `report_sql` TEXT) — a report is SQL executed at runtime against the OLTP database |
| **JRNL_AGG** | Journal entry aggregation job; writes `m_journal_entry_aggregation_summary` so GL reporting need not aggregate the entry table |
| **Business step** | A unit of work inside a Spring Batch step's item writer, configurable per job via `m_batch_business_steps` and the `/jobs/{name}/steps` API |

### 17.4 Cross-References

**Sibling guides** (all verified to exist): [apache_fineract_guide.md](apache_fineract_guide.md) — §10 multi-tenancy (this guide's §10 is the arithmetic, not the model), §11 deployment and configuration, §17 production considerations · [fineract_database_models_guide.md](fineract_database_models_guide.md) — §2.1 database and tenancy, §5 loan tables, §7 accounting tables, §8 audit tables · [fineract_interest_background_jobs_guide.md](fineract_interest_background_jobs_guide.md) — §6 scheduler configuration, §10 troubleshooting and run history · [interest_engines_core_banking_guide.md](interest_engines_core_banking_guide.md) · [posting_engine_core_banking_guide.md](posting_engine_core_banking_guide.md) · [core_banking_systems_guide.md](core_banking_systems_guide.md) · [core_banking_processes_guide.md](core_banking_processes_guide.md) · [core_banking_data_migration_guide.md](core_banking_data_migration_guide.md) · [../technology/capacity_sizing_guide.md](../technology/capacity_sizing_guide.md) (the generic method; §12 here is the Fineract envelope) · [../technology/data_center_guide.md](../technology/data_center_guide.md).

**Primary sources** (all read 31 December 2026): `fineract-provider/src/main/resources/application.properties` (develop) · `build.gradle` (develop and tag `1.16.1`) · `config/docker/env/fineract.env`, `config/docker/compose/fineract.yml` · `fineract-doc/src/docs/en/chapters/`: `architecture/batch-jobs.adoc`, `architecture/business-date.adoc`, `architecture/persistence.adoc`, `architecture/loan-locking.adoc`, `deployment/instance-type.adoc`, `features/journal-entry-aggregation.adoc`, `appendix/properties-pool.adoc`, `properties-tomcat.adoc`, `properties-database.adoc`, `properties-cache.adoc`, `fsip/fsip-009.adoc` · `db/changelog/tenant/parts/0301_add_client_text_search_trigram_indexes.xml` · `fineract-report/dependencies.gradle` · SchemaSpy `fineract.apache.org/docs/database/` (snapshot 8 May 2022) · GitHub REST API: releases, issue searches (`index`, `slow`, `performance` in title), PR #7261 · PostgreSQL 18 documentation: §19.3 Connections, §19.10 Vacuuming, §5.12 Table Partitioning.

### 17.5 The Close

Performance in a ledger core is a shape: two workloads with different clocks, one of which has a deadline and a slope, over tables whose row count is set by loans × installments × product configuration, behind a connection pool whose size is multiplied by your tenant count before it ever reaches the database. None of that is a benchmark, and none of it can be bought with a bigger box — which is the point. The batch's slope is set by worker count and per-loan cost; the interactive path's ceiling by a pool you chose and an index you may not need; the table's growth by a product you sold. All of it is arithmetic you can do on a whiteboard before you buy anything.

And the arithmetic is only worth doing because it tells you what *not* to do: that Cymbal Bank's COB fits for four more years, that its connection count does not fit today, and that the index finance asked for is cheaper in bytes than in latency. **Measure the batch, count the rows, count the connections — then spend nothing until a number says to.**

*End of guide. Apache Fineract's performance is not a tuning problem with a benchmark answer; it is a deadline, a slope and a product — and every one of them is arithmetic you can check.*

— **Jack Liu Shurui, Solution Architect, Cymbal Bank, Singapore** · 31 December 2026
