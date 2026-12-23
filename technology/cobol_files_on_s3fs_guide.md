# COBOL Files on s3fs: A Record Contract on a Mount That Has No Locks

**Author:** Jack Liu Shurui, Solution Architect
**Context:** Storage Architecture / COBOL Record I/O and Object Storage Interop
**Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
**Last Updated:** 23 December 2026
**Claims checked:** 23 December 2026

---

## Table of Contents

1. [Overview: The Gap, the Boundary, the Thesis](#1-overview-the-gap-the-boundary-the-thesis)
2. [What COBOL Actually Asks of Storage](#2-what-cobol-actually-asks-of-storage)
3. [The Record Contract as a Transaction](#3-the-record-contract-as-a-transaction)
4. [How the Runtime Enforces It](#4-how-the-runtime-enforces-it)
5. [What an Indexed File Is on Disk](#5-what-an-indexed-file-is-on-disk)
6. [What s3fs-fuse Provides, in One Page](#6-what-s3fs-fuse-provides-in-one-page)
7. [The Failure Walkthrough](#7-the-failure-walkthrough)
8. [The z/OS Facts, Stated Correctly](#8-the-zos-facts-stated-correctly)
9. [The Linux COBOL Reality](#9-the-linux-cobol-reality)
10. [What Actually Works](#10-what-actually-works)
11. [The Pattern That Fits](#11-the-pattern-that-fits)
12. [The Honest Exception](#12-the-honest-exception)
13. [Detection and Reconciliation](#13-detection-and-reconciliation)
14. [A Cymbal Bank Worked Example](#14-a-cymbal-bank-worked-example)
15. [Claims Audit](#15-claims-audit)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [Glossary, Cross-References and The Close](#17-glossary-cross-references-and-the-close)

---

## 1. Overview: The Gap, the Boundary, the Thesis

### 1.1 The plain answer, stated before the argument

Point a COBOL program's `FILE SECTION` at a path on an s3fs-fuse mount and you have made a **category error**, not a performance trade-off. The COBOL runtime does not ask a filesystem for bytes. It asks for a *record contract*: give me the next record in key order, give me the record with this key, replace this record in place, hold it while I decide, and do not let another job change it underneath me while I hold it. A POSIX filesystem can be argued into honouring most of that. An object store cannot honour any of the "hold" and "in place" parts, and a FUSE mount over an object store has nothing to honour them with — the mount's own README lists the two missing capabilities plainly: "no atomic renames of files or directories" and "no coordination between multiple clients mounting the same bucket" (s3fs-fuse README, Limitations, checked 23 December 2026).

So the guide answers before it argues: **an s3fs-fuse mount can hold a COBOL file and serve a sequential reader; it will actively destroy an INDEXED file under concurrency, and the COBOL program will receive a successful status code, because the mount said the write succeeded.** The corollary matters more than the diagnosis: the failure is silent, and it is detected by reconciliation, not by the program.

Two riders, because the short answer is too short:

- **It is not an s3fs bug.** Every one of s3fs's compromises is documented by its maintainers as a consequence of the object model ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §3.1 has the emulation map). The error is in the application's assumption, not the mount's conduct.
- **It is not an argument that object storage cannot hold COBOL output.** Closed, immutable, sequentially-read files are the best case for an object store and the best case for COBOL. That is §11, and it is not a consolation prize.

### 1.2 The boundary: what this guide does not own

| Topic | Owner | This guide's use of it |
|---|---|---|
| The s3fs-vs-NFS contract comparison; the s3fs emulation map (rename = copy+delete, append = whole-object re-put, stat cache, negative cache) | [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) | Cited, never re-derived. §3.1 there is the emulation map; §4.2 the mount options; §8 the concurrency analysis |
| POSIX-on-object alternatives (JuiceFS, object-as-filesystem, managed cloud filesystems) | [cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) §5.1–§5.3 | Named once in §10, as the third option for teams that need full POSIX on object storage |
| Volume/sharing attributes as they are administered on z/OS | [mainframe_file_sharing_notification.md](mainframe_file_sharing_notification.md) | §8 states only what VSAM *is*; the administrative story (dispositions, sharing, transfer tooling) is there |
| Core banking application architecture | [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md) | §14's worked example sits in that domain; the guide does not re-explain it |
| Change data capture as the modern alternative to file-based interfaces | [change_data_capture_solutions_guide.md](change_data_capture_solutions_guide.md) | §11 names CDC as the replacement for the extract hand-off; the mechanics are there |
| COBOL syntax as a language | Nothing here does, deliberately | The guide assumes you can read `READ ... WITH LOCK` and `REWRITE` and does not teach them |

This guide owns the intersection: **COBOL record-oriented file I/O aimed at a FUSE-mounted object bucket.**

### 1.3 The thesis

A COBOL program's every verb past a plain sequential `READ` is a **read-modify-write that the runtime must make atomic**. It makes it atomic with two mechanisms, and only two: **record locks** (held by the runtime, in the file or in a side location it names) and **in-place page writes** (a 4 KB-scale page, or a control interval, rewritten where it lies, with the rest of the file untouched). Both mechanisms presuppose a storage layer that has a stable file identity, addressable offsets and some way to exclude another writer. An object store has none of the three: a write replaces the whole object, there is no offset-level store operation, and there is no lock.

The failure that follows is not "slow". It is the specific shape of failure you get when a program's correctness argument lives entirely in a lock that the filesystem is not providing, and the program cannot tell.

---

## 2. What COBOL Actually Asks of Storage

### 2.1 Three file organizations

The distinction is a *data model*, not a file extension, and it determines how many assumptions the runtime makes:

| Organization | What the runtime builds | What a write costs | Dependence on the mount |
|---|---|---|---|
| `SEQUENTIAL` (record sequential) | Nothing: bytes in record order | Append a record; note the runtime may still be rewinding and rewriting (sort, rollback) | A sequential reader needs only `read()` at increasing offsets |
| `INDEXED` | An index plus the data records; keys, prime and alternate | A record insert or replacement that touches index structure and a data page — a read-modify-write of a *range*, and possibly a split | The full record contract: keyed lookup, in-place rewrite, record locking, page coherence |
| `RELATIVE` | Fixed-length slots addressed by relative record number | Replace the slot at a computed offset | Offset arithmetic and in-place rewrite; less index machinery, same lock need |

GnuCOBOL's Programmer's Guide is explicit that the *physical* structure is not the language's business: "files... that structure will vary depending upon which advanced file-management facility was included into the GnuCOBOL build you will be using (Berkeley Database [BDB], VBISAM, etc.)" (GnuCOBOL Programmer's Guide, checked 23 December 2026). That sentence is the whole of §5: the format is an implementor's choice, and so is the *amount* of a file a single rewrite touches.

### 2.2 Three access modes

Access mode is declared on the `SELECT` and determines whether keyed retrieval is permitted, not whether the file has keys:

- **`SEQUENTIAL`** — records are returned in the organization's logical order, one at a time.
- **`RANDOM`** — a specific record is named by key (indexed/relative), each operation independent.
- **`DYNAMIC`** — either, chosen per statement. IBM's `READ` documentation for its Linux compiler is precise on the consequence: "You must specify either the NEXT phrase or the PREVIOUS phrase to retrieve records sequentially from files in dynamic access mode" (IBM COBOL for Linux on x86 1.2.0, READ statement, page last updated 25 May 2026, checked 23 December 2026).

`DYNAMIC` is the mode that makes the failure in §7 easy to arrange, because the same job holds an open file, reads sequentially, then reads a key, then rewrites — and every one of those is a different amount of the file being touched.

### 2.3 The verbs, and what each one actually commits to

The wording below is taken from vendor reference manuals that document the standard's semantics (the ISO standard itself is paywalled — see §3.3 and §16). Each statement is dated in §15.

| Verb | Precondition the runtime enforces | What it asks of storage |
|---|---|---|
| `OPEN I-O` | File open for input and output simultaneously; **the mode in which locking and rewrite are legal** | A read-write handle that supports both offsets and replacement |
| `READ` (sequential) | File open `INPUT` or `I-O` | Next record in order; on an indexed file this walks index pages and then data pages |
| `READ ... KEY IS` | Indexed or relative, random/dynamic access | One keyed descent through the index, then one data page |
| `READ ... WITH LOCK` | Manual single-record locking on a shareable file | **The lock**, then the record. The runtime must be able to exclude another writer |
| `REWRITE` | File open `I-O`; the record must already exist | **In-place replacement**. IBM's wording: "logically replaces an existing record in a direct-access file", and an INVALID KEY condition exists when "the value contained in the prime RECORD KEY does not equal that of any record in the file" (IBM Enterprise COBOL for z/OS 6.4.0, REWRITE statement, checked 23 December 2026) |
| `DELETE` | File open `I-O` | Removal from the index *and* the data; IBM notes "For indexed files, the key can then be reused for record addition" (IBM COBOL for Linux on x86 1.2.0, DELETE statement) |
| `START` | Positioning only; does not read | Index descent to a position. GnuCOBOL documents that the next I/O statement "except for START" releases a single record lock — so `START` neither takes nor releases one |
| `WRITE` | Organization-dependent | An insert: index change plus data page plus, on a full index page, a **split** |
| `UNLOCK` | Releases locks the run unit holds | A runtime-internal operation; on a mount with no lock facility it has nothing to release |

Two verb-level facts matter for everything that follows. First, on an indexed file **`REWRITE` and `DELETE` are both index operations as well as data operations** — you cannot touch a record without touching the structure that finds it. Second, **`OPEN I-O` plus `READ WITH LOCK` is the only combination in which the record contract is fully engaged**; read-only paths (`OPEN INPUT`) never take a lock at all, which is exactly why the honest exception in §12 works.

### 2.4 Status codes, and the ones that mean "somebody else has it"

The COBOL runtime communicates all of this through the file status key, and the values are implementation-specific. The ones verified in this pass:

| Runtime | Meaning | Code | Source |
|---|---|---|---|
| GnuCOBOL | An attempt to read a locked record without `WITH WAIT` is "immediately aborted and a file status of 51 will be returned" | 51 | GnuCOBOL Programmer's Guide |
| GnuCOBOL | `SHARING WITH NO OTHER`: another program's `OPEN` fails "with a file status of 37 (PERMISSION DENIED)" | 37 | GnuCOBOL Programmer's Guide |
| Micro Focus | "returned by an OPEN statement and indicates that the file is locked" | 9/065 | Sharing Files chapter |
| Micro Focus | "returned by a READ, DELETE or REWRITE statement and indicates that the record is locked" | 9/068 | Sharing Files chapter |
| Micro Focus | "the maximum number of permitted locks has been reached" | 9/213 | Sharing Files chapter |

Read that table as the definition of the failure in §7. Every one of those codes exists to tell a COBOL program "another job holds this". **If no code is ever returned, no other job ever held it** — as far as the program can know. A program that runs a decade of nightly batches on a real filesystem and has never seen a 51 or a 9/068 has never had a lock conflict worth reporting; move it to a mount with no locks and the silence is indistinguishable from success.

---
## 3. The Record Contract as a Transaction

### 3.1 Two statements, one transaction

The idiom every COBOL programmer writes when money moves:

```cobol
    MOVE '0000000042' TO ACCT-KEY
    READ ACCT-FILE KEY IS ACCT-KEY WITH LOCK
        INVALID KEY ...
    END-READ
    COMPUTE WS-INTEREST = WS-BALANCE * WS-RATE
    ADD WS-INTEREST TO WS-ACCRUED
    REWRITE ACCT-RECORD
    END-REWRITE
```

That is a **two-phase operation expressed as two statements**. Between the `READ` and the `REWRITE` the runtime must guarantee that no other run unit writes that record — because the program's arithmetic was computed from the value it read, and a `REWRITE` replaces the *entire* record, not a field. If another job inserted a fee between the `READ` and the `REWRITE`, the `REWRITE` silently discards it: the program has no way to express "update only this field", so it must hold the whole record for the duration of its decision. That is the contract, and the lock is the only thing enforcing it.

The documentation of the lock's lifetime is, read carefully, a specification of the transaction's boundary:

- **Single record locking** (the default): "Each new i-o operation on the file releases any previous lock" (Micro Focus, Sharing Files). GnuCOBOL: "the next I/O statement your program executes, except for START, will release the lock".
- **Multiple record locking** (`WITH LOCK ON MULTIPLE RECORDS`, or `LOCK ON`): locks accumulate "until the program holding the lock terminates, or ... executes a CLOSE statement ... or ... executes an UNLOCK statement ... or ... executes a COMMIT statement or ... executes a ROLLBACK statement" (GnuCOBOL). Micro Focus lists the same releases plus "Deletes the locked record".
- **A read on an `INPUT`-only file never takes a lock**: "For files opened for INPUT, the READ, READ WITH LOCK or READ WITH KEPT LOCK statements do not acquire a record lock" (Micro Focus, READ statement general rules).
- **Even a held lock is not a read barrier by default**: Micro Focus's `LOCKTYPE` default of `0` means "Programs can read locked records, but not access them in other ways"; `1` means "Programs cannot access locked records at all", and the documentation adds that under `1` "the contents of the record area following the read are undefined".

So the transaction is: *acquire, read, decide, write, release* — where "decide" is arbitrary application time and the *only* guarantee of isolation is the runtime's ability to make another job's attempt to write fail with a locked-record status.

### 3.2 What happens if the job abends between the two

Per the documented release rules, a terminating run unit releases its locks. A job that dies after `READ ... WITH LOCK` and before `REWRITE` therefore leaves the record **unmodified** and the lock **gone** — the update is lost, but the file is consistent. That is the good outcome, and on a local filesystem it is the common one: two coherent values, one abandoned decision.

The dangerous window is not between the statements; it is *inside* the `REWRITE`, because the replacement is not one write. An indexed rewrite mutates a data page and the index structure that locates it, and the runtime buffers both. Micro Focus's File Handler documentation exposes exactly these buffers, which is the most useful evidence available about what the runtime actually does:

| Option (Micro Focus File Handler) | Documented behaviour |
|---|---|
| `FSIDXINTEGRITY` | "Writes to disk any changed nodes held within the File Handlers index cache, before returning status information to the client program" — i.e. **index nodes are cached and written back**, and by default not necessarily before the status returns |
| `WRITETHRU` | "Determines whether to write file modifications out to disk immediately. Alternatively, the modifications may be buffered internally, either by the COBOL system or by the operating system, and flushed to disk at a later stage" |
| `INDEXCOUNT` / `NODESIZE` | "the number of index nodes to be cached for an indexed file"; "the size of the index nodes to use for an indexed file" |
| `LOG` | "Specifies whether any unusual file-related situations, such as corrupted files, or automatic file recovery, are noted in a log file" |
| `FASTREAD` | "When reading an indexed file, specifies whether or not the File Handler performs extra checking to ensure data integrity" |

Read the `LOG` row again: a production COBOL file handler documents *automatic file recovery* as a feature. It exists because the index and the data can disagree after a crash, and the vendor built a repair path. That is the honest shape of the problem: a crash mid-rewrite is a multi-page inconsistency risk even on a correct filesystem, mitigated by buffered-write options, a log, and a recovery utility. On a mount where every write is a whole-object replacement and there is no lock, the *same* risk is present with none of the mitigations, and the repair utility is now running against a file that another job is racing.

### 3.3 What the standard requires, and what a runtime may do when it cannot lock

The governing document is ISO/IEC 1989:2023, *Information technology — Programming languages, their environments and system software interfaces — Programming language COBOL*, Edition 3, Version 1, published 31 January 2023 (1264 pages; verified via the BSI/DIN listing of BS ISO/IEC 1989:2023-02-07 and the Standard Norge catalogue, both checked 23 December 2026). Its stated scope is narrow in a way that decides this guide's argument:

- The standard specifies "the elements of the language for which a conforming implementation is required to supply a definition" and "the elements of the language that are dependent on the capabilities of the processor".
- It explicitly does **not** specify, among other things, "the sharing of objects and resources other than files among run units."

That is the whole answer to "what does the standard require of record locking": the standard models **file** sharing and record locking as language-visible behaviour (the `LOCK MODE` clauses, the `WITH LOCK` phrase, the record-locked status), and leaves the mechanism — and the set of processor capabilities on which the mechanism depends — to the implementation. There is no clause requiring, say, `fcntl`, a lock server, or byte-range locks, because the standard has no vocabulary for them.

The clause text itself is behind a paywall and was **not read** in this pass; every quotation of locking semantics in this guide is therefore from an implementation's manual, and is labelled as such. That limitation is recorded in §16.

What a runtime may do when it cannot lock is documented, and it is worse than an error:

> "Not all GnuCOBOL implementations support file sharing and record-locking options. Whether they do or not depends upon the operating system they were built for and the build options that were used when the specific GnuCOBOL implementation was generated." — GnuCOBOL Programmer's Guide, §2.2.8.

The program is not told. There is no status code for "this build cannot lock". A COBOL program that compiles and runs against such a build behaves exactly as it would on a build that can, until the day two jobs overlap. GnuCOBOL also documents that specifying `SHARING WITH NO OTHER` disables record locking ("If the SELECT statement or file OPEN specifies SHARING WITH NO OTHER, record locking will be disabled"), and that even where locking exists it "will not work with ORGANIZATION SEQUENTIAL ... or ORGANIZATION RELATIVE files" in some builds. So the language permits an implementation in which the isolation half of the contract is simply absent, and the only observable difference is the absence of an error.

---

## 4. How the Runtime Enforces It

This section is about mechanisms, and it is the section with the most honest gaps, because the mechanism is rarely documented at the level of detail a performance engineer wants. What is documented is enough.

### 4.1 GnuCOBOL

GnuCOBOL is the open-source Linux COBOL compiler, and its manual describes a **two-layer** enforcement that is unusually explicit:

1. **File-level exclusion** is done with an operating-system call, not the indexed library: "GnuCOBOL controls concurrent-file access at the highest level through the concept of file sharing, enforced when a program attempts to open a file. This is accomplished via a UNIX operating-system routine called fcntl." `SHARING WITH NO OTHER` / `READ ONLY` / `ALL OTHER` map to `OPEN` attempts that fail with status 37. Two consequences: file sharing works only where `fcntl` works (the manual notes MinGW builds cannot do it), and file-level exclusion is a **POSIX advisory lock on an open file descriptor** — the very thing a FUSE mount over an object store does not carry to the store.
2. **Record-level locking** is delegated to the indexed-file library: "Record-locking is supported by advanced file-management software built-in to the GnuCOBOL implementation you are using. This software provides a single point-of-control for access to files — usually ORGANIZATION INDEXED files. One such runtime package capable of doing this is the Berkeley Database (BDB) package."

And the record-level layer is **not on by default**. The `DB_HOME` run-time variable is what turns it on: "If your GnuCOBOL build uses the Berkeley Database (BDB) package, use this environment variable to specify the folder in which the lock management files to be associated with all non-SORT files opened by the program will be stored... **Having this variable defined will activate record locking features** on the READ statement, REWRITE statement and WRITE statement." The same paragraph adds that `ORGANIZATION INDEXED` files "will also have their data file allocated in the folder pointed to by this environment variable, if it exists."

Two facts fall out of that sentence, and both are load-bearing for this guide:

- **The locks are files, in a directory the operator chose.** Not a property of the data file, not a server, not a protocol. `DB_HOME` is where the lock manager's state lives; if that directory is per-container or per-host, then so is the mutual exclusion. Two hosts mounting the same bucket with `DB_HOME` on their own local disks have **two independent lock managers that will never see each other**. That is not a misconfiguration; it is the only configuration that works at all.
- **The data file can be relocated by the lock configuration.** Setting `DB_HOME` can move where an indexed file is allocated, which is a deployment footgun worth checking in any real installation before asserting which path a file is actually on.

Berkeley DB's own documentation explains what those "lock management files" are and why they cannot be elsewhere. "A Berkeley DB environment is an encapsulation of one or more databases, log files and region files. Region files are the shared memory areas that contain information about the database environment..."; by default "the databases, shared regions (the locking, logging, memory pool, and transaction shared memory areas) and log files will be stored in a single directory hierarchy"; and "any applications using the same databases must share an environment if consistency is to be maintained between them" (Oracle Berkeley DB, Database Environment, checked 23 December 2026).

Finally, GnuCOBOL does not ship one indexed format. The manual lists the selectable handlers as `CISAM, DISAM, VBISAM, BDB, LMDB` (`format=ixhandler`). So "a GnuCOBOL indexed file" names a *contract*, not a layout — which is §5's point.

### 4.2 Micro Focus / OpenText COBOL (the File Handler, and Fileshare)

The Micro Focus documentation is the most detailed public description of the mechanism, and it names three distinct places a record lock can live — which is exactly the taxonomy the thesis needs:

| `LOCKTYPE` value | Where the lock lives | Documented wording |
|---|---|---|
| `0` (default) | In the file, as lock state | "Programs can read locked records, but not access them in other ways. This is the standard method with this COBOL system" |
| `1` | On the record itself, blocking reads | "Programs cannot access locked records at all. This is as in languages other than COBOL" |
| `2` | **In a separate lock file** | "Creates a new file with the same basename as the file being opened but with a `.lck` extension. Any record locks are recorded in this file" |

Alongside `LOCKTYPE`, the File Handler has options that make the rest of the mechanism visible from the outside:

- `READSEMA` — "Specifies whether the system attempts to gain a semaphore for shared files when I/O operations are performed that do not modify the file."
- `FILEMAXSIZE` — "Specifies the size in bytes for holding offsets used in locking calls". Its warning is the single most quotable sentence in this whole research pass for §10's argument: "Programs sharing the same file all need to use the same FILEMAXSIZE settings to ensure semaphores and record locks are handled correctly, **thereby avoiding potential file corruption in shared files**." A vendor documenting that mismatched *lock configuration* causes *file corruption* has told you what the storage layer must provide: a shared, coherent lock space.
- `RETRYLOCK`, `RETRYOPEN`, `RETRYTIME`, `SKIPLOCK`, `STARTUNLOCK`, `IGNORELOCK` — the retry/advance semantics that a multi-user runtime needs, all of them preconditions on a lock facility existing.
- `FHREDIR` — "Specifies whether files can be handled by a remote server using Fileshare"; and `COMMITFLUSH` is documented "In the context of a program that is not using FILESHARE", which is the documentation admitting the two architectures: locks applied to a file in the filesystem, or locks applied by a **server process**. Fileshare is the vendor's own record-locking file server — the existence proof that the locking problem was solved by adding a server, not by hoping the filesystem would do it.
- `IDXFORMAT` — 8 means "a single file (as opposed to the usual `.idx` and `.dat` files)"; the traditional layout is **two files, an index and a data file**. On a mount where a rename is non-atomic and there is no cross-file atomicity, a two-file index/data pair is two independently-replaced objects.

### 4.3 IBM COBOL for Linux on x86

IBM publishes a Linux COBOL compiler, and its language reference documents the locking *semantics* precisely — including the single/multiple distinction — without documenting the mechanism. The `DELETE` statement page is representative: "If single record locking is specified for the file connector associated with file-name-1: a lock held by that file connector on the deleted record is released at the completion of the successful execution of the DELETE statement; a lock held by that file connector on another record is released at the beginning of the execution of the DELETE statement. If multiple record locking is specified..., all locks held on the deleted record are released at the completion of the successful execution of the DELETE statement" (IBM COBOL for Linux on x86 1.2.0, page last updated 25 May 2026).

Which system call, which lock table, which file — not stated on the pages reviewed. **Marked unverified** (§16): this guide does not assert how IBM COBOL for Linux implements record locks on Linux, only that it documents their semantics.

### 4.4 The common shape

Across all three, the enforcement stack is the same three layers, and the mount touches the bottom one:

```
  application        READ ... WITH LOCK / REWRITE / DELETE      (per record)
  runtime            lock manager  +  page/index cache          (per record / per page)
  storage            fcntl locks, lock files, lock server,       (per file)
                     offset-addressed writes                     (per byte range)
```

Nothing in the top two layers is negotiable, because the application written twenty years ago depends on them. The bottom layer is where a mount either provides what they need or does not. s3fs provides: object GET/PUT, a local cache, and no locking whatsoever ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §2.1, §4.2).

---

## 5. What an Indexed File Is on Disk

### 5.1 A structure with nodes, plus data

Whatever the handler, an indexed file on Linux is **an index structure plus records**, and the index is made of fixed-size nodes that are read, modified and written as units. The Micro Focus option list is the cleanest public evidence, because it lets you see the nodes from the configuration file: `NODESIZE` ("the size of the index nodes to use for an indexed file"), `INDEXCOUNT` ("the number of index nodes to be cached for an indexed file"), `FSIDXINTEGRITY` ("changed nodes held within the File Handlers index cache"), `IDXDATBUF` ("the size of buffer used when accessing the data portion of a file with organization INDEXED"). GnuCOBOL's manual, as quoted in §2.1, declines to describe the layout at all because it varies by handler.

On the mainframe the same structure is documented by IBM at the level of control intervals and control areas: a control interval is "a fixed-length area in which VSAM stores records" and "is the unit of transfer between VSAM and disk storage"; records are inserted in key order "because of free space allocated within the data set", and — the sentence that matters most here — "Relative byte addresses of records can change because of control interval or control area splits" (IBM, VSAM data set characteristics, checked 23 December 2026). A split is not a small operation: IBM's own documentation on the `JRNAD` exit exists to let a program *cancel* a split, precisely because a split is a data-movement event that "might adversely affect other users of the data set" (IBM z/OS, Control Interval Splits).

### 5.2 Why one record change is a multi-page read-modify-write

Take the smallest interesting case: replace one record in an indexed file.

1. Descend the index to find the leaf node containing the key. Leaf nodes are pages; they are read.
2. Read the data page holding the record. Data pages are pages; they are read.
3. Write the modified record into the data page. If the record grew or the page is full, the page may need room — a split, which allocates and writes pages and then updates the parent node.
4. Update the key's entry in the leaf node (position, length, address) and write the leaf node.
5. In the split case, write the parent(s) up the tree and possibly a new root.

So one `REWRITE` is **up to a handful of page reads and page writes, and an insert can rewrite the topology of the index**. Every one of those writes is a modification of a byte range inside one file, at an offset the runtime computed from what it read a moment ago. That is the definition of a read-modify-write across a range the runtime believes is coherent — and it is why the runtime insists on holding a lock that covers both the index node and the record.

The sizes make the point concrete without any invented benchmark. A page is on the order of 4 KB (the file handler's `NODESIZE` is configurable; VSAM's CI is configurable — IBM's allocation documentation lists "CI size: The size of the control interval for the data component of the data set" among the characteristics "you can specify... when you allocate a VSAM data set"). Changing *one byte* of a page means writing *the page*, and the page is whatever the structure says a node is. There is nothing in this design that knows how to write four bytes at an offset and leave the rest alone, because "the rest" includes the node pointers, free-space counts and key offsets that the next reader will trust.

### 5.3 Why the object store does not merely slow this down

On a POSIX filesystem, a page write at a fixed offset inside a stable file is the native operation: `pwrite(2)` at the offset, one file, one identity, and — on a local filesystem — an atomic-enough 4 KB sector-level update, plus `fsync` ordering when the runtime asks for it. On s3fs:

- There is **no range write**. A modification to any byte means the object is re-uploaded: the README states that "random writes or appends to files require rewriting the entire object, optimized with multi-part upload copy" — the untouched parts are copied server-side as multipart parts, but the object identity is replaced ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §3.1, §4.2 for `multipart_copy_size`, `max_dirty_data`).
- There is **no lock**, so the index node the runtime read is not guaranteed to be the index node still present when its write lands ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §8).
- There is **a local cache of pages**, and the page write-back is the runtime's decision, not the application's. This is the crux, and Berkeley DB documents it in its own words, in a section titled "Remote filesystems":

> "When Berkeley DB database environment shared memory regions are backed by the filesystem, it is a common application error to create database environments backed by remote filesystems such as the Network File System (NFS), Windows network shares (SMB/CIFS) or the Andrew File System (AFS). Remote filesystems rarely support mapping files into process memory, and even more rarely support correct semantics for mutexes if the mapping succeeds. For this reason, we recommend database environment directories be created in a local filesystem."
>
> "...different machines will see different versions of these shared region files, and the behavior is undefined."
>
> "However, it is difficult (or impossible) for modifiable databases on remote filesystems to be accessed from multiple systems simultaneously. The reason is the Berkeley DB library caches modified database pages, and when those modified pages are written to the backing file is not entirely under application control. If two systems were to write database pages to the remote filesystem at the same time, **database corruption could result**. If a system were to write a database page back to the remote filesystem at the same time as another system read a page, **a core dump in the reader could result**."

That is the vendor of the indexed-file library, writing about *NFS*, saying the exact two sentences this guide needs: cached page write-back plus two hosts equals corruption, and cached page write-back plus one reader equals a crash. s3fs is not mentioned in that text, and it does not need to be: it is a weaker remote filesystem than NFS on every property named there, and it is not the file's identity that travels between writes — it is a whole new object.

So the failure is categorical for three independent reasons, any one of which would be enough:

1. **Granularity**: a page write becomes a whole-object write, so two jobs' page writes are two whole-object replacements, not two non-overlapping byte ranges.
2. **Exclusion**: no lock is taken at the mount, so the runtime's "I hold this record" statement is local to the host that believes it.
3. **Coherence**: each host's page cache is the truth until it flushes, and the last flush wins the entire file — including the parts of the index that the other job had already updated.

The performance argument ("it is slow") is real and irrelevant beside those three.

---
## 6. What s3fs-fuse Provides, in One Page

This is the short list; the mechanism behind each row is owned by [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §3.1 (emulation map) and §4.2 (options), and is not re-derived here.

| What COBOL needs | What the mount gives | What fails first |
|---|---|---|
| A **stable file identity** across a job's lifetime: the pages you read are the pages you write | Every modification replaces the object; the old version ceases to be the file | The second writer's `PUT` becomes the file; the first writer's changes are gone with the old object |
| **Record lock** (`READ ... WITH LOCK`) that a second run unit can observe | No lock option, no lock protocol, "no coordination between multiple clients mounting the same bucket" (README) | Both jobs are told the lock was granted. Neither gets 51 (GnuCOBOL) or 9/068 (Micro Focus). Nothing is reported |
| **File lock** (`SHARING WITH NO OTHER`, implemented via `fcntl` in GnuCOBOL) | No `fcntl` across hosts; no lock carried to the store | Both `OPEN I-O` succeed on both hosts; status is 00 where a 37 was designed |
| **In-place page write** at a computed offset | Whole-object re-upload, "optimized with multi-part upload copy" | Granularity: one 4 KB node change = one whole-object mutation; on a two-file `.idx`/`.dat` layout, two independent replacements |
| **Atomic multi-page update** (data page + index node) with crash consistency | No transaction; S3 guarantees per-key atomicity only — "you will get either the old data or the new data" ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §2.2), not multi-page consistency inside a file | A crash between the data page and the index node leaves them disagreeing; a second job's `PUT` makes the disagreement permanent |
| **`fsync`/`CLOSE` as the commit point** | Modified data uploaded at `fsync`/`flush`; the FAQ states that after `close` returns in userspace all modified data has been uploaded (sibling §3.1) | `CLOSE` returning 00 means "this host's version is now the object" — it says nothing about whether another host's version arrived later |
| **Sequential read** of a sealed file | Good: one `GET`, then cached; this is the case s3fs was built for | Staleness, not failure: a cached object is served from local disk, so a reader may keep reading a version that is no longer in the bucket |
| **Keyed (random) read** on an indexed file | Whole-object `GET` into a local cache, then the runtime's own index descent | The index descent now happens over a *cached copy of the whole file*, so a keyed read can succeed against bytes that no longer exist in the bucket |
| **`START` positioning** and a coherent listing | `LIST` is paginated (default 1,000 keys) and is not a snapshot (sibling §2.1) | A directory-based "is the file there / is it complete" test is not a point-in-time answer |
| **Append** (sequential output written in place) | Emulated as a full-object rewrite | Cost first, correctness second: an append job's flush replaces the object another job may be reading |

Nothing in this table is an s3fs defect. Each row is a documented property of translating file calls into object requests, and the sibling guide's §3.2 makes the useful distinction: the cost problems are designable-around, the staleness problems are configuration, and the atomicity problems "have no configuration answer".

---

## 7. The Failure Walkthrough

### 7.1 The setup

Two COBOL jobs, one indexed file, two mounts of one bucket.

| Element | Value |
|---|---|
| File | `ACCT-MASTER`, `ORGANIZATION INDEXED`, `ACCESS MODE DYNAMIC`, prime key `ACCT-KEY`, opened `I-O` by both jobs |
| Job A | `ACCT-ACCRUAL` — reads sequentially, computes interest, `REWRITE`s each record |
| Job B | `ACCT-FEE` — reads by key, adds a fee, `REWRITE`s each record |
| Hosts | `host-a` and `host-b`, each mounting the same prefix with s3fs-fuse |
| Locking | Single record locking, `WITH LOCK` on each `READ` (manual) or `LOCK MODE IS AUTOMATIC` |
| Where the lock manager lives | GnuCOBOL + BDB: `DB_HOME` on each host's local disk. Micro Focus: `LOCKTYPE 0` (in-file) or `2` (`.lck`) |
| What each job checks | `FILE STATUS` after every I/O statement; a control total; a printed record count |

Both jobs are correct COBOL. Neither has a bug that a code review would find. Each would be correct on a local filesystem or on NFS with working locking. (The figures used in this walkthrough — record counts and totals — are illustrative placeholders, not measurements.)

### 7.2 The interleaving

`v1` is the object as it sits in the bucket at the start. Each `PUT` replaces it entirely.

| t | Job A (host-a) | Job B (host-b) | The bucket |
|---|---|---|---|
| 0 | `OPEN I-O` → status 00 | `OPEN I-O` → status 00 | `v1` |
| 1 | `READ ... WITH LOCK` key 0042 → lock granted **locally**, status 00 | — | `v1` |
| 2 | computes interest 412.37 on the balance it read | `READ ... WITH LOCK` key 0042 → lock granted **locally**, status 00 (its lock manager has never heard of host-a) | `v1` |
| 3 | `REWRITE` → dirty page in a local cache; flush → **whole-object PUT** of `v2` (v1 + interest) | computes fee 5.00 on the balance it read | `v2` |
| 4 | `CLOSE` → status 00 | `REWRITE` → flush → **whole-object PUT** of `v3`, built from its own cached `v1` + fee | `v3` — **interest gone**, index as of `v1` plus B's insert |
| 5 | job ends: "records processed 41,206, control total 8,412.37, status 00" | job ends: "records processed 3,882, control total 1,150.00, status 00" | `v3` |

Job A saw: 00, 00, 00. Job B saw: 00, 00, 00. The status codes a real filesystem would have used to stop this — 51 or 9/068 on B's `READ` — were never generated, because **the code that generates them lives in a lock manager that was never consulted across hosts**. Job B's page cache held `v1`'s index node and `v1`'s data page; when it flushed, it wrote its whole file, and the file it wrote did not contain job A's record.

Two details make it worse rather than merely bad:

- **It is not "last record wins", it is "last flush wins the file".** Job A's 41,206 record updates were all in one object. Job B's single flush replaced the object. So the loss is not proportional to the overlap on one key — it is the whole of job A's work from its last flush onward.
- **The index is the part that corrupts silently.** If B's cached index node predates an insert or a split that A performed, `v3`'s index and `v3`'s data pages disagree: keys present in the data with no index entry, or an index entry pointing at a page that no longer holds the record. Berkeley DB's documentation predicts both outcomes exactly: "database corruption could result", and for a concurrent reader "a core dump in the reader could result" (Oracle Berkeley DB, Remote filesystems). The COBOL layer sees only what its handler returns — and the handler is now walking a structure that describes a file that no longer exists in that shape.

### 7.3 Which status each program sees, and why it reports success

| Statement | On a filesystem with working locks | On the s3fs mount |
|---|---|---|
| B's `READ ... WITH LOCK` while A holds | 51 (GnuCOBOL) / 9/068 (Micro Focus), or blocks with `WITH WAIT`/`RETRYLOCK` | 00 — the lock is granted by host-b's own lock manager |
| B's `REWRITE` after A's | `INVALID KEY` or a version conflict, depending on the handler | 00 — the write succeeded as far as host-b's mount is concerned |
| `CLOSE` | Flush succeeded | 00 — `s3fs_flush` uploaded an object; the upload *did* succeed |
| Application-level | Retry or abend | "success" |

The last row of that table is the thesis in one line. **Every layer told the truth about what it did.** The lock manager granted a lock — on this host. `REWRITE` wrote a record — into this host's cache. `CLOSE` flushed — it uploaded a complete, valid, atomically-replaced object. S3 replaced the key atomically — AWS guarantees "you will get either the old data or the new data, but never partial or corrupt data" for a single key (quoted in [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §2.2). Nothing returned an error because nothing failed. The invariant that the program asserted — "no other job changed this record while I held it" — was never a storage-layer fact, it was a local one.

### 7.4 The single-writer case also degrades

Single-writer is the honest good case (see §12.2), and it is still not free. The modes of degradation, in the order they are likely to be noticed:

1. **A cached page served after the file has moved on.** s3fs keeps a local data cache (`use_cache`, plus the FUSE page cache); `stat` answers can be up to `stat_cache_expire` old (default 900 s, sibling §4.2). A reader that opened the object before a rewrite, or that has a warm cache, serves bytes from a version that is no longer the key's value. The program's `READ` returns 00 and a record that exists in its cache. This is "a range GET that returns a stale page" in practice: the mount satisfies the read locally, so the staleness is invisible to COBOL.
2. **Every rewrite re-uploads the whole object.** A job that changes tens of thousands of records on a multi-gigabyte file performs one whole-object mutation per record change (or per dirty flush, depending on `max_dirty_data`), each consisting of multipart part copies of the untouched data and an upload of the changed pages. The cost is bounded by the sibling's arithmetic, not by this guide's: request charges at the PUT rate for a whole object per change, plus the `COPY` work ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §10.3). The correctness cost is the one above: **you cannot run a second reader during the job and call the result a snapshot of anything**, because the file has no stable identity while a job is rewriting it.
3. **A crash loses everything since the last flush, silently.** `max_dirty_data` (default 5120 MB, sibling §4.2) bounds how much dirty data can accumulate locally. A job killed at 03:00 has uploaded whatever it flushed and nothing else; the file is a coherent *older* version. No status code was returned to anyone — there was no longer a process to return one to.
4. **`CLOSE` succeeded, so the job thinks it committed.** And it did: its version is the object. What the program cannot know is whether a later `PUT` — from a retry, a rerun, an operator, or a second job — supersedes it. There is no sequence number and no generation on the file; "which run's output is this" is not answerable from the object.

Point 4 is the one to carry into §13: a single-writer pipeline is safe only for as long as *single-writer* remains true, and "single-writer" is an assumption enforced by a scheduler, not a property of the mount. The scheduler's guarantee is exactly as good as the discipline of the next operator who reruns a failed step at 02:00 while the original is still running.

---
## 8. The z/OS Facts, Stated Correctly

### 8.1 VSAM is not a file on a mount

On z/OS a COBOL program's `SELECT ... ASSIGN TO ACCTMAST` does not name a path. It names a `DDNAME`, and the DD statement resolves to a data set. For an indexed file that data set is a **VSAM cluster**, catalogued in the ICF catalog, comprising a **data component** and an **index component** — IBM's own allocation documentation: "VSAM associations: Providing a name for the data component and index component of a VSAM data set allows you to process the data portion separately from the index portion" (IBM, VSAM data set characteristics, checked 23 December 2026).

The program reaches it through an **access method**, not through the file hierarchy: an `ACB` (access method control block) and `RPL`s (request parameter lists) generated by macros, or the COBOL runtime issuing the equivalent on the program's behalf. That is what "VSAM access is through the access method against a volume, with its own locking and its own buffers" means, and each of the three parts is documented:

**Its own buffers.** The `ACB` macro allocates data and index buffers sized in control intervals: `BUFND` "specifies the number of I/O buffers that VSAM is to use for transmitting data between virtual and auxiliary storage. A buffer is the size of a control interval in the data component"; `BUFNI` does the same for "the contents of index entries ... for keyed access. A buffer is the size of a control interval in the index" (IBM z/OS 3.1.0, ACB macro, checked 23 December 2026). Buffering is a property of the access method, configured per file, invisible to the program. Note the repeated caveat in that page's own text: these parameters have "no effect for UNIX files" — the access method knows the difference.

**Its own locking.** VSAM's sharing is a dataset-level property with a defined vocabulary: "Share cross region: Specify how the cluster can be shared among users on one system: 1: ... by any number of users for read processing or accessed by only one user for read and write processing. 2: ... by any number of users for read processing and accessed by one user for write processing. 3: ... fully shared by any number of users. 4: ... fully shared by any number of users, and buffers used for direct processing are refreshed for each request" (IBM, VSAM data set characteristics). At record level the mechanism is RLS (Record Level Sharing), where the lock owner is a named entity: the `ACB` macro's `SUBSYSNM` parameter is documented as used "by CICS to specify a unique name for the CICS region. This name and the RPL LUWID are used by RLS to form the lock owner name for record locks obtained for CICS transactions" (IBM z/OS 3.1.0, ACB macro). VSAM even exposes the control intervals to user exits for exactly this purpose: "You might also want to use the JRNAD exit to maintain shared or exclusive control over certain data or index control intervals" (IBM z/OS 3.1.0, Control Interval Splits).

**Its own structure.** IBM documents a KSDS as follows: "In a key-sequenced data set, logical records are placed in the data set in ascending collating sequence by a field, called the key... The key must be in the same position in each record, the key data must be contiguous, and each record's key must be unique. After it is specified, the value of the key cannot be altered, but the entire record can be erased or deleted... When a new record is added to the data set, it is inserted in its collating sequence by key" (IBM z/OS 3.2.0, Key-sequenced data sets, page last updated 29 April 2026). The stored unit is the control interval — "a fixed-length area in which VSAM stores records. It is the unit of transfer between VSAM and disk storage" — with free space reserved per CI and per CA ("Freespace percent CI", "Freespace percent CA": "the percentage of each control interval that is to be set aside as free space when the VSAM data set is initially loaded, during a mass insert, and after a CI-split"). And the consequence for anyone holding a physical address: "Relative byte addresses of records can change because of control interval or control area splits" (IBM, VSAM data set characteristics).

That is the whole of §5, restated in mainframe vocabulary: a keyed update is a multi-page read-modify-write, the topology can change under you, and the exclusion is provided by the access method because the volume underneath it does not provide it.

### 8.2 What z/OS does when you point an access method at a UNIX file

There is a supported path from a z/OS program to a byte-stream file, and IBM documents exactly how far it goes:

- "Programs can access the information in UNIX files through z/OS UNIX system calls or through standard z/OS access methods and macro instructions. To identify and access a data file, specify the path leading to it." The UNIX files may live on "z/OS file system (zFS), Network File System (NFS), and temporary file system (TFS)" (IBM z/OS 3.2.0, Processing UNIX files with an access method, page last updated 29 April 2026). So a z/OS COBOL program *can* read a file over NFS — as a byte stream, via `PATH=` on the DD statement.
- "You can access a UNIX file through BSAM or QSAM (`DCB DSORG=PS`), BPAM (`DSORG=PO`), or **VSAM (simulated as an ESDS)**."
- "**When you use simulated VSAM, the application program sees the UNIX file as if it were an ESDS.** Because the system does not store UNIX files as ESDSs, the system cannot simulate all the characteristics of an ESDS" (IBM z/OS 3.2.0, Simulated VSAM access to UNIX files).
- The access method page adds the boundaries that matter: "Data set labels and unit control blocks (UCBs) do not exist for UNIX files"; "the system maintains record boundaries [for MVS data sets]... That is not true with byte-stream files such as UNIX files, but the access method adds metadata to define records if you specify `FILEDATA=RECORD`"; and the `ACB` macro page notes "STRNO >1 is not supported for UNIX files. If you specify a value greater than 1, OPEN fails", and `CNV` (control-interval access) "is invalid for UNIX files".

Read that list as IBM's own statement of the ceiling: against a byte-stream file, VSAM is **entry-sequenced only**. No key, no index component, no CI/CA structure, no RLS record locks. A KSDS cannot be a UNIX file, and a UNIX file cannot be a KSDS. What you get at best is a sequential read of records whose boundaries are described by side metadata.

### 8.3 Therefore: "a COBOL file on s3fs" is not a z/OS design

Three facts, each verified, close the z/OS half of the question:

1. **s3fs-fuse does not run on z/OS.** Its README: "s3fs allows Linux, macOS, FreeBSD, and AIX to mount an S3 bucket via FUSE" (checked 23 December 2026). z/OS is not in the list, and there is no FUSE path there to mount through.
2. **A z/OS COBOL program's indexed file is not reachable by a path.** It is a cluster named by a DD, opened through an access method, with buffering and locking owned by that access method. Replacing the mount underneath it is not a configuration change — it would mean replacing VSAM.
3. **The only path-shaped route is the one that removes the index.** `PATH=` plus simulated ESDS gives sequential access, which is the one access pattern that a FUSE-mounted object bucket serves well (§11, §12).

So the design people describe as "put the COBOL files on s3fs" is not a z/OS design at all. It is a **Linux** design, and it arrived with the migration described in §9. Say this out loud in a design review, because the appeal of the idea usually rests on a mental image of a mainframe file sitting in a bucket, which is a thing that does not exist.

---

## 9. The Linux COBOL Reality

### 9.1 How the question becomes real

The question only arises because COBOL left the machine. Three runtimes make it concrete, all verified at source in this pass:

| Runtime | Verified artefact | Locking evidence in its own documentation |
|---|---|---|
| **GnuCOBOL** (open source) | Programmer's Guide, HTML edition checked 23 December 2026 | `fcntl` for file sharing; BDB for record locking; `DB_HOME` for the lock management files; `SHARING WITH NO OTHER` returns status 37; a locked record read returns status 51 |
| **IBM COBOL for Linux on x86** | Language reference 1.2.0, statement pages last updated 25 May 2026 | Single vs multiple record locking semantics defined per statement (DELETE, READ, REWRITE); mechanism not documented on the pages reviewed |
| **Micro Focus COBOL Server for UNIX** | File Handler documentation at microfocus.com; the COBOL Server 12.0 for UNIX manuals are now also served from docs.rocketsoftware.com | `LOCK MODE` automatic/manual, single/multiple; `LOCKTYPE` 0/1/2 with a `.lck` lock file; semaphores (`READSEMA`); Fileshare as a remote lock server (`FHREDIR`) |

The moment a KSDS becomes "an indexed file in a directory", the access method's job is split in two: the runtime supplies the semantics (locks, page cache, index), and **the filesystem supplies the enforcement**. IBM's own documentation for Enterprise COBOL on z/OS can leave the mechanism implicit because VSAM answers the question. On Linux it cannot, and the runtimes answer it with `fcntl`, lock files, semaphores, shared-memory regions and lock servers — every one of which is a POSIX facility that a FUSE mount may or may not carry to the store.

### 9.2 Containerised COBOL, and the disk that is not shared

The second half of the migration is containers, and here the arithmetic is brutal: a container's local filesystem is not a shared filesystem.

Kubernetes documents `emptyDir` as "empty scratch space that is initialized when the Pod is assigned to a node, and is deleted when the Pod is removed from that node" (Kubernetes documentation, Volumes, checked 23 December 2026). That is the closest thing a pod has to "the local disk": ephemeral, per-pod, gone with the pod. The container image's own filesystem is worse for this purpose — it is an image layer, and the writable layer is per-container.

So the migration path for a COBOL batch estate looks like this, and every step is forced:

1. The batch moves to Linux containers (or VMs) to escape z/OS licence and skills costs.
2. The indexed files cannot live on the container's local disk, because the pod can be rescheduled and the file would die with it, and because there is more than one pod.
3. The files therefore need a **shared** filesystem — which is a real requirement, not a preference.
4. Someone notices the files are already in (or should be in) an S3 bucket, the bucket is cheaper than a managed NFS service, and s3fs exists.

Step 4 is where the category error is made, and it is made by a reasonable person solving the problem stated in step 3. The correct statement of step 3 is narrower than it looks: **what is needed is a shared filesystem with working record locks, not a shared view of a bucket.** Those are different products, and the guide that compares them is [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md).

### 9.3 Why the degradation is invisible in a container estate

Three properties of the container environment make it especially good at hiding this:

- **Each pod runs its own mount daemon and its own lock manager.** A GnuCOBOL pod with `DB_HOME` on a `emptyDir` has a lock manager that dies with the pod and never spoke to the other pod's. Two replicas of the same batch are two independent writers by construction.
- **Restart is normal.** A killed pod loses its cache and re-reads the object; the file looks fine. The failure surfaces later, as a data discrepancy, in a different system.
- **Health checks pass.** A pod that can `stat` and `GET` its input is "healthy". Nothing about the mount's health says anything about the isolation guarantee the program assumed.
- **Telemetry shows successes.** Jobs print status 00 and record counts. The mount logs uploads. There is no error anywhere in the stack to alert on.

### 9.4 The one-sentence version

A mainframe COBOL batch that was safe because the access method held the lock becomes a Linux COBOL batch that is safe only if the filesystem holds the lock — and on an s3fs mount, nothing does.

---
## 10. What Actually Works

The requirement to design against, stripped to its essentials: **a shared place where two run units can perform read-modify-write on the same record with mutual exclusion, and where the failure of that exclusion is reported.** Five candidates, each of which meets it in a different currency. No row is a recommendation of one product over another; the table is a cost/guarantee/breakage ledger.

| Option | What it costs | What it guarantees | What it breaks |
|---|---|---|---|
| **Local NVMe + replication** | Data is per-host; you must design the single-writer rule; snapshots/replication to be taken with the writer quiesced | Locks work (a real local filesystem), latency is real, no lock server | HA: the file dies with the host/pod. Cross-host access: none. A replicated *live* B-tree is a copy of an inconsistent structure unless the writer is stopped or the snapshot is atomic |
| **NFS (v3 or v4) with working locking** | An NFS server to run or rent; identity (uid/kerberos); managed NFS is roughly an order of magnitude dearer per GB than object storage ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §10) | Protocol-level byte-range (record) locks, mandatory on the server; atomic rename; close-to-open coherence | Locks are advisory and lease-bound (§10.2); a hard mount blocks on server failure; the lock manager is still a distributed system with a recovery protocol |
| **A real RDBMS** (Db2 LUW, PostgreSQL) | Schema, a rewrite or an access shim, DBA skills, backup/HA, and — for Db2 — licences | Transactions, row locks that fail loudly, crash recovery, one writer semantics per row, an audit trail that the file never had | The COBOL record-at-a-time model: `READ`/`REWRITE` become a `SELECT ... FOR UPDATE`/`UPDATE`, and the batch throughput model changes. The "file as interface" downstream (a downstream job that expects a file to arrive) also breaks |
| **An ISAM library on real storage, or a record server** | Another process or library, potentially a licence; the same two-file `.idx`/`.dat` discipline | The runtime's own record locking, on a filesystem that honours it | Still one server or one host; the failure domain is the server; you have added a component to the batch estate |
| **A queue / log** (SQS, Kafka, or a table + `SELECT ... FOR UPDATE`) | An application change: the job must consume and acknowledge, not read and rewrite | Delivery semantics, ordering, redelivery, no lost update by construction | It is not a file, so any code or vendor product that expects a path breaks. The sibling guide's §13.3 makes the point that "shared folder" requirements are often queues in disguise |

### 10.1 Local NVMe plus replication

The default answer for a single batch host, and the one that needs the least explanation: put the indexed file on the host's local disk, run one writer, and replicate or snapshot for recovery. It works because every layer is local — `fcntl`, page writes, index nodes, all of it.

Two caveats that bite in container estates:

- A pod's local disk is `emptyDir`, "deleted when the Pod is removed from that node" (Kubernetes documentation, Volumes). A replication scheme has to be outside the pod, and a file-level copy of a live indexed file is a copy of a structure that is being rewritten — take the copy with the writer stopped, or use a filesystem snapshot, or export from the file handler rather than copying bytes.
- "Replication" is not a shared filesystem. Two hosts with replicas are two writers with two versions the moment the scheduler lets both run. Replication is a recovery mechanism, and treating it as an availability mechanism for a writable indexed file is how the §7 failure arrives without any object store involved.

### 10.2 NFS, and the lease/lock distinction

The sibling guide owns the NFS comparison ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §2.3, §5, §8) and the alternatives landscape ([cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) §4.1). What matters here is one distinction that is routinely collapsed and that decides whether a COBOL job is safe:

- A **lock** is the per-file, per-range thing COBOL's record locking needs. RFC 8881's definition: "The term 'lock' is used to refer to byte-range (in UNIX environments, also known as record) locks, share reservations, ..." (RFC 8881, Definitions, checked 23 December 2026).
- A **lease** is the time-bounded grant of client state *under which* those locks are held: "A lease is an interval of time defined by the server for which the client is irrevocably granted locks. At the end of a lease period, locks may be revoked if the lease has not been extended. A lock must be revoked if a conflicting lock has been granted after the lease interval" (RFC 8881, Definitions).

So NFSv4's locking is not "locks plus a timer" — the lease **is** the recovery mechanism. A client that holds a COBOL record lock and then hangs stops renewing; the server revokes the lock when the lease expires; the other job's `READ WITH LOCK` then succeeds. That is the correct behaviour (it is how the protocol avoids a dead client blocking everyone) and it is exactly the case a COBOL program must handle with a status check and a retry rather than assume cannot happen. NFSv3 puts locking in a separate sideband protocol (NLM) rather than in the protocol ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §2.3).

Two practical notes from the vendors' own documentation:

- **`nolock` exists and is sometimes configured for performance or to avoid portmapper/NLM dependencies.** It turns NFS into s3fs on the record-contract question. If a COBOL job depends on `READ ... WITH LOCK`, `nolock` is a correctness change, not a tuning change.
- **Berkeley DB's documentation advises against putting the *environment directory* on any remote filesystem**, NFS included, because of shared-memory region coherence (Oracle Berkeley DB, Remote filesystems, quoted in §5.3). So even on NFS, the arrangement that is defensible is: **data and lock files on the NFS mount where the protocol's locks work, and the BDB environment directory local** — and that arrangement needs to be tested, because the GnuCOBOL manual ties the two together by way of `DB_HOME`.

### 10.3 A real relational database

If the program's requirement is genuinely "two jobs update the same account record", the component that has solved this for forty years is a database, and its guarantee is not a filesystem's. PostgreSQL's documentation is a compact statement of what the alternative looks like: `ROW EXCLUSIVE` lock mode "is acquired by the commands UPDATE, DELETE, INSERT, and MERGE", a `SELECT ... FOR UPDATE` acquires a row-level form, and "Two transactions cannot hold locks of conflicting modes on the same table at the same time" (PostgreSQL 13.3 Explicit Locking, checked 23 December 2026). A conflict is a **statement that waits or a deadlock error** — an event the application can see. There is no equivalent event on an s3fs mount.

What it costs is the thing the guide has to say plainly: the COBOL `READ ... WITH LOCK` / `REWRITE` idiom becomes a transaction; the keyed lookup becomes a primary-key index; and the "file" the downstream jobs consume has to be produced explicitly (which is where §11 comes in). If the estate is Db2 on z/OS, the closest Linux product is Db2 LUW, which keeps the SQL and the vendor but not the VSAM access method. None of this is cheap, and none of it is a reason to leave an indexed file on a mount with no locks.

### 10.4 The vendor's own record server

Micro Focus has shipped the answer for decades and it is a server: Fileshare, reached when `FHREDIR` is on, with locks applied by a server process rather than by the filesystem, and `COMMITFLUSH` documented "in the context of a program that is not using FILESHARE" — i.e. the documentation itself separates the two modes. If an estate is already standardised on that runtime, this is the option that changes nothing in the programs. It costs a server to run and licence, and it is still a single point of failure, which is the ordinary price of putting the lock in one place.

### 10.5 A queue, when the "file" is really a work item

If the two jobs are not sharing a record but handing work to each other — job A produces a file, job B consumes it — then no shared mutable file is needed at all, and a queue (or an object plus a manifest, §11) removes the conflict by removing the sharing. The sibling guide's argument applies unchanged: a filesystem is a poor queue because it has no acknowledgement, no redelivery and no ordering guarantee ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §13.3). For the case this guide is about — a batch that opens the *same* account master `I-O` as another batch — a queue is not an answer; it is a different design of the business process.

---

## 11. The Pattern That Fits

### 11.1 Put only closed, immutable, sequentially-read files on the object store

The object store is excellent at exactly one shape of COBOL output, and it is the shape that most COBOL batch produces anyway: **a file that is written once, closed, and then only read, in order, by someone else.**

| Qualifies | Does not qualify |
|---|---|
| End-of-day extracts, statements, regulatory files, archive of the day's inputs, sorted reports | `ACCT-MASTER` with `ORGANIZATION INDEXED` opened `I-O` |
| A file opened `INPUT` and never `I-O`, by any job, ever | Any file with an `ALTERNATE RECORD KEY`, because alternate keys mean a second index to keep consistent |
| One writer, one key per attempt, never overwritten | A file rewritten in place, appended to, or renamed into place |
| Read back by a sequential consumer, or by an analytics engine that reads objects natively | A file one job reads and another job updates, or two jobs update |

The test is mechanical, not aesthetic: **search the COBOL source for `OPEN I-O` and for `REWRITE`, `DELETE` and `WRITE` on that file. If any appears, the object store is the wrong storage for that file.** Four lines of grep in the source repository answer a design question that otherwise gets answered in a meeting.

### 11.2 Keep the live indexed file on local or real shared storage

The working set — the file the batches mutate — belongs on a filesystem that honours the contract: local disk for a single writer, NFS or a record server for more than one (§10). The bucket is a **publishing surface**, not a working set. This split is not a compromise; it is the standard shape of a batch estate that has an archive: the transient, contended, indexed thing lives where locks work, and the durable, immutable artefact lives where storage is cheap and durable.

### 11.3 The hand-off, done so that the completion signal is real

The POSIX habit — write `x.tmp`, rename to `x.csv`, let the consumer poll for `*.csv` — is correct on NFS and a hopeful idiom on s3fs; the sibling guide walks the failure through in [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §3.3 and §14. For a COBOL producer, the shape that works:

1. **The COBOL program writes its sequential extract to a local path**, closes it, and checks the status. It does not write to the mount, and it does not rename anything.
2. **An upload step puts the object exactly once, at a unique key.** Include the run identity in the key, not in the filename-vs-extension: `…/run=2026-12-23T2330Z-7f3a/ACCT.EXTRACT.001`, with the run segment new per attempt. No key is ever overwritten, so no lock is needed and no collision can lose a run.
3. **The manifest is written last, and it is the only completion signal.** It carries the run id, producer identity, file count, per-file byte size and SHA-256, plus the COBOL-side control totals (§13). A consumer polls the manifest key, not a prefix listing; a re-run is a new `run=` and an idempotent no-op on the consumer side. Full treatment, with the control-by-control table, in [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §14.4.
4. **Why rename cannot be the completion signal on s3fs.** rename is a server-side `CopyObject` followed by a `DeleteObject`; there is no rename API on a general purpose bucket; between the two calls both names exist and before the copy completes neither does; and a consumer's negative cache can hold "not found" for a name that now exists ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §3.1, §3.3). A rename-based completion signal fails in a way that produces both false positives (a consumer sees a file the producer has not finished with) and false negatives (a consumer's listing never shows it). The manifest is an assertion; a directory is a state.
5. **Read-only where possible.** Mount the archive prefix `-o ro` on the consumer side. This removes the entire class of "a job wrote the archive" incidents, and it also prevents a file handler from performing any recovery write into a file it should only be reading (§12).

### 11.4 The one COBOL-specific addition to the manifest

Put the control totals in the manifest. A container-batch's extract is only as good as the program's own summary, and a COBOL program usually computes one already: record count, hash total of keys, and the money total. Writing those three values into the manifest — alongside the file's SHA-256 — turns the hand-off from "a file appeared" into "a file appeared and asserts $X across N records". Section 13 is about why that assertion is the only thing that will catch the failure in §7.

---

## 12. The Honest Exception

### 12.1 The read-only lookup table

There is one COBOL pattern where an s3fs mount is not merely tolerable but a good fit, and it is a genuine exception rather than a softening of the thesis:

> A static, small, never-written reference file that everybody reads and nobody writes.

Examples: a branch-code table, a currency-rate table loaded each morning, a fee-schedule table, a country/regulatory-code list, a routing table. Open it `INPUT`, read it by key or sequentially, `CLOSE` it. Repeat, forever.

**When this is fine — the conditions, all of them:**

1. **Opened `INPUT` only, by every job.** Micro Focus documents that "For files opened for INPUT, the READ, READ WITH LOCK or READ WITH KEPT LOCK statements do not acquire a record lock" — so the locking machinery is not merely unenforced, it is not engaged. The mount's lack of locks is irrelevant because nothing asks.
2. **No `REWRITE`, no `DELETE`, no `WRITE` on the file.** Not "rarely"; never. The day one job writes it, §7 begins.
3. **Mounted read-only** (`ro`) on the reading side, so that a well-meaning edit or a runtime's recovery path cannot make the file mutable by accident.
4. **Small enough to read once and hold** — a few hundred KB to a few MB. The whole object is fetched once per working set and the runtime's index descent then happens in memory or in the local cache. This is the pattern the sibling guide calls s3fs's best case — "a single writer doing sequential write-once-read-many work with no rename and no locks", where the translation is "nearly perfect: one PUT per file, one GET per read" ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §3.4).
5. **A new version is a new key, not an overwrite.** `lookup_2026_12.dat`, not "overwrite `lookup.dat`". This sidesteps the stat/negative cache entirely: a consumer that has cached the old name never needs to be told it changed, because the name it reads is a different name. Overwriting a lookup table in place on a mount with a 900-second `stat_cache_expire` means some readers see the new rates and some see the old ones for a quarter of an hour.
6. **Its integrity is recorded.** The file's SHA-256 goes in the deployment record or the manifest; the jobs that read it log the version they read. Cheap, and it converts "we think everyone used the December table" into a checkable claim.

**Why this does not refute the thesis.** The thesis is about the *record contract*: mutual exclusion and in-place modification. A read-only lookup table asks for neither. Remove every write from the pattern and the failure mode described in §7 cannot occur — and note that this is not a claim that "read-only files are fine on object storage" in general; it is the narrower, checkable claim that a file with no writers has no lost updates. The moment the lookup table gains a writer (an operator "fixing a rate" through a mounted path, a nightly refresh job that rewrites it), it leaves this exception and becomes an ordinary indexed file on a mount with no locks.

### 12.2 The case against this guide's thesis

A guide that only argued one way would be a sales document. Here is the strongest honest case *for* the mount, and the places where this guide's framing overstates:

- **Most COBOL batch is single-writer and will stay that way.** §7's failure needs two concurrent writers on one file. An estate where a job dependency (`JCL`/`Control-M`/`Airflow`) actually serialises the jobs has no concurrency on the account master — and then the remaining problems are cost, latency and read staleness, not corruption. "Actually serialises" is the whole claim, and it is an operational property, not a storage property: it holds until the day someone reruns a failed step while the original is still running, or adds a second replica for throughput.
- **The alternative is expensive, and the price is not only money.** Managed NFS at roughly an order of magnitude the per-GB price of object storage ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §10), a server to patch, or an application rewrite into a database. A team facing a multi-year COBOL change programme may reasonably choose the mount for the read-only half and a real filesystem for the writable half (§11) — which is this guide's recommendation, arrived at from the other direction.
- **The legacy argument is real.** A vendor binary or a thirty-year-old COBOL program that opens a path does not become a database client because an architect wishes it. If it reads sequentially and never writes, the mount is a correct answer, and §12.1 is the licence for it.
- **The vendor is converging on a real filesystem in front of the bucket.** AWS documents Amazon S3 Files, "a shared file system that connects AWS compute to S3 data as files with full file system semantics and low-latency performance", built on Amazon EFS and presented over NFS port 2049 (quoted in [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §1.4, §5.6). If that class of product matures, "the object store cannot be a filesystem" becomes "this particular emulation cannot", and the correct answer for a new design becomes "the managed filesystem in front of the bucket" rather than "don't use the bucket".
- **What would refute this guide outright**: an estate in which every indexed file has exactly one writer, the scheduler enforces that, no lookup table is ever rewritten in place, and the object store is the cheapest place to keep the artefacts. That is a large fraction of real COBOL batch. In that estate the s3fs mount is *slower and dearer*, not wrong — and the guide's §11 pattern is simply the version of it that stays true.

---
## 13. Detection and Reconciliation

### 13.1 How corruption surfaces

An indexed file damaged the way §7 describes does not announce itself. It surfaces later, as one of four symptoms, and every one of them is a *data* symptom, never a status code:

| Symptom | What it looks like | What it means mechanically |
|---|---|---|
| **A key that cannot be found** | A keyed `READ` returns the not-found condition for an account that exists, or a `REWRITE` takes the `INVALID KEY` path — IBM documents that condition as "the value contained in the prime RECORD KEY does not equal that of any record in the file" | The index no longer points at the data page that holds the record, because the index node came from one version of the file and the data page from another |
| **A duplicate key** | The same key appears twice in a sequential extract; a later `WRITE` of that key succeeds where it should have failed | Two records for one key in the data pages: the index lost the entry, so the "is it there?" test passed |
| **A missing record** | The extract's record count is short of the control count | A whole page or node was replaced by a version in which those records did not exist |
| **An out-of-sequence extract** | A sequential read produces keys that are not in ascending order | IBM documents that a KSDS is stored "in ascending collating sequence by the field", so out-of-order output means the index the program walked is not the index that describes the data |

The handler may log the damage if logging is enabled — Micro Focus's `LOG` option documents exactly that ("any unusual file-related situations, such as corrupted files, or automatic file recovery, are noted in a log file for later examination") — and the next `OPEN` may trigger an automatic recovery that quiesces the file into a usable state and hides the evidence in the same motion. Neither is a substitute for reconciliation, and the recovery path is itself a write to the file.

### 13.2 The checks that catch it

The order matters: cheapest first, most decisive last.

1. **Record count against a control count.** Catches missing records and duplicates. Does **not** catch a lost update, because the wrong-number-of-records is not the failure mode; an update that vanished leaves the count intact.
2. **A hash total of keys.** Sum (or XOR) the account keys and compare to the expected total. One duplicate and one missing key can cancel, so this is a weak checksum on its own; use it with the count.
3. **A money control total, compared against something the job did not compute.** This is the only check that catches a lost update, and it has to be *two-sided*: the total the job accumulated (which is what it thinks it posted) against a total derived by re-reading the file afterwards, or against the general ledger entry the job produced. A job's own control total balances by construction — it is the sum of the values it processed, and it will always equal the sum of the values it processed.
4. **An independent re-read of the field from the file.** Sum the accrued-interest field from the master *after* the run and compare to the job's own accumulator. In §14 this single check is the one that finds the variance.
5. **A SHA-256 of the artefact, recorded in the manifest and re-computed at audit.** For the sequential-extract case (immutable files, §11), this converts "we think this is the file" into a checkable claim. For a mutable indexed file it has nothing to attach to, because the bytes change every rewrite.
6. **Index integrity checking, where the handler offers it.** Micro Focus's `FASTREAD` option exists for exactly this ("extra checking to ensure data integrity" when reading an indexed file); enabling it is a cost and a control, and it needs to be enabled *before* the incident, not after.

### 13.3 Why the program's status code did not

Because every status code the program received was **true**. `READ` returned 00 and a record; the record was the one the handler's local view held. `REWRITE` returned 00 and wrote it. `CLOSE` returned 00 and the upload succeeded. S3 returned 200 and replaced the key atomically. The program asserted nothing about other jobs, and the runtime reported nothing about them because its lock manager had no way to see them (§4.4, §7.3).

The general form of that lesson, which is worth stealing for any storage change review: **a status code is an assertion by the layer that returned it, about the thing that layer did.** When you move a layer, you have to re-derive which assertions are still available. The COBOL program's `FILE STATUS` tells you that the handler did what it was asked. It never told you that the file is what you think it is, unless the filesystem was holding up its half. That is the sense in which the failure is *silent*: not that an error was swallowed, but that no layer was ever in a position to raise one.

### 13.4 Where reconciliation belongs in the design

Not in the incident runbook. Two cheap moves make the difference:

- **Make the three-way tie-out a job, with its own status.** GL entry, master accumulator, independent re-read: all three agree, or the batch fails. A reconciliation that runs only when someone suspects a problem runs after the problem is a quarter old.
- **Bind the control totals to the artefact.** For every extract (§11), the manifest carries the record count, the hash total and the money total. The consumer recomputes them from the bytes it received before it accepts the file. This is the one place a COBOL estate can cheaply get what a database would have given it for free: a constraint that fails at write time.

For the work-item case — where one job hands work to another rather than sharing a record — the modern answer is to stop treating the exchange as a file at all; [change_data_capture_solutions_guide.md](change_data_capture_solutions_guide.md) covers that ground and the guide is the honest reference when the requirement is "row-level change, not a nightly file".

---

## 14. A Cymbal Bank Worked Example

**Cymbal Bank** is this repo's fictional bank. The scenario below is constructed to exercise the mechanics; it is not lifted from an incident, and **every figure in it is illustrative** — a plausible order of magnitude, not a measurement. The banking mechanic is interest accrual and fee posting on an account master: a read-modify-write on a money field, performed by two batch jobs.

### 14.1 The system

| Element | Detail |
|---|---|
| Master file | `CYMB.ACCT.MASTER`, `ORGANIZATION INDEXED`, `ACCESS MODE DYNAMIC`, prime key `ACCT-KEY` (the account number), one `ALTERNATE RECORD KEY IS CUST-ID` for customer-level lookups |
| Field in contention | `INT-ACCRUED` (interest accrued this period), updated by the accrual job |
| Job A | `CYMBACCR` — overnight interest accrual. Starts 23:05. Reads the master sequentially in key order, computes interest on `LEDGER-BAL`, adds it to `INT-ACCRUED`, `REWRITE`s the record. Also `WRITE`s new accounts that came in through the day's electronic channel (a few thousand `WRITE`s, which is what makes the index change shape). Opens `I-O`, `LOCK MODE IS AUTOMATIC`, single record locking |
| Job B | `CYMBFEE` — monthly maintenance fee posting. Scheduled for 02:00, but the operator restarted it at 23:40 after the 22:00 attempt failed on a downstream queue. Reads the master by key (customer lookups), adds `FEE-CHARGED`, `REWRITE`s. Same open mode and locking |
| Where | Two pods, two hosts, one s3fs-fuse mount of the same prefix, `DB_HOME` on each pod's `emptyDir` |
| What each job prints | A control total and a record count; whether `FILE STATUS` was 00 for every statement |

Both jobs are correct programs. On a filesystem that honoured `LOCK MODE IS AUTOMATIC`, the fee job would have hit status 51 or 9/068 on the first record the accrual job held, and either waited or abended. On this mount it hit nothing.

### 14.2 What actually happened on the mount

| Time | Job A (`CYMBACCR`) | Job B (`CYMBFEE`) | The bucket |
|---|---|---|---|
| 23:05 | `OPEN I-O` → 00. Reads the master, begins accruing | — | v1 |
| 23:40 | mid-pass; has written ~2,000 new accounts and accrued most of the file; flushed several times → v2…v7 | `OPEN I-O` → 00. Its cache is filled from **v6**, which predates the last ~30 minutes of A's work | v7 |
| 23:52 | last record; `REWRITE` loop completes; **`CLOSE` → 00**; prints `RECORDS 1204388, INTEREST 1284553.09, STATUS 00` | processing by key; each `REWRITE` touches a data page and an index node in its own cache | v8 (A's final flush) |
| 00:05 | job gone | final flush. Its modified pages and nodes are uploaded; the **untouched parts of the object are copied server-side from the current object** (s3fs's documented multipart-copy optimisation, [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §3.1) | v9 — a **merge**: B's cached pages for the accounts it touched, plus v8's bytes everywhere else |
| 00:06 | — | `CLOSE` → 00; prints `RECORDS 38412, FEES 96142.00, STATUS 00` | v9 |

The merge is the part worth staring at. s3fs does not PUT a whole file from B's cache; it uploads the parts that changed and has the server copy the rest from the object as it currently stands. So the resulting object is not "B's version" — it is **B's stale pages stitched into A's file**. That is precisely the structure that a B-tree cannot tolerate:

- For the ~12,000 pages B touched, the index nodes came from v6 (no entries for A's ~2,000 new accounts, stale pointers for the splits those inserts caused) while the data pages around them came from v8.
- For every other page, both data and index came from v8 and are internally consistent.

So the file now has an index that disagrees with its data in a bounded region, and both jobs reported status 00. There is no error in any log.

### 14.3 What the reconciliation found, in order

| Check | Result | Verdict |
|---|---|---|
| **1. Job A's own control total** | `INTEREST 1284553.09` summed over the 1,204,388 records it processed, count `1204388` = its input count | **Balanced.** It said the job was clean — and it was: the job's arithmetic and the values it read were consistent |
| **2. GL interface** | The accrual job's journal entry to interest expense is 1,284,553.09, dated the value date | Posted, balanced |
| **3. Independent re-read of the master** | A separate reconciliation job summed `INT-ACCRUED` from the master (sequentially, after all jobs closed): **1,243,345.46** | **Variance 41,207.63** against the GL. This is the check that found it |
| **4. Record count against control count** | Master holds 1,204,390 records; control count says 1,204,388 | **+2.** Two records too many — the first evidence of duplicates |
| **5. Hash total of `ACCT-KEY`** | Two keys appear twice; both sit in the key range the fee job touched last | Duplicate keys in the data |
| **6. Keyed lookup sample** | Three accounts known to have been opened on the day return **not found** on `READ ... KEY IS`, though a sequential scan finds them | Index/data disagreement: keys in data pages with no index entry |
| **7. Sequential extract ordering** | The nightly extract written for the warehouse contains two keys out of ascending order around the split point | The leaf pages walked are not the index the data was built under |
| **8. Handler log** | With `LOG` enabled, the next `OPEN` recorded "corrupted file" and an **automatic file recovery**; the recovered file no longer contained the two duplicates | The damage was real and the handler's repair path had already consumed the evidence |
| **9. Extract SHA-256 vs manifest** | The retained extract's hash does not match the hash the producer recorded | The artefact the warehouse received is not the artefact the producer signed |

The variance in row 3 is the number that mattered: 41,207.63 of interest expense was posted to the GL and is not reflected in a single account's `INT-ACCRUED`. The accounts affected are **not** the ones the fee job rewrote — they are every account whose *page* the fee job flushed, which is the difference between "a lost update on 38,412 records" and "a partial corruption of an index". Cymbal Bank's first hypothesis ("the accrual job failed") was wrong: the accrual job's own control total was right, its count was right, and its status was 00.

### 14.4 What the control total said, and what it could never have said

Job A's control total said **1,284,553.09**, computed from the 1,204,388 records it read and rewrote, and it balanced against the journal entry it produced. That is not a false statement. It is a statement about the *job*, not about the *file*:

- A control total proves the program processed what it read.
- It cannot prove that what it read was current, nor that what it wrote survived.
- It has no way to assert "no other run unit changed these records".

On a filesystem that honours locking, the second sentence is unnecessary because the lock supplies the missing assertion. On this mount, the lock was local to the fee job's pod, and the only assertion that could have caught it is **a second, independent read of the file by something that did not participate in the first read**. Which is why §13 puts reconciliation in the design and not in the runbook.

### 14.5 What Cymbal Bank should take from it

- **The recoverable version of this design**: put `CYMB.ACCT.MASTER` on local storage with a single writer, or on NFS/a record server with two writers and real locks. Put the closed daily extracts in the bucket (§11). Nothing about the COBOL changes except the `ASSIGN` path and the scheduler's dependency.
- **If the master must live in object storage**, the design is a new one: a relational table for the account row, with `SELECT ... FOR UPDATE`, and the accrual and fee jobs as transactions rather than batch `REWRITE`s (§10.3). That is a rewrite, and it is the correct price.
- **If the master must stay on the mount**, then the only honest control is an external one: serialise the two jobs by job dependency, and re-read and re-sum the master after each one. That is a compensating control, it belongs in the risk register with a named owner, and it will hold exactly as long as the scheduler's dependency is respected.
- **And the cheapest immediate change**: make the accrual and fee jobs fail on any `FILE STATUS` that is not 00 *and* run the three-way tie-out as a scheduled job. Neither would have prevented this incident (every status was 00) — but the tie-out job would have found it 02:00 instead of at the month-end close.

---
## 15. Claims Audit

Every factual assertion in this guide, with its source and the date it was checked. All checks were performed on **23 December 2026**.

| # | Claim | Status | Source | Checked |
|---|---|---|---|---|
| 1 | s3fs-fuse supports Linux, macOS, FreeBSD and AIX via FUSE — z/OS is not among them | verified (quoted) | s3fs-fuse README, master | 23 Dec 2026 |
| 2 | s3fs-fuse limitations include "no atomic renames", "no coordination between multiple clients mounting the same bucket", "random writes or appends... require rewriting the entire object, optimized with multi-part upload copy", "no hard links" | verified (quoted) | s3fs-fuse README, Limitations | 23 Dec 2026 |
| 3 | GnuCOBOL file sharing is enforced with the UNIX `fcntl` routine; `SHARING WITH NO OTHER` makes another program's OPEN fail with status 37 | verified (quoted) | GnuCOBOL Programmer's Guide, §2.2.8.1 | 23 Dec 2026 |
| 4 | GnuCOBOL record locking is provided by a package such as Berkeley Database (BDB); `DB_HOME` names the folder holding the lock management files; defining it "will activate record locking features"; indexed data files are also allocated there | verified (quoted) | GnuCOBOL Programmer's Guide, §2.2.8.2 and DB_HOME entry | 23 Dec 2026 |
| 5 | "Not all GnuCOBOL implementations support file sharing and record-locking options. Whether they do or not depends upon the operating system they were built for and the build options..." | verified (quoted) | same, §2.2.8 | 23 Dec 2026 |
| 6 | GnuCOBOL lock lifetime: single record locking released by the next I/O statement "except for START"; multiple record locking held until termination, CLOSE, UNLOCK, COMMIT or ROLLBACK; locked record without `WITH WAIT` returns status 51; `WITH WAIT` waits a preconfigured time then returns 51 | verified (quoted) | same, §2.2.8.2 | 23 Dec 2026 |
| 7 | GnuCOBOL indexed-file handlers are selectable (`CISAM, DISAM, VBISAM, BDB, LMDB`); the physical structure varies with the handler | verified (quoted) | same, §2.1 / `format=ixhandler` | 23 Dec 2026 |
| 8 | Micro Focus sharing modes are `SHARING WITH NO OTHER` / `READ ONLY` / `ALL OTHER`; record locking is manual or automatic, single or multiple, with `WITH LOCK ON MULTIPLE RECORDS` | verified (quoted) | Micro Focus Documentation, File Handling, "Sharing Files" | 23 Dec 2026 |
| 9 | Micro Focus status codes: 9/065 file locked, 9/068 record locked, 9/213 maximum number of locks reached | verified (quoted) | same | 23 Dec 2026 |
| 10 | Micro Focus `LOCKTYPE`: 0 reads permitted on locked records (default), 1 no access to locked records, 2 record locks recorded in a separate `.lck` file | verified (quoted) | Micro Focus, LOCKTYPE directive; Sharing Files | 23 Dec 2026 |
| 11 | Micro Focus options document index nodes and write-back: `FSIDXINTEGRITY` (changed nodes in the index cache written to disk before status returns), `WRITETHRU`, `INDEXCOUNT`, `NODESIZE`, `IDXDATBUF`, `LOG` (corrupted files / automatic file recovery), `FASTREAD` (extra data-integrity checking), `READSEMA` (semaphores) | verified (quoted) | Micro Focus, File Handler Configuration | 23 Dec 2026 |
| 12 | Micro Focus `FILEMAXSIZE`: "Specifies the size in bytes for holding offsets used in locking calls"; programs sharing a file must use the same setting "to ensure semaphores and record locks are handled correctly, thereby avoiding potential file corruption in shared files" | verified (quoted) | same | 23 Dec 2026 |
| 13 | Micro Focus `FHREDIR` selects handling by "a remote server using Fileshare"; `COMMITFLUSH` is described "in the context of a program that is not using FILESHARE" | verified (quoted) | same | 23 Dec 2026 |
| 14 | Micro Focus indexed files are traditionally `.idx` + `.dat`; `IDXFORMAT(8)` is a single file up to 32 TB | verified (quoted) | same | 23 Dec 2026 |
| 15 | Micro Focus `READ`: the `WITH LOCK` phrase is allowed only when single records are locked manually in a shareable file; for files opened INPUT, `READ`/`READ WITH LOCK` acquire no record lock | verified (quoted) | Micro Focus, READ statement | 23 Dec 2026 |
| 16 | IBM COBOL for Linux on x86: `READ` sequential/dynamic requires NEXT or PREVIOUS; `DELETE` releases a single-record-locking lock on the deleted record at completion and a lock on another record at the start of execution; multiple locking releases only the deleted record's lock | verified (quoted) | IBM COBOL for Linux on x86 1.2.0, READ and DELETE statements (pages last updated 25 May 2026) | 23 Dec 2026 |
| 17 | IBM Enterprise COBOL for z/OS: `REWRITE` requires the file be open I-O, "logically replaces an existing record in a direct-access file", and an INVALID KEY condition exists when the prime key "does not equal that of any record in the file" | verified (quoted) | IBM Enterprise COBOL for z/OS 6.4.0, REWRITE statement (page last updated 27 Feb 2026) | 23 Dec 2026 |
| 18 | ISO/IEC 1989:2023 exists as Edition 3, Version 1, published 31 January 2023, 1264 pages; its scope leaves processor-dependent elements to the implementation and it does not specify "the sharing of objects and resources other than files among run units" | verified (catalogue entry and abstract only) — **clause text not read** | Standard Norge catalogue entry for ISO/IEC 1989:2023; BS ISO/IEC 1989:2023-02-07 listing (DIN Media) | 23 Dec 2026 |
| 19 | VSAM KSDS: records stored in ascending collating sequence by key; key unique, fixed position, contiguous; key value cannot be altered once specified; new records inserted in collating sequence; processing may be sequential or direct | verified (quoted) | IBM z/OS 3.2.0, Key-sequenced data sets (page last updated 29 Apr 2026) | 23 Dec 2026 |
| 20 | A VSAM control interval is "a fixed-length area in which VSAM stores records" and "the unit of transfer between VSAM and disk storage"; RBAs "can change because of control interval or control area splits"; free space is reserved per CI and per CA | verified (quoted) | IBM, VSAM data set characteristics (page last updated 22 Mar 2022) | 23 Dec 2026 |
| 21 | VSAM share cross region options 1–4 define read/write sharing of a cluster | verified (quoted) | same | 23 Dec 2026 |
| 22 | `ACB` macro: `BUFND`/`BUFNI` buffer counts sized in control intervals; `STRNO` concurrent positioning strings; these "have no effect for UNIX files"; `CNV` invalid for UNIX files; `STRNO > 1` not supported for UNIX files (OPEN fails); `SUBSYSNM` + RPL LUWID form the RLS lock owner name used by CICS | verified (quoted) | IBM z/OS 3.1.0, ACB macro (page last updated 26 Mar 2025) | 23 Dec 2026 |
| 23 | z/OS access methods can reach UNIX files (zFS, NFS, TFS) by `PATH=pathname` on the DD; VSAM is "simulated as an ESDS"; "the application program sees the UNIX file as if it were an ESDS"; record boundaries are not native to byte-stream files (`FILEDATA=RECORD` adds metadata) | verified (quoted) | IBM z/OS 3.2.0, Processing UNIX files with an access method; Simulated VSAM access to UNIX files (pages last updated 29 Apr 2026) | 23 Dec 2026 |
| 24 | VSAM's `JRNAD` exit can be used "to maintain shared or exclusive control over certain data or index control intervals" and can cancel a CI/CA split | verified (quoted) | IBM z/OS 3.1.0, Control Interval Splits (page last updated 29 Jan 2025) | 23 Dec 2026 |
| 25 | Berkeley DB: an environment encapsulates databases, log files and region files; "Region files are the shared memory areas"; shared regions include the locking, logging, memory pool and transaction areas; "applications using the same databases must share an environment if consistency is to be maintained" | verified (quoted) | Oracle Berkeley DB, Database Environment | 23 Dec 2026 |
| 26 | Berkeley DB on remote filesystems: NFS/SMB/AFS region files may not map or may have broken mutex semantics; "the behavior is undefined"; "it is difficult (or impossible) for modifiable databases on remote filesystems to be accessed from multiple systems simultaneously"; cached modified pages written at a time "not entirely under application control" can cause "database corruption" or "a core dump in the reader" | verified (quoted) | Oracle Berkeley DB, Remote filesystems | 23 Dec 2026 |
| 27 | RFC 8881 definitions: a lease is a time interval for which the client is "irrevocably granted locks", revocable if not extended; a lock is "byte-range (in UNIX environments, also known as record) locks, share reservations, ..." | verified (quoted) | RFC 8881, Definitions | 23 Dec 2026 |
| 28 | PostgreSQL: `ROW EXCLUSIVE` is acquired by UPDATE, DELETE, INSERT and MERGE; two transactions cannot hold conflicting lock modes on the same table | verified (quoted) | PostgreSQL documentation, 13.3 Explicit Locking | 23 Dec 2026 |
| 29 | Kubernetes `emptyDir` is "initialized when the Pod is assigned to a node, and is deleted when the Pod is removed from that node" | verified (quoted) | Kubernetes documentation, Volumes | 23 Dec 2026 |
| 30 | Micro Focus COBOL Server 12.0 for UNIX manuals are also served from docs.rocketsoftware.com | verified (page exists; the site is a JavaScript reader) | docs.rocketsoftware.com, COBOL Server for UNIX | 23 Dec 2026 |
| 31 | AWS S3: per-key writes are atomic (old or new, never partial); no cross-key atomicity; no locking for concurrent writers, latest timestamp wins | verified there, cited here | [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §2.2 quoting AWS S3 documentation | 23 Dec 2026 |
| 32 | s3fs emulation: rename = server-side copy then delete; writes re-upload the object with untouched parts copied server-side as multipart parts; `stat_cache_expire` default 900 s; `use_cache` local data cache; `max_dirty_data` default 5120 MB; `multipart_copy_size` 512 MB | verified there, cited here | [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §3.1, §4.2 | 23 Dec 2026 |
| 33 | Cymbal Bank scenario in §14, including all figures (1,204,388 records, 1,284,553.09 interest, 41,207.63 variance, 38,412 fee records, 96,142.00 fees) | **constructed illustration, not a measurement** | this guide | 23 Dec 2026 |
| 34 | Derived statement: a COBOL `FILE STATUS` of 00 cannot detect a lost update on a mount with no inter-host locking | derived from rows 2, 3, 6, 8, 9, 26 | this guide | 23 Dec 2026 |

### 15.1 Wrong, and corrected in this guide

Things that are commonly said, and that the sources checked this pass contradict:

| Common claim | What the sources say |
|---|---|
| "A record lock makes the record invisible to other readers" | Not by default in Micro Focus: `LOCKTYPE 0` is "the standard method", and under it "Programs can read locked records, but not access them in other ways". Locking by default excludes *writers*, not *readers* |
| "COBOL record locking is a language feature the runtime always provides" | GnuCOBOL documents implementations in which it does not exist at all, depending on OS and build options, with no status code to say so |
| "On z/OS you can put a KSDS on a mounted file" | z/OS reaches a UNIX file only as a byte stream, and VSAM over it is "simulated as an ESDS"; a KSDS cannot be a UNIX file |
| "s3fs's rename is a safe hand-off signal" | rename is a copy followed by a delete, with no lock and no atomicity; and a consumer's negative cache can hide the new name |
| "The control total proves the batch is right" | A control total is the sum of what the job processed; it is an assertion about the input and the arithmetic, not about the file's state after the batch |

Claims **not** verified are in §16 and are kept out of the table rather than dressed up.

---

## 16. What Could Not Be Verified

Honest gaps, in the order they mattered while writing.

1. **The ISO/IEC 1989:2023 clause text.** The standard is paywalled; the catalogue entry and abstract were obtained, no clause or paragraph was read. Every statement in this guide about locking semantics is therefore attributed to an implementation's manual (IBM, Micro Focus, GnuCOBOL) and labelled as such. **No clause number is cited anywhere in this guide**, because none was seen. A reader who needs the normative wording for a design review must buy the standard.
2. **GnuCOBOL's source code.** The mechanism claims for GnuCOBOL rest on its Programmer's Guide and on Berkeley DB's own documentation. An attempt to fetch `libcob/fileio.c` from github and from the SourceForge repository in this pass returned 404 for every path tried; the actual call sequence (which `db_create`/`DB_ENV` flags, whether `DB_THREAD` is set, how `fcntl` locks are composed with BDB's lock table) was **not** read. Treat "GnuCOBOL uses BDB record locks plus `fcntl` file locks" as documented behaviour, not as verified internals.
3. **Which GnuCOBOL release the HTML Programmer's Guide corresponds to.** The guide was fetched from gnucobol.sourceforge.io; the page's revision/version strings were not established in this pass. The quoted behaviour (BDB, `DB_HOME`, status 51) is documented for the current manual, but the release number should be checked against the version deployed.
4. **IBM COBOL for Linux on x86's locking implementation.** Its language reference documents the single/multiple record locking semantics in detail; the pages reviewed say nothing about the underlying mechanism (syscalls, lock files, lock server). This guide therefore makes no claim about how that compiler implements record locks.
5. **No test was run.** Nothing in this guide was executed: no s3fs mount was built, no COBOL program was compiled against one, no interleaving was reproduced. §7 and §14 are mechanistic constructions. In particular, **whether a COBOL runtime surfaces an s3fs flush/upload failure as a non-zero `FILE STATUS`** was not tested; the guide claims only that a *successful* upload produces 00, and that a lost update produced by another writer produces no status at all.
6. **`fcntl`/`flock` behaviour on a FUSE mount whose daemon offers no locking.** The sibling guide records the same gap for `flock` ([s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §16, item 5). This guide asserts only what s3fs documents (no coordination between clients) and that GnuCOBOL's `SHARING` is `fcntl`-based; whether the kernel grants a lock locally on such a mount, and to whom, was not verified.
7. **Whether a COBOL file handler's automatic-recovery path writes on `OPEN INPUT`.** This matters for §12.1's "mount read-only" advice: if a handler can decide to repair an indexed file during a read-only open, a read-only mount turns that into a failed open rather than a silent write. The Micro Focus `LOG` option documents the existence of "automatic file recovery" without stating the open mode it applies to. Mount read-only and test.
8. **VSAM integrity verifiers on z/OS.** The guide deliberately does not name access-method-services integrity utilities, because their current documentation was not read in this pass. The z/OS reconciliation advice in §13 is about application-level control totals, not about VSAM utility output.
9. **No performance numbers anywhere.** No benchmark of COBOL indexed I/O over s3fs was found, run, or cited. Statements that s3fs is *slow* for this workload are mechanism (whole-object re-upload, one index descent per keyed read, `HEAD`/`LIST` latency) and are qualitative. Any body doing a bake-off should measure it rather than quote this guide.
10. **Which Berkeley DB version GnuCOBOL links against** on any given distribution, and therefore which of Oracle's documented behaviours apply verbatim. Not verified.

Two things this guide deliberately does **not** claim: that object storage cannot store COBOL data (false — §11 and §12.1 are the cases where it can, and they are large), and that NFS solves the record contract without its own failure modes (false — §10.2, and the sibling guide's §7).

---
## 17. Glossary, Cross-References and The Close

### 17.1 Glossary

| Term | Meaning here |
|---|---|
| **Record contract** | The set of guarantees a COBOL program assumes from a file beyond byte access: next record in order, record by key, replacement in place, the record held while the program decides, and no other job changing it meanwhile |
| **Read-modify-write** | Read a value, compute on it, write it back. In COBOL this is `READ`/`REWRITE` on an indexed file; on disk it is a page read followed by a page write, and the correctness of the pair depends on exclusion |
| **KSDS / ESDS / RRDS** | VSAM key-sequenced, entry-sequenced and relative-record data sets. A KSDS has an index and key-ordered records; an ESDS has neither |
| **Control interval (CI) / control area (CA)** | VSAM's storage units: a fixed-length area holding records, "the unit of transfer between VSAM and disk storage", grouped into control areas. Splits move records and change relative byte addresses |
| **Node / page** | The equivalent unit in a Linux indexed-file handler. Micro Focus exposes `NODESIZE` (node size), `INDEXCOUNT` (nodes cached), `FSIDXINTEGRITY` (nodes written back before status returns) |
| **Single / multiple record locking** | Single: one lock held, released by the next I/O (except `START`) or `UNLOCK`. Multiple: locks accumulate until `CLOSE`, `UNLOCK`, `COMMIT`, `ROLLBACK` or termination |
| **`READ ... WITH LOCK`** | The COBOL idiom that asks for a record and demands exclusion on it. Manual locking mode requires it; automatic locking mode takes a lock on every `READ` unless `WITH NO LOCK` |
| **`FILE STATUS`** | The COBOL file status key, updated by every I/O statement. `00` = successful. A locked record read may be 51 (GnuCOBOL) or 9/068 (Micro Focus); a locked file open, 37 or 9/065 |
| **`fcntl`** | The POSIX call GnuCOBOL uses for *file-level* sharing (`SHARING WITH NO OTHER`). Advisory, per open file descriptor, per host |
| **`DB_HOME`** | GnuCOBOL's environment variable naming the folder where BDB keeps its lock management files; defining it activates record locking, and indexed data files may be allocated there too |
| **Lock file (`.lck`)** | Micro Focus `LOCKTYPE 2`: a side file, same basename, in which record locks are recorded |
| **Fileshare** | Micro Focus's record-locking file *server*, selected by `FHREDIR`. The vendor's answer to "the filesystem cannot do this" is a server |
| **Berkeley DB region file** | A shared-memory area holding the lock, log, memory-pool and transaction state; Oracle documents that region files are usually unique to a machine and that remote filesystems rarely support them |
| **s3fs-fuse** | The FUSE filesystem that mounts an S3 bucket at a path. This guide's subject. Its emulation map is owned by [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) §3.1 |
| **Manifest** | A small object, written last, naming the complete set of files with sizes, checksums and control totals. The object-native replacement for "rename when done" |
| **Negative cache / stat cache** | s3fs's cached "not found" and cached `stat` answers, default 900 s for the latter. The reason a new or replaced name can be invisible to a reader for a quarter of an hour |
| **Lease (NFSv4)** | A time interval for which the server has granted the client locks; revoked if not renewed. Distinct from the lock it holds — the lease is the recovery mechanism |
| **Byte-range (record) lock** | The per-file, per-range lock a COBOL runtime needs; NFSv4's definition includes share reservations alongside it |
| **Control total / hash total** | Sums a batch computes over the values it processed, to prove the run was complete. Powerful against truncation; silent about lost updates unless compared with an independent re-read |
| **Category error** | Treating a storage-layer property ("a path exists") as an application-layer guarantee ("this is a record with locks"). The failure in §1, stated as a diagnosis rather than an incident |

### 17.2 Cross-references

Within this repository, from `technology/`:

- [s3fs_vs_nfs_guide.md](s3fs_vs_nfs_guide.md) — the sibling that owns the s3fs-vs-NFS contract comparison and the emulation map. Cited throughout: §1.4 (Amazon S3 Files), §2.1 (the promise table), §2.2 (what S3 guarantees), §3.1 (emulation map), §3.3 (rename hand-off), §4.2 (options and defaults), §8 (concurrency), §10 (cost), §12 (use-case matrix), §13.3 (a filesystem is a poor queue), §14.4 (the manifest design).
- [cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) — POSIX-on-object alternatives: §5.1 JuiceFS, §5.2 object storage as a filesystem alternative, §5.3 cloud-managed filesystems; §4.1 NFS, §7.4 a ReadWriteMany PVC.
- [mainframe_file_sharing_notification.md](mainframe_file_sharing_notification.md) — z/OS file sharing and transfer patterns as they are administered. §8 above states what VSAM *is*; the operational story is there.
- [change_data_capture_solutions_guide.md](change_data_capture_solutions_guide.md) — the row-level alternative to nightly file exchange.
- [../banking/core_banking_systems_guide.md](../banking/core_banking_systems_guide.md) — the core banking domain the worked example sits in.
- [cloud_object_storage_comparison_guide.md](cloud_object_storage_comparison_guide.md) — object store economics, egress and lock-in.
- [s3_architecture_guide.md](s3_architecture_guide.md) — S3 internals: consistency, versioning, storage classes.
- [audit_as_code_guide.md](audit_as_code_guide.md) and [../banking/risk_data_aggregation_guide.md](../banking/risk_data_aggregation_guide.md) — the evidence and data-integrity controls that §13's reconciliation feeds.
- [ephemeral_filesystem_linux.md](ephemeral_filesystem_linux.md) — local and ephemeral filesystems, the baseline §10.1 assumes.

External sources used, all checked 23 December 2026: the s3fs-fuse README (master); the GnuCOBOL Programmer's Guide (HTML edition at gnucobol.sourceforge.io); Micro Focus File Handler documentation (Sharing Files, LOCKTYPE, File Handler Configuration, READ statement); IBM COBOL for Linux on x86 1.2.0 (READ, DELETE); IBM Enterprise COBOL for z/OS 6.4.0 (READ, REWRITE); IBM z/OS 3.2.0 (Key-sequenced data sets, VSAM data set characteristics, Processing UNIX files with an access method, Simulated VSAM access to UNIX files) and z/OS 3.1.0 (ACB macro, Control Interval Splits); Oracle Berkeley DB programmer's reference (Database Environment, Remote filesystems); RFC 8881; PostgreSQL documentation 13.3; Kubernetes documentation (Volumes); the ISO/IEC 1989:2023 catalogue entry and abstract (Standard Norge; BS ISO/IEC 1989:2023-02-07 at DIN Media).

### 17.3 The Close

The question in the title is not "will it work". It will work — a COBOL program will open the file, read it, write it, and get `00` back. The question is: **which layer is holding the record while the program decides, and does that layer exist on this mount?**

A COBOL indexed file is not a bag of bytes; it is a structure whose correctness depends on exclusion, and the exclusion is supplied by a lock manager the runtime has to be able to reach. On z/OS that manager is VSAM, and it is the reason a thirty-year-old batch is safe at 03:00. On Linux it is the runtime's handler plus the filesystem's `fcntl` and record locks — a thin arrangement, and one that a FUSE mount over an object store breaks completely, quietly, and with every status code reporting success. The silence is not a bug in any component. It is what you get when a correctness argument lives entirely in a layer that was removed.

The way out is not to throw away the bucket. Put the closed, immutable, sequentially-read things there — the extracts, the archive, the daily statement files — and check them with a manifest and a control total, because that is also the shape an object store serves best. Keep the file that two jobs mutate on storage that will hold it: local disk with one writer, or a filesystem or server whose locks are real. For two rows of the same account master, a database, because it has been solving exactly this since before COBOL batch was called legacy.

The mount is free; the semantics are not; and the interest accrual that nobody can find is not something a status code will ever tell you about.

---

**Jack Liu Shurui** — Solution Architect, Cymbal Bank (Singapore)
*Maintained in [github.com/jackliusr/research](https://github.com/jackliusr/research). Corrections welcome via issue.*
