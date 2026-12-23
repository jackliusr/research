# s3fs vs NFS: POSIX Promises on an Object Store

**Author:** Jack Liu Shurui, Solution Architect
**Context:** Storage Architecture / Network Attached Storage and Object Storage Interop
**Repository:** [github.com/jackliusr/research](https://github.com/jackliusr/research)
**Last Updated:** 23 December 2026
**Claims checked:** 23 December 2026

---

## Table of Contents

1. [Overview: The Seam Nobody Owns](#1-overview-the-seam-nobody-owns)
2. [The Contracts Compared](#2-the-contracts-compared)
3. [What s3fs Fakes](#3-what-s3fs-fakes)
4. [The s3fs-fuse Feature Surface](#4-the-s3fs-fuse-feature-surface)
5. [NFS's Own Limits and Variants](#5-nfss-own-limits-and-variants)
6. [The Performance Comparison That Is Honest](#6-the-performance-comparison-that-is-honest)
7. [Failure Modes That Differ](#7-failure-modes-that-differ)
8. [Consistency Under Concurrency](#8-consistency-under-concurrency)
9. [Security and Access](#9-security-and-access)
10. [Cost](#10-cost)
11. [The Operational Burden](#11-the-operational-burden)
12. [The Honest Use-Case Matrix](#12-the-honest-use-case-matrix)
13. [Where Neither Is Right](#13-where-neither-is-right)
14. [A Cymbal Bank Worked Example](#14-a-cymbal-bank-worked-example)
15. [Claims Audit](#15-claims-audit)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [Glossary, Cross-References and The Close](#17-glossary-cross-references-and-the-close)

---

## 1. Overview: The Seam Nobody Owns

Two storage products, both universally deployed, are routinely described with the same eleven words: "you mount it as a filesystem and your application reads and writes files." They are not the same promise, and the difference is not a matter of degree. NFS is a filesystem protocol; s3fs-fuse is an emulation layer that translates filesystem calls into object requests and hopes the application does not notice which promises were dropped on the way down. This guide owns the head-to-head between those two, because the repository's other storage guides each deliberately stop short of it.

### 1.1 The boundary

| Sibling guide | What it owns | What it does not cover here |
|---|---|---|
| [cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) | Distributed and network filesystems as a landscape: CephFS, NFS, GlusterFS, Lustre, BeeGFS, JuiceFS, managed cloud file services, and the POSIX-on-object families (§5.1 JuiceFS, §5.2 object-as-filesystem, §5.3 cloud-managed filesystems) | The s3fs-vs-NFS operation-by-operation semantic comparison; s3fs is named once in §5.2 as "fuse, weak consistency" |
| [cloud_object_storage_comparison_guide.md](cloud_object_storage_comparison_guide.md) | The economics and exit analysis of object *stores* — per-GB, per-request, egress, lock-in, durability | File interfaces over those stores; it never mentions NFS |
| [s3_architecture_guide.md](s3_architecture_guide.md) | S3 internals: data model, durability, consistency, storage classes, lifecycle, replication, security, performance, API | Mounting S3; it never mentions NFS |
| This guide | The seam: what an application actually gets when it points a POSIX path at S3 through s3fs, versus when it points the same path at an NFS export | Internals of either side, which the three above own |

Related, and worth reading alongside: [cloud_object_storage_lakehouse_guide.md](cloud_object_storage_lakehouse_guide.md) for the "don't mount it, read it with a table format" answer, [storagegrid_guide.md](storagegrid_guide.md) for a self-hosted S3 endpoint, [ephemeral_filesystem_linux.md](ephemeral_filesystem_linux.md) for the local-disk baseline, and [finops_guide.md](finops_guide.md) for the cost discipline the §10 arithmetic feeds.

### 1.2 The thesis

s3fs-fuse is a genuinely useful tool with a documented, deliberate set of holes. Its own README states the holes in plain language: no atomic renames, no coordination between clients, no hard links, whole-object rewrites for random writes and appends, and poor directory-listing performance. Applications that need exactly one writer, write-once-read-many access, and no rename or lock semantics get a working shared mount at object-storage prices. Applications that need any of the other four POSIX promises — atomic rename, advisory or mandatory locking, filesystem-wide coherence across clients, and a listing that is a snapshot — do not get them, and the failure is silent: it presents as a race, a truncated hand-off file, or a lock that never blocked anybody.

NFS, by contrast, is a protocol written for those promises, and its own limits are different in kind: a server to run or rent, identity management to get right, and a client that will happily hang forever waiting for a server that is not coming back. Neither is the correct default. The decision is a list of specific questions about the application, not about the storage.

### 1.3 Disambiguating "s3fs"

The word names two unrelated things, and conflating them produces bad architecture advice:

- **s3fs-fuse** (github.com/s3fs-fuse/s3fs-fuse) — a C++ FUSE filesystem that mounts a bucket at a path, on Linux, macOS, FreeBSD and AIX. **This guide is about this one**, and "s3fs" below means s3fs-fuse. Latest tagged release at time of writing: **v1.98, published 13 December 2026** (GitHub Releases API, checked 23 December 2026).
- **fsspec/s3fs** — a Python library, described by its own documentation as an S3 filesystem interface for Python that builds on `aiobotocore`. It implements the `fsspec` filesystem-spec interface for object access from Python code; it does not mount anything, has no FUSE component, and offers no POSIX semantics at all. If someone says "we use s3fs in our notebooks", they almost certainly mean this one, and none of the caveats in §3 apply.

### 1.4 A note on verification and on the newest entrant

Every version number, option name, release date, price and quoted sentence in this guide was fetched in this writing pass and is dated in the Claims Audit (§15). Where a number could not be verified it is labelled **unverified** rather than estimated. Performance claims are attributed to whoever published them and identified as vendor material.

One product has to be named early because it changes the shape of the question. AWS now documents **Amazon S3 Files**, a shared file system that presents an S3 bucket as files with full file-system semantics over **NFS port 2049**, built on Amazon EFS, with bidirectional synchronization between bucket and file system (AWS docs, pages dated 7 April 2026, checked 23 December 2026). The two halves of this guide's comparison are therefore converging at the vendor level: an object store fronted by NFS, sold by the object store's owner. That does not dissolve the distinction — the semantics still have to come from somewhere, and in S3 Files they come from a file system with a storage layer in front of S3 — but it means "NFS or object storage" is no longer a clean either/or at the edges. See §4.5 and §5.6.

---

## 2. The Contracts Compared

### 2.1 POSIX is a list of promises, not a syscall table

"s3fs is a large subset of POSIX" (its README's own words) is true and is also the whole problem, because POSIX compatibility is normally sold as a yes/no and is actually a bundle of independently-valuable promises. An application that touches only two of them is fine on a partial implementation. An application that relies on the fifth one without knowing it will fail intermittently, under load, months later.

| Promise | What the application assumes | s3fs-fuse (documented behaviour) | NFS (protocol behaviour) |
|---|---|---|---|
| `open`/`read`/`write` at arbitrary offsets | Bytes land where written | Close enough: writes buffered locally, object re-uploaded (README: "allows random writes and appends") | Yes, server-side in-place write ranges (RFC 1813 WRITE) |
| `append` (`O_APPEND`) | Atomic append to current end | No atomicity across clients; implemented as a rewrite of the whole object (README) | Server-side; atomic per WRITE RPC at an offset, but `O_APPEND` across clients is still the client's offset choice |
| `rename` | Atomic; either old name or new name, never neither | **Not atomic** (README: "no atomic renames of files or directories") | Required to be atomic to the client (RFC 1813 §3.3.14: "The operation is required to be atomic to the client") |
| `flock`/`fcntl` locks | Mutual exclusion enforced by the filesystem | Not implemented; s3fs documents no lock support and no inter-client coordination | NLM in v3/v4.0, protocol-embedded in v4.1+; `lock`/`nolock` mount options (nfs(5)) |
| Close-to-open consistency | Read the file after another client closes it and see the new bytes | Stat cache plus object read; s3fs stat cache defaults to 900 s (`stat_cache_expire`, man page) and there is no invalidation signal from the store | The client's documented model: open revalidates attributes, close flushes (RFC 8881 §13.10: "only provides close-to-open file data cache semantics") |
| Hard links | `link(2)` works | Not supported (README: "no hard links") | Supported in v3 and v4 |
| A namespace listing that is a point-in-time set | `readdir` is coherent | 1000-key pages over `ListObjects`, negative cache on by default; no snapshot guarantee | Server-side `READDIR`/`READDIRPLUS`, with cookies; a directory is a server object |
| Metadata as a first-class thing | `stat` returns mode, uid, gid, mtime | Practically yes, but *stored inside the object* as `x-amz-meta-*` headers (s3fs FAQ) | Yes, inodes on the server |
| Failure is an error | A dead server returns `EIO`/`ESTALE` | Errors surface, but a hung FUSE call can block uninterruptibly | `ESTALE` on a revoked handle (NFS3ERR_STALE, RFC 1813 §2.6); hard mounts block until the server returns (nfs(5)) |

Read the s3fs column again: nothing in it is a bug. Every entry is a documented consequence of the object model, listed by the maintainers themselves. The problem is not that s3fs is bad at being a filesystem; it is that applications treat the promises as granted.

### 2.2 What an object store actually offers

The S3 contract is deliberately small, and it is worth stating precisely because folklore about it is a decade out of date.

- **Objects are immutable whole units.** A write is a `PUT` of the entire object (or a multipart upload that becomes an object when completed). There is no in-place range write, no truncate, no append at the storage layer.
- **The namespace is a flat key space.** "Directories" are prefixes. `LIST` returns keys by prefix, paginated. Amazon S3 Express One Zone directory buckets, by contrast, are described by AWS as organising objects "into hierarchical directories (prefixes) instead of the flat storage structure of general purpose buckets" — a different bucket type with different pricing.
- **Consistency is strong, and has been since December 2020.** AWS states: strong read-after-write consistency for `PUT` and `DELETE` in all Regions; a `GET` or `LIST` initiated after a successful `PUT` response returns the data just written; and "Updates to a single key are atomic … you will get either the old data or the new data, but never partial or corrupt data." The 2015-era "S3 is eventually consistent" statements should not be repeated for AWS S3. What remains not atomic is *across* keys: "There is no way to make atomic updates across keys."
- **There is no lock.** AWS is explicit: "Amazon S3 does not support object locking for concurrent writers. If two PUT requests are simultaneously made to the same key, the request with the latest timestamp wins." (S3 Object Lock is WORM retention, a different feature entirely.) Conditional writes exist — `If-None-Match`, `If-Match` — but a filesystem emulation that does not use them cannot invent mutual exclusion.
- **Bucket *configuration* is not strongly consistent.** The same page separates it: "Bucket configurations have an eventual consistency model."

That last bullet matters more than it looks. "S3 is strongly consistent" is true of object data and object metadata reads; it is not a statement that every control-plane change is instantly visible everywhere, and it says nothing about a non-AWS implementation.

### 2.3 What NFS guarantees, and where those guarantees stop

NFS is a set of RPC procedures with an explicit error model. The three versions in production today differ in ways that change the answer to "is this safe for my workload?":

| Version | Spec | What it adds | What to know |
|---|---|---|---|
| v3 | RFC 1813 (June 1995, Informational) | Stateless server, 64-bit file sizes, `COMMIT` for stable writes | Statelessness means recovery is client-driven; locking is a sideband protocol (NLM), not part of the protocol |
| v4.0 | RFC 7530 | Stateful protocol: `OPEN`/`CLOSE`, leases, delegations, integrated locking, ACLs, no separate mount protocol | Introduced the id-to-name mapping problem (string principals instead of pure uid/gid) |
| v4.1 | RFC 8881 | Sessions (exactly-once semantics inside a session), pNFS parallel data layouts | "The NFSv4.1 protocol only provides close-to-open file data cache semantics" (§13.10) |
| v4.2 | RFC 7862 (2016) | Server-Side Copy, Application I/O Advise, Space Reservations, Sparse Files, Application Data Blocks, Labeled NFS | Server-side copy is the interesting one for this guide: it makes "copy a large file on the server" a metadata-ish operation rather than a data round trip |

NFS's guarantees are real but bounded:

- **Rename is atomic** within one filesystem on one server, per the v3 spec quoted above; the same server also notes that an implementation may internally use unlink/link/unlink and return `NFS3ERR_MLINK`.
- **Consistency is close-to-open, not coherent.** NFS does not give you a coherent page cache. A reader sees what was there at `open()` unless it asks again; writers' data is flushed at `close()` (or `fsync()`); `nocto` turns even this off.
- **Locks are protocol-level in v4** and historically NLM in v3. They are advisory, and they are only as good as every client using them.
- **Failure is a state you configure.** `hard` (the default) means the client retries the request indefinitely; `soft` returns an error after the retry count. `ESTALE` means your file handle is stale and the application's open file is gone.

The last point is the one people forget in both directions: NFS's failure mode is *loud and blocking*, and that is often what you want at 03:00 (see §7 and §11).

---

## 3. What s3fs Fakes

The emulation is ingenious and it is worth understanding mechanically, because once you see the translation you can predict every failure in §7 without running anything.

### 3.1 The emulation map

| Filesystem operation | What s3fs does on the wire | Cost consequence | Concurrency failure |
|---|---|---|---|
| `rename(a, b)` | Server-side `CopyObject` of `a` to key `b`, then `DeleteObject` of `a` (README: "renames via server-side copy"). For objects above the single-copy limit the copy is itself multipart, chunked by `multipart_copy_size` (default 512 MB per part, man page). **No rename API exists on a general purpose bucket** — AWS documents `RenameObject` as supported only by S3 Express One Zone | Two requests plus a full server-side copy of the object; the object is counted twice for the duration | Between copy and delete both names exist; while the copy is in flight only the old name exists. A concurrent `open(b)` gets `ENOENT`. No transaction, so no reader can be told "wait" |
| `write()` at an offset, or `O_APPEND` | Dirty pages accumulate in a local temp/cache file; on flush, the **whole object** is re-uploaded — the README says this is "optimized with multi-part upload copy", i.e. the untouched parts are copied server-side as multipart parts rather than re-uploaded (man page: `multipart_copy_size`, `multipart_size`, `max_dirty_data`, `streamupload`) | Every append to a 5 GB file is a 5 GB object rewrite, even if only bytes are copied. `max_dirty_data` bounds how much dirty data is allowed to accumulate locally before upload | Two clients mounting the same bucket both hold the whole object locally; whichever flushes last wins entirely, including undoing the other's edits. s3fs's README: "no coordination between multiple clients mounting the same bucket" |
| `open()`, `stat()`, `getattr()` | `HeadObject` per path, unless satisfied from the stat cache | Round-trip per uncached lookup; `stat_cache_expire` default 900 s, `max_stat_cache_size` default 100,000 entries (man page) | Stale attributes for up to the cache lifetime; a file created or deleted by another client is invisible (or negatively cached) until expiry |
| `readdir()` | `ListObjects`/`ListObjectsV2` with prefix and delimiter, paginated, `list_object_max_keys` default 1000 (man page) | One or more requests per page plus per-entry lookups; README: "metadata operations such as listing directories have poor performance due to network latency" | A listing is not a snapshot. Keys added or removed between pages can appear twice, or be missed, depending on where the cursor is |
| `link()` | Not implemented | — | Applications that expect hard links break at `link(2)` |
| `unlink()` of an open file | Object deleted; if another process still has it open, s3fs renames it to a hidden `.fuse_hidden*` object and removes it on last close — "which costs an extra server side copy" (man page, `hard_remove`) | Extra full-object copy per unlinked-open file | The hidden object is visible to any other tool listing the bucket |
| `chmod`/`chown`/`utimes` | Rewritten as object metadata (`x-amz-meta-mode`, `-mtime`, `-uid`, `-gid`, per the s3fs FAQ) — this means a metadata change is a request that touches the object | One API call, sometimes a copy | Another client's cached `stat` wins until expiry. Objects written by other tools (AWS CLI, `s3cmd`) lack these headers entirely — the FAQ states s3fs renders their mode as `d---------` and `----------` |
| `fsync()`/`close()` | `s3fs_fsync`/`s3fs_flush` uploads modified data synchronously (FAQ: "after 'close' returns in userspace, all modified data has been uploaded to S3") | Latency of a full upload on close, inside the application's critical path | Until `close()` returns, the data is not durable in S3 and no other client can see it. A crash between `write()` and `close()` loses those writes unless they were `fsync()`ed |

### 3.2 Three of these are categorically different from the others

Worth separating, because teams tend to fix the cheap two and never notice the third:

1. **Cost problems** (rename = copy, append = rewrite, listing = many requests). These are money and latency. They can be measured, budgeted, and in some cases designed around (`nocopyapi` plus a non-S3 rename protocol, larger objects, fewer listings).
2. **Staleness problems** (stat cache, negative cache, other tools writing without metadata headers). These are configuration. They have known knobs and they resolve themselves with time.
3. **Atomicity and coordination problems** (rename, locking, cross-client writes). These have **no configuration answer**. There is no s3fs mount option that makes rename atomic, because there is no S3 API that makes two keys change atomically. AWS states the same thing from the other side: "Updates are key-based. There is no way to make atomic updates across keys." Any fix has to change the application, the key layout, or the storage system.

### 3.3 The consequence you can actually observe

A rename hand-off — write `file.tmp`, then rename to `file.csv`, then tell the downstream process the file is ready — is the standard POSIX pattern for "someone else may now read this". On NFS it is correct by protocol. On s3fs:

```
t0  writer: PUT  dir/report.tmp          (visible as an object; named .tmp)
t1  writer: rename -> CopyObject report.tmp -> report.csv   started
t2  reader: LIST sees report.csv          (or does not, depending on timing)
t3  writer: copy completes
t4  writer: DeleteObject report.tmp
```

At t2 a listing may or may not show `report.csv`; a reader that saw it at t2 gets a 404. If the reader is watching for the disappearance of `report.tmp` instead, it may delete its own evidence before the copy completes. None of this is a bug in a legal sense — it is a rename implemented as two operations. §14 works through a version of this with a regulatory deadline attached.

### 3.4 The "still fine" cases

This section would be dishonest if it ended at the failure list. For a single writer doing sequential write-once-read-many work with no rename and no locks, s3fs's translation is nearly perfect: one `PUT` per file, one `GET` per read, and the object layout stays native ("s3fs preserves the native object format for files, allowing use of other tools like AWS CLI", README) so the same bucket is readable by ordinary S3 tooling. There is no single-writer penalty: the cost of a rename is only paid if you rename. The full case *for* s3fs is in §12 and §13, and it is not a short list.

---

## 4. The s3fs-fuse Feature Surface

### 4.1 What it is, mechanically

A single-threaded-per-request, multi-threaded FUSE daemon (`max_thread_count`, default 10, controls parallel requests) that keeps a local staging area, speaks S3 with SigV4 by default, and exposes files, directories, symlinks, mode bits, uid/gid and extended attributes (README features list). It is packaged widely: Debian/Ubuntu `apt install s3fs`, RHEL/CentOS via EPEL `s3fs-fuse`, Fedora, SUSE, Arch, Gentoo, Homebrew on macOS (with macFUSE), FreeBSD `fusefs-s3fs`, and AIX via a separate project (README).

Its licence is **GNU GPL v2** (README), which matters for §9.5 — a GPL FUSE daemon in the data path is a build-and-distribution consideration in some banks, not a legal blocker, but it is a question that gets asked.

Current release: **v1.98, 13 December 2026** (GitHub Releases API, checked 23 December 2026). Pin a version and read the man page of the version you deploy: the option set and the documented behaviour change between releases, and blog posts age badly against them.

### 4.2 Mount options that are actually documented

Every option below was read from the man page in the repository at `doc/man/s3fs.1.in` (master, checked 23 December 2026), with the default as stated there. This is a selection; the man page documents 76 options.

| Option | Default (per man page) | What it changes for a s3fs-vs-NFS decision |
|---|---|---|
| `use_cache=<dir>` | disabled | Local file cache. Required for reasonable read performance; consumes local disk. The FAQ states the cache is "unbounded" unless you bound it externally |
| `del_cache` | off | Deletes the local cache at start and exit (cold start every mount) |
| `stat_cache_expire` | 900 s | How long a cached `stat` is trusted. This is the staleness window other clients cannot shorten |
| `max_stat_cache_size` | 100,000 entries (~40 MB per man page) | Memory ceiling for the stat/symlink cache |
| `enable_negative_cache` / `disable_negative_cache` | negative cache **enabled** | NotFound answers are cached. This is why a file created by another client can stay invisible. `disable_negative_cache` trades latency for freshness |
| `kernel_cache` / `auto_cache` | FUSE options, not enumerated by s3fs | Kernel page-cache behaviour. The man page defers to the FUSE documentation for the full option set, so check the libfuse version you ship |
| `multipart_size` | 10 MB (min 5 MB, max 5 GB) | Part size for uploads |
| `multipart_threshold` | 25 MB (min 5 MB) | Size at which upload switches to multipart |
| `multipart_copy_size` | 512 MB | Part size for multipart **copy** — i.e. for large renames. Man page notes it must be at least 512 MB to copy the maximum 5 TB object |
| `singlepart_copy_limit` | 512 MB | Above this, a copy becomes multipart |
| `max_dirty_data` | 5120 MB (min 50 MB, `-1` disables) | Flush threshold for dirty data. The knob that decides how much unwritten work a crash can destroy |
| `streamupload` | disabled | Experimental: uploads concurrently with sequential writes. Marked "still experimental and may change" |
| `hard_remove` | off | Default renames an unlinked-but-open file to `.fuse_hidden*` and removes it on last close, "which costs an extra server side copy" |
| `passwd_file=<path>` | `${HOME}/.passwd-s3fs`, then `/etc/passwd-s3fs` | Credential file (mode 600). Precedence over the default paths |
| `profile` | `default` | Named profile from `${HOME}/.aws/credentials` |
| `iam_role` | none; `auto` accepted | Instance-profile credentials from the instance metadata service |
| `url` / `host` / `servicepath` | `https://s3.amazonaws.com` / same | Endpoint for non-AWS S3 implementations |
| `use_path_request_style` | off | Path-style requests for S3-like APIs that do not support virtual-host style |
| `sigv4` / `sigv2` | v4 only by default | Signature version |
| `storage_class` | `standard` | Server-side class per object (`standard_ia`, `onezone_ia`, `intelligent_tiering`, `glacier`, `glacier_ir`, `deep_archive`, …) |
| `use_sse`, `load_sse_c` | disabled | SSE-S3, SSE-C, SSE-KMS at the object level. SSE-KMS requires TLS endpoints (man page) |
| `nocopyapi`, `norenameapi` | off | For S3-like stores that lack the copy API. Man page warns `nocopyapi` increases traffic 2–3× |
| `allow_other` | FUSE default: owner only | Also forces `default_permissions`; the man page recommends `nosuid,nodev` alongside it. **This is the single-credential mount problem of §9** |
| `umask`, `mp_umask` | `0000` | Permission masks for the mountpoint and files |
| `use_xattr` | off | Store xattrs in the object |
| `requester_pays` | off | Requester-Pays buckets |
| `retries` | 5 | Retry count per failed S3 transaction |
| `connect_timeout` / `readwrite_timeout` | 300 s / 120 s | Network timeouts |
| `list_object_max_keys` | 1000 | Page size of `LIST` |
| `enable_content_md5`, `use_wtf8`, `compat_dir` | — | Integrity header, non-UTF-8 key encoding, directory-object compatibility |

Two notes on that table. First, **`complement_stat` does not appear in the current man page**; if you find it in an old blog post or an Ansible role, it is a historical option — check the version you deploy before copying it. Second, **none of these options is an atomicity option.** There is no `atomic_rename`, no `lock`, no `coherent_cache`. The knobs tune cost, latency and staleness; they do not add promises.

### 4.3 Caching layers, in order

1. **Kernel page cache** (FUSE, optionally `kernel_cache`/`auto_cache`) — fastest, least coherent.
2. **FUSE stat/symlink cache** — the `stat_cache_expire` / `max_stat_cache_size` pair, plus negative caching.
3. **s3fs local file cache** (`use_cache=<dir>`) — whole files staged on local disk; the FAQ notes it is unbounded by default and recommends external pruning. Man page: "it is only a local cache that can be deleted at any time".
4. **The object itself** — the only copy anyone else can see, and only after `close()`/`fsync()` completes the upload.

The layers are the reason s3fs feels fast in a demo and misbehaves in a shared setting: the four caches are per-client, and only the fourth is shared.

### 4.4 Credentials, and the identity question that follows

s3fs authenticates the *mount*, not the user. The supported paths are environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`), a `passwd_file` (`ACCESS_KEY_ID:SECRET_ACCESS_KEY`), the AWS credentials file with `profile`, or an instance role via `iam_role=auto` (README and man page). The practical consequence: everything that touches that mount — every local user, every container sharing the mount namespace — acts as the one IAM principal the daemon was started with. Per-user identity, the thing NFS has had since the 1980s, is simply not there. §9 works through what that does to least-privilege.

### 4.5 Where the alternatives sit, briefly

Only in relation to the s3fs-vs-NFS question, and without repeating [cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) §5:

| Tool | Interface | Relationship to this comparison |
|---|---|---|
| **Mountpoint for Amazon S3** | FUSE mount, Linux only, "available for production use on your large-scale read-heavy applications" (AWS docs, checked 23 Dec 2026) | Narrower than s3fs on purpose: "It can list and read existing files, and it can create new ones. It cannot modify existing files or delete directories, and it does not support symbolic links or file locking." Reads files up to 50 TB; excludes Glacier Flexible Retrieval, Glacier Deep Archive and the Intelligent-Tiering archive tiers. AWS's own recommendation for full POSIX is FSx for Lustre, not Mountpoint — an unusually candid sentence to find in a product page. GA post on the AWS News Blog is dated **9 August 2023**; the sibling [cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) §5.2 says "GA 2025", which does not match the post date (flagged in §15) |
| **JuiceFS** | FUSE + Hadoop SDK + S3 gateway; metadata engine (Redis/MySQL/SQLite/TiKV) + object storage for data | The only open option in this table that claims the full promise set: "fully POSIX-compatible", 8,813 pjdfstest cases passed, flock and fcntl global locks, atomic metadata operations via metadata-engine transactions, close-to-open consistency (README, checked 23 Dec 2026; latest release v1.4.2, 22 Oct 2026). Its published s3fs/EFS comparison is **vendor-published** — see §6 |
| **goofys** | FUSE, Go | Named in the s3fs README as "similar to s3fs but has better performance and less POSIX compatibility" — the vendor's own description of the trade |
| **blobfuse** | FUSE for Azure Blob | Same emulation class as s3fs, different store. Not surveyed here |
| **Amazon S3 Files** | NFS (port 2049) front end onto a bucket, built on Amazon EFS, launched per docs dated **7 April 2026** | The interesting one: it puts an actual file system (and NFS) in front of the object store, synchronising both ways, importing small files (<128 KiB by default) to a low-latency tier and streaming large reads (≥1 MiB) straight from S3. It is the vendor conceding that "POSIX on object" needed a real filesystem in the path |

---

## 5. NFS's Own Limits and Variants

The comparison is only honest if NFS gets the same treatment s3fs got. NFS's limits are fewer in the semantic dimension and larger in the operational one.

### 5.1 Version landscape

| | v3 | v4.0 | v4.1 | v4.2 |
|---|---|---|---|---|
| Spec | RFC 1813 (June 1995, Informational) | RFC 7530 | RFC 8881 | RFC 7862 (2016) |
| Server state | Stateless | Stateful: `OPEN`/`CLOSE`, leases, delegations | Sessions, exactly-once within a session | Extensions on 4.1 |
| Locking | NLM sideband (separate protocol, separate port) | In-protocol | In-protocol | In-protocol |
| Identity | Numeric uid/gid on the wire | Principals as `user@domain` strings; `idmapd` mapping required | Same | Same |
| Extras | `COMMIT` for stable writes | ACLs, delegations for cache coherence | pNFS layouts (parallel data path) | Server-Side Copy, Application I/O Advise, Space Reservations, Sparse Files, Application Data Blocks, Labeled NFS |

Practical notes on version choice, all from the specs above:

- **v3 is still everywhere**, including managed services (the sibling guide's table lists Google Filestore tiers as "NFSv3 (basic/enterprise)"). It is simple and stateless, and its locking depends on NLM, which is the first thing to break across NAT and firewalls.
- **v4.1 is the default in most cloud/enterprise deployments** and is what AWS EFS speaks. Sessions make lock and close semantics survive a connection reset better than v4.0's, and pNFS is the only path to a parallel data plane inside NFS.
- **v4.2's Server-Side Copy** is the direct analogue of S3's server-side `CopyObject`: it moves the copy out of the client's data path. It does *not* make rename atomic across servers, and it does not change the fact that a client-visible hand-off still needs a rename.

### 5.2 What close-to-open consistency does and does not mean

RFC 8881 §13.10 is explicit that NFSv4.1 "only provides close-to-open file data cache semantics": modified data is written at close, and a subsequent `OPEN` revalidates the change attribute. Read that sentence as a limit, not a feature:

- A reader that already has the file open will **not** see another client's writes. It sees them after closing and reopening.
- Two clients writing the same file concurrently is undefined-ish territory: they will each flush their own data at close, last close wins per region, with no merge.
- "Coherent" is not on the menu. If an application needs mmap-style coherence between containers, NFS is the wrong answer even though it is a "real" filesystem.

Compare to s3fs: s3fs has no close-to-open signal at all. It has a stat cache with a default 900-second lifetime and a negative cache that is on by default. A reader on s3fs sees another client's write when the object read happens (strong consistency helps here, see §2.2) but if it is reading bytes it already cached, or the stat cache says the file is not there, the freshness is governed by cache expiry, not by an open/close handshake. The difference is that NFS's window is designed and documented; s3fs's is a tuning surface.

### 5.3 Leases, delegations and what they protect

v4 leases give a client a time-bounded lock on a file's state; delegations let the server hand the client caching rights, with recall when another client wants access. This is the machinery that makes NFS caching safer than "everyone caches and hopes". It is also the machinery that generates the classic failure signature: a client machine with a dead network, holding a delegation, blocking everyone else's access to that file until the lease expires and its state is recovered (or not). A stateful NFS server that reboots and loses reclaim state returns `NFS4ERR_STALE_CLIENTID`/`EIO`-class errors to clients holding state.

If your mental model of NFS failure is "the mount comes back when the server comes back", the leases are why that sentence needs an asterisk.

### 5.4 Identity: uid/gid, idmapping, root squash

NFS carries identity in the request, which is both its strength and its oldest problem.

- **v3** trusts numeric uid/gid. Clients and server must agree on the numbers. If they do not, files change owner across the boundary. This is the original "uid mismatch" incident.
- **v4** carries string principals (`user@domain`) and requires an id-mapping daemon on both sides to translate. It is better across heterogeneous systems and it is one more thing that can be misconfigured, usually visibly (permission denied for everyone) rather than silently.
- **Root squash is the default**: "uid 0 is normally mapped to a different id: the so-called anonymous or nobody uid … By default, exportfs chooses a uid and gid of 65534 for squashed access" (exports(5)). `no_root_squash` turns it off (diskless clients, some container storage; also the most common self-inflicted NFS security hole). `all_squash` maps everybody to anonymous — the right option for a public read-only export, a disaster for anything else. `anonuid`/`anongid` let you pick a specific non-65534 identity for squashed traffic, which is the usual trick to let a squashed client write into a directory it owns.

The contrast with s3fs could not be sharper: s3fs has exactly one identity — the IAM principal in the credential file — and the `uid`/`gid` it presents on the mount are cosmetic attributes stored as object metadata. There is no per-user enforcement on the S3 side at all. Neither model is "more secure" in the abstract; they fail differently (§9).

### 5.5 Transport security

NFS grew up on trusted networks and its default security flavour is still `sys` — "the default--no cryptographic security" (exports(5)). The upgrade paths, per exports(5):

- **RPCSEC_GSS (Kerberos)**: `sec=krb5` (authentication only), `krb5i` (integrity), `krb5p` (privacy/encryption). Requires a Kerberos realm, service principals for the NFS host, and keytab management on every client.
- **RPC-with-TLS (RFC 9289)**: the Linux server supports it via `tlshd`; clients can opt to use it or continue without. The man page calls out that requiring `xprtsec=` is "particularly useful when using non-cryptographic security flavors such as sec=sys".
- **Or an overlay**: a VPN or an SSH tunnel, in the man page's own words, "transparent to the server".

Compare to s3fs: HTTPS/TLS to the S3 endpoint is the default and is not optional in practice (the man page requires TLS endpoints for SSE-KMS). Transport security is the one axis where the object-store path is *simpler*, and it should be conceded in any architecture review.

### 5.6 Managed NFS as the middle path

For a team that wants NFS semantics without running a server, the managed options are the ones the sibling guide tabulates: AWS EFS (NFSv4.1), Google Filestore (v3 tiers, plus NFSv3+ on the high-scale tier), Azure Files with NFSv4.1 on premium shares, FSx for NetApp ONTAP (v3/v4), Azure NetApp Files (v3/v4.1). Adding to that list as of this pass: **Amazon S3 Files**, which is explicitly built on EFS and mounts over NFS port 2049 while keeping the bucket as the source of truth.

That last item reframes the decision for someone who read this guide's title. The question is no longer "filesystem or object store". It is "which layer in front of the bucket is allowed to be slow, and which layer is allowed to be incoherent". S3 Files answers it by making the object store authoritative and the file system a cache with a synchronisation contract — which is, in one sentence, the same architecture as JuiceFS with a vendor-supplied metadata and cache layer.

---

## 6. The Performance Comparison That Is Honest

No numeric performance table appears in this guide. Not because the measurement is impossible, but because every number in circulation is either vendor-published or measured under conditions that do not transfer. What follows is the shape of the comparison, which is stable across environments, plus the reasons the numbers you will find are not comparable.

### 6.1 The mechanism that drives everything: a request, not a byte

Both systems are dominated by round trips, not bandwidth, for anything metadata-shaped:

- **NFS**: a `LOOKUP`, `GETATTR`, `READDIR` or `RENAME` is one RPC to a server on a LAN or in the same VPC/AZ. Latency is one network hop plus the server's inode work.
- **s3fs**: a `stat()` is a `HeadObject`, a `readdir()` is a `ListObjects` page, an `open`-then-`read` is a `GetObject`. Each is an HTTPS request to a regional endpoint. AWS publishes a latency figure for exactly one S3 storage class — S3 Express One Zone, "consistent, single-digit millisecond data access" (AWS docs, checked 23 December 2026). The docs reviewed for S3 Standard state no latency figure at all. That absence is itself the answer to "what number should I put in the design document": measure it in the region and placement you will deploy.

The structural difference is not "slower vs faster". It is that **the object path pays a per-request cost that scales linearly with the number of files and directories touched**, while the NFS path pays a per-request cost that is a LAN round trip. Workloads express this as a small-file penalty and a directory-listing penalty; a workload that reads ten large objects is unaffected.

### 6.2 Throughput

- **Large sequential reads**: both systems are fine, and both are bandwidth-bound. s3fs depends on `use_cache` for repeated reads and issues ranged GETs under the hood; Mountpoint's own selling point is "Amazon S3's elastic throughput" for read-heavy large-file workloads (AWS docs). An NFS server is bounded by its own disk/network unless you buy scale-out (FSx for Lustre, FSx ONTAP, Azure NetApp Files), which is the sibling guide's territory.
- **Large sequential writes**: s3fs writes multipart with `max_thread_count` (default 10) parallel requests and `multipart_size` (default 10 MB) parts. Throughput therefore depends on tuning that a naive `dd` test does not apply, and on `streamupload` (experimental, per the man page) if you want the upload to overlap the write.
- **Metadata-heavy work**: this is where the shape diverges predictably. Creating 100,000 small files through s3fs is 100,000 PUTs plus directory bookkeeping; through NFS it is 100,000 create RPCs plus the server's journal/fsync behaviour, which has its own cliff. Neither is a design you should choose without measuring, and both are the workload that most often surprises people (see §12).

### 6.3 Concurrency, and the cap nobody reads

`s3fs` has `max_thread_count` (default 10) as its own concurrency ceiling for parallel requests per mount (man page). NFS clients issue many concurrent RPCs and, more importantly, NFSv4.1 sessions and pNFS exist specifically to scale concurrency and parallel data paths. If the plan is "hundreds of workers on one shared volume", the s3fs mount is a per-client bottleneck by construction, and the usual answer is to mount it on every node and give each node its own thread budget — which reintroduces the multi-client coherence problem of §8.

### 6.4 Why naive benchmarks mislead

Five artifacts, in the order they usually appear:

1. **The upload happens on `close()`.** The s3fs FAQ states that data is uploaded when `close()` provokes `s3fs_flush`, and that `fsync()` forces the synchronous upload. A benchmark that writes in a loop and measures only the `write()` calls is timing local buffering. `fio` with `fsync=0` and no `end_fsync` measures nothing about S3.
2. **The cache is warm and invisible.** With `use_cache`, the second read of the same file never touches S3. With `stat_cache_expire` at 900 s, repeated `stat` calls are free. The benchmark reports the cache's speed and the network's absence.
3. **The dataset fits in RAM.** A dataset smaller than the client's page cache makes any filesystem look like memory. This is the most common way a vendor comparison looks spectacular.
4. **One file, no `readdir`.** `dd` on a single large file exercises neither the listing cost nor the per-file request floor, which is where s3fs's README says the problem is: "metadata operations such as listing directories have poor performance due to network latency". A benchmark that tests one stream has removed the variable that decides the outcome.
5. **The comparison is against the wrong NFS.** "s3fs vs NFS" measured against a single small NFS server on the same host, or against EFS in a different AZ, measures the network topology, not the protocol.

That naive filesystem benchmarking misleads is not a new observation. The FREENIX 2003 paper "NFS Tricks and Benchmarking Traps" (USENIX Annual Technical Conference 2003, FREENIX Track; title, venue and year verified 23 December 2026) is a full treatment of the early version of these traps in the NFS context — twenty-three years before this problem acquired a new object-shaped variant.

### 6.5 What the vendor benchmarks actually say

- **JuiceFS** publishes a comparative benchmark against Amazon EFS and s3fs using `fio` (sequential read/write) and `mdtest` (metadata IOPS), linked from its README. The page's own summary: "Redis is used as Metadata Engine in this benchmark. Under this test condition, JuiceFS performs 10x better than Amazon EFS and S3FS" (juicefs.com/docs/community/benchmark, fetched 23 December 2026). It is **vendor-published material from the system being benchmarked against both competitors**, the configuration stated is the metadata engine and the tool, and the text retrieved states no hardware, dataset size, cache configuration or measurement date. Treat the charts as a description of JuiceFS's intended operating regime, not as a neutral measurement. The README's own performance claim is "latency can be as low as a few milliseconds, and the throughput can be expanded nearly unlimitedly (depending on the size of the Object Storage)".
- **Mountpoint for Amazon S3**: AWS positions it for "large-scale read-heavy applications" and states it "cannot modify existing files". A benchmark showing Mountpoint beating s3fs on streaming reads and failing on random writes is not surprising; it is the advertised split.
- **s3fs itself** publishes no benchmark in its README, which is at least consistent.

### 6.6 The honest statement

A search run for a neutral, reproducible, published s3fs-vs-NFS head-to-head during this pass (23 December 2026) returned practitioner blog posts, a 2003 NFS benchmarking-traps paper, and vendor comparisons. **No controlled comparison was found with a published method, hardware, dataset size, cache configuration and both sides of the comparison measured by someone with no product to sell.** The position of this guide is therefore: describe the mechanism (§6.1), name the variable that decides it (files-and-directories touched per unit of work), and require a bake-off against your own dataset before any commitment. The Claims Audit (§15) records this as a negative finding, and §16 repeats it.

---

## 7. Failure Modes That Differ

This is where the two systems stop being comparable at all. Same symptom class — "the file write didn't work" — arrived at by completely different routes, with different detection times and different recovery actions.

### 7.1 The mount target disappears

| | NFS | s3fs-fuse |
|---|---|---|
| Default behaviour when the server is unreachable | `hard`: requests are retried indefinitely; the process blocks in `D` state until the server returns (nfs(5)) | Requests retry `retries` times (default 5) and then fail with an I/O error; timeouts are `connect_timeout` 300 s and `readwrite_timeout` 120 s (man page) |
| `soft` option | Available, documented, and famously dangerous: a soft mount that returns an error mid-write can truncate a file and the application can believe the rest was written | Equivalent is "the error surfaces at the syscall", which is arguably cleaner |
| What `mount` shows | `stale` or the mount is still listed; `stat` on the mountpoint hangs | The FUSE mount stays mounted. `df` may report whatever the cached values are. The daemon can be alive and every operation can be failing |
| Can you `umount -f`? | Sometimes; lazy unmount leaves open files on a dead handle | `fusermount3 -u` may fail if requests are blocked; the recovery is usually to kill the daemon |

The asymmetry worth writing into a runbook: **NFS's default is to hang loudly, s3fs's default is to slow down and then error.** An application that has a 30-second timeout on its work will notice both, but for different reasons.

### 7.2 Partial writes and the multipart window

The S3 PUT contract is atomic per key: an effective PUT either becomes the object or does not ("you will get either the old data or the new data, but never partial or corrupt data"). So there is no "half-written object" in the classic filesystem sense. There is something worse-shaped, because it is invisible:

- **Multipart uploads exist as fragments until completed.** AWS docs: "You can read multipart upload objects after they are complete." In-progress parts are not the object; the object simply does not exist yet. The docs do note you can read individual parts of an in-progress upload via the part-number read path, so a tool that knows the upload ID and part numbers can see fragments — an ordinary `GET` of the key cannot.
- **Abandoned multipart uploads persist and bill.** AWS's own lifecycle documentation devotes a page to aborting incomplete multipart uploads, and the abort rule is one of the standard hygiene rules for any bucket with large uploads.
- **s3fs ships a utility mode for this**: `s3fs --incomplete-mpu-list [-u] bucket` and `s3fs --incomplete-mpu-abort[=all |=<date format>] bucket` (man page synopsis, checked 23 December 2026). That syntax existing in the man page is the maintainers telling you this failure is common enough to need a CLI verb.
- **NFS has a different partial-write story**: a short write is a POSIX thing the application is supposed to handle; a client crash mid-write leaves whatever was committed, and NFSv3's `COMMIT`/v4's close-time flush define the durable boundary. The file is present and short, rather than absent. Which one is worse depends on whether the consumer checks a length or checks for existence.

### 7.3 Dirty data: the window s3fs opens and NFS does not

This is the failure that most often gets mistaken for a bug elsewhere in the stack.

- s3fs buffers writes locally. Flushing happens on `close()`, `fsync()`, or when `max_dirty_data` (default 5120 MB) is exceeded (man page; FAQ for the close/fsync semantics).
- Therefore: **writes acknowledged by the `write()` syscall are not in S3.** A process that writes a file and dies without closing it — killed, OOM, node lost — loses those bytes, and no other client ever saw them.
- Worse, the failure can surface at `close()`: the application's `write()` calls all returned success, and then `close()` returns `EIO` because the upload failed. Applications that ignore `close()`'s return value (very common) have logged success and produced nothing.
- NFS has an analogous window for page-cache data, but the boundary is defined by the protocol (close flushes; RFC 8881 §13.10) and the writers' data is on the same server everyone reads from, so the visibility semantics are the ones applications were written against.

### 7.4 Stale handles: `ESTALE` means two different things

- **NFS**: `NFS3ERR_STALE`/`NFS4ERR_STALE` means the file handle the client holds is no longer valid on the server — the file was removed and the inode recycled, the export was re-exported, the server lost state after a reboot (RFC 1813 §2.6: "The file handle given in the arguments was invalid. The file referred to by that file handle no longer exists or access to it has been revoked"). Recovery: reopen by path. Data in the client's cache for that handle is gone.
- **s3fs**: there is no file handle on the server side to go stale. What goes stale is client-side: the kernel's cached inode, the FUSE stat cache (900 s default) and the negative cache. A file deleted by another client can still `stat` successfully on your mount until the cache expires, and a file created by another client can `open` as `ENOENT` because a negative entry was cached. There is no `ESTALE` to distinguish "gone" from "not yet visible".

### 7.5 Reads that return the previous version

Three mechanisms, of which only one is s3fs's problem:

1. **Client caches** — the stat cache and negative cache above, plus `use_cache` local file copies. A `use_cache` file whose object changed behind s3fs's back may be served from local disk. This is a s3fs tuning problem and is fixable by not using `use_cache` for that mount.
2. **Non-AWS S3 implementations with weak consistency.** The s3fs man page's BUGS section is blunt and correct: "Amazon S3 offers strong read-after-write consistency, but some other S3 implementations are only eventually consistent. With these, reads can return stale data, and objects that were just created may not be found, for an indeterminate time. This is not a flaw in s3fs and it is not something a FUSE wrapper like s3fs can work around. The retries option does not address this issue." If you are mounting MinIO, Ceph RGW, StorageGRID or an on-prem gateway, this paragraph decides whether your read-after-write assumptions hold. In practice most of these now offer strong consistency for object reads; the point is that the guarantee is theirs, not s3fs's.
3. **S3 versioning**: with versioning enabled, a naive tool that pins a version ID or a stale listing can read a superseded object. Not a s3fs bug — an argument for reading by version ID when the audit trail requires exact bytes.

### 7.6 The "appears healthy and is not" cases

Three specific patterns, all of them real enough to be in the project's own documentation or issue history:

- **The mount is up, the credentials are wrong.** A mount that exists and operations that fail is the normal shape of a credential problem: the FAQ's first troubleshooting entry is "Are your credentials correct?", which tells you how often that is the answer. Mechanically, the daemon reads one credential source (its own 600-mode `passwd_file`, the credentials file of the user it runs as, or an instance role) and if that source is missing, denied or detached, the mount remains mounted while every object operation fails.
- **The local cache fills the disk.** The FAQ states the local cache "is unbounded" and suggests a cron-driven purge. s3fs needs local space to stage writes at all (man page: "s3fs requires local caching for operation"), and the man page provides `ensure_diskfree` and `free_space_ratio` for exactly this. A full cache filesystem turns into write failures that look like S3 failures.
- **`updatedb` walks the mount and takes the box down.** The FAQ has an entry for this: `updatedb` causing "ListBucket and HeadObject" traffic, and a separate entry "Becomes unstable using updatedb (kicked OOM Killer)" with the advice to exclude the mount point in `/etc/updatedb.conf` (`PRUNEPATHS`, `PRUNEFS`). This is the general shape of the problem: a filesystem that advertises a complete namespace invites every local indexer, backup agent and antivirus scanner to walk it, and each walk is a LIST storm over a remote object store.

### 7.7 What an on-call engineer notices

| Symptom | Likely NFS cause | Likely s3fs cause |
|---|---|---|
| All I/O on the mount hangs, `D`-state processes | Hard mount + unreachable server | Usually not this — s3fs errors after retries; if it hangs, more likely a blocked FUSE request |
| Files vanish and reappear | `ESTALE`, server state loss, lease recovery | Stat cache / negative cache expiry |
| Writes "succeed" and files are empty/missing | Client crashed before flush | Crash before `close()`, or the upload failed and `close()` returned an error nobody checked |
| `ENOSPC` on a mount with plenty of object capacity | Quota on the server | Local cache disk full (`use_cache` directory) |
| Listing is slow and the bill has extra LIST requests | NFS server overloaded | Something is walking the whole namespace (indexer, scanner, `updatedb`) |

---

## 8. Consistency Under Concurrency

The failures here are the ones that cost the most per incident, because they are intermittent, they happen under load, and they are not reproducible in a test environment with one client.

### 8.1 Two writers, same key

| | s3fs / S3 | NFS |
|---|---|---|
| What happens | Two clients each hold the object locally, each re-uploads the whole object on close. Last writer wins in full — including reverting the other's edits. AWS: "If two PUT requests are simultaneously made to the same key, the request with the latest timestamp wins" and "Amazon S3 does not support object locking for concurrent writers" | Both clients write byte ranges; the server serialises per RPC. Interleaved ranges are last-write-wins per range; the result can be a file neither client wrote. Advisory locks are the mechanism for avoiding it, and they only work if both clients use them |
| Detection | None, from the storage layer. With versioning you can see two versions and diff them | None, from the server; the application sees whatever bytes are there |
| Is there a "correct" answer? | No. Both are last-write-wins, and both need application-level coordination | No |

The honest reading: **NFS does not give you safe concurrent writes either.** It gives you smaller-grained unsafety (ranges rather than whole objects) and a locking mechanism you can actually use to avoid it. S3 gives you whole-object grained unsafety and no lock, and the conditional-write primitives (`If-Match`, `If-None-Match`) exist but s3fs's filesystem layer does not use them to emulate `flock`.

### 8.2 One rename, two readers

Modelled in §3.3 and worked with a deadline in §14. The concurrency statement is:

- s3fs's rename is a copy followed by a delete. Any observation made between the two operations is a valid observation of an impossible state — the name does not exist yet, or both names exist.
- NFS's rename is required to be atomic to the client (RFC 1813 §3.3.14 for v3; the same requirement carries in v4). Readers see one name or the other.
- If the copy is large (`multipart_copy_size` 512 MB parts by default), the window is not microseconds; it is the duration of a server-side copy of the object. For a multi-gigabyte file on a cold path, that is a measurable interval during which a polling consumer can see neither name.

### 8.3 A listing that is not a snapshot

`readdir` on s3fs is one or more `ListObjects` calls of up to `list_object_max_keys` (default 1000) entries each. There is no isolation between pages. A producer adding files while a consumer lists can therefore produce a listing that:

- includes an entry that was deleted before the consumer opened it,
- misses an entry added after the first page,
- shows two entries for the same key if it was recreated (with different ETags).

On NFS with a single server, `READDIR` with cookies has the same theoretical weakness (the directory changes underneath you), which is why the atomic-rename-plus-rename-into-place pattern exists on NFS too: a consumer that lists and then opens by name can still hit `ENOENT`, but a consumer that waits for a *present* sentinel file who rename is atomic gets a correct hand-off. The difference is not that NFS listings are snapshots — they are not — it is that **NFS gives you an atomic rename with which to build the sentinel, and s3fs does not.**

### 8.4 The lock the application assumed

This is the most expensive one, because it is silent by construction. A common application pattern:

```c
fd = open("/mnt/shared/ledger.lock", O_CREAT|O_EXCL, 0644);   /* "whoever creates it owns the lock" */
if (fd < 0) { back off and retry; }
f = fopen("/mnt/shared/ledger.csv", "a");   /* the critical section */
```

On NFS, `O_CREAT|O_EXCL` is a server-side atomic create: one client wins. On s3fs, the create is a PUT. Two concurrent `PutObject` requests for the same new key both succeed (last-writer-wins), and **both clients' `open` returns success**. The lock has not failed to exclude — it has failed to be a lock at all, and neither process can tell. There is no error to log and no retry to tune.

The same applies to `flock`/`fcntl` locks: s3fs implements no remote lock, so a lock taken on a s3fs mount is at best a lock local to that machine (depending on kernel and FUSE version, the kernel's local lock manager may satisfy it without ever involving the daemon), and it excludes nothing across clients. Bytes that look like a lock in an audit are a mutex local to the wrong scope.

### 8.5 Workarounds the community actually uses

These are patterns, not s3fs features. None of them needs a change to s3fs, and all of them move the coordination into the application or into another service.

| Pattern | Mechanism | Cost |
|---|---|---|
| **Single writer** | Exactly one client mounts read-write; everyone else is read-only or uses the S3 API directly. Documented in the README as the absence of "coordination between multiple clients" — the workaround is to not need coordination | Loses the "shared filesystem" property; scaling writers means sharding by prefix, which the application must implement |
| **Unique key, then manifest** | Write to a unique key (`report-<uuid>.csv` or `dt=2026-12-23/run-<id>/`), then publish completion by writing a small manifest object that lists the finished keys. Consumers read the manifest, never list | Requires the consumers to be manifest-aware. This is the object-native answer, and it is what most data pipelines actually do (the lakehouse/commit-protocol pattern, see [data/delta_lake_vs_iceberg.md](data/delta_lake_vs_iceberg.md)) |
| **Write-then-move** | Write to a temp key, then rename. **Does not work for atomicity on s3fs** — it is the same copy+delete. Works on NFS, and works on S3 if you replace "rename" with "write manifest" | This pattern is often recommended generically and it is precisely the one that does not transfer |
| **External lock service** | DynamoDB conditional write, a Redis lock, Zookeeper/etcd lease, a database row lock. All of them support compare-and-swap | One more dependency in the critical path; the correct answer when you need exclusion and the store cannot provide it |
| **Conditional writes at the API level** | `If-None-Match: *` on PUT gives create-if-absent semantics in S3. This is the primitive an exclusion mechanism would be built on | s3fs's filesystem layer does not expose it, so you leave the mount and use the SDK |
| **SQS-style queue or an event** | Producer puts an event when a file is complete; consumers read the event | Decouples; introduces its own delivery-guarantee question (ordering, duplicates, replay), which is a separate design exercise |

The common thread: **every workaround replaces a filesystem promise with a protocol or a service.** That is the real cost of choosing s3fs where the application wanted those promises — not the money (§10) and not the latency (§6), but that you now own, in code, what the filesystem claimed to own for you.

---

## 9. Security and Access

### 9.1 Who is asking

The two systems place identity in different places, and that determines what least privilege can even mean.

| | S3 + s3fs | NFS |
|---|---|---|
| Identity of a request | An IAM principal (role/user) signing the request — plus, increasingly, a session or an assumed role | A uid/gid carried in the RPC, optionally wrapped in Kerberos (`sec=krb5*`) |
| Identity granularity on a mount | **One principal per mount.** Everything that touches the mount is that principal | Per-*process* uid/gid, assumed to represent a human or service |
| Where authorisation is enforced | Server-side, per request, against IAM policy, bucket policy, access point policy, ACL (AWS: resource-based policies and IAM are the recommended mechanisms, ACLs are discouraged unless required) | Server-side, per request, via exported subtree + Unix permissions, and via export rules per client host |
| Where the rules live | JSON policy documents, versioned, diffable, testable | `/etc/exports`, plus filesystem permissions and ownership on the server |

s3fs's contribution to this table is the third row plus the second: it takes a policy that could be as fine-grained as `s3:GetObject` on `arn:aws:s3:::bucket/dt=2026-12-23/*` and presents it to the local filesystem as a single uid (stored as an `x-amz-meta-uid` header). Any local user who can reach the mount, with `allow_other` and the right mode bits, inherits the mount's entire policy. There is no "this user may read, that user may not" against S3.

### 9.2 Transport and at rest

- **s3fs → S3**: HTTPS/TLS. The man page requires TLS endpoints for SSE-KMS. Two options exist that weaken this and are documented with warnings: `no_check_certificate` ("This makes the connection vulnerable to man-in-the-middle attacks. Only use this option for testing") and plain-HTTP endpoints via `url=http://...` (the man page suggests specifying a URL explicitly — it does not recommend http). `public_bucket=1` mounts anonymously with no credentials at all, which is appropriate only for genuinely public data.
- **Encryption at rest**: SSE-S3, SSE-C (customer-provided keys on the request), SSE-KMS (key id or alias, with the key policy as a second authorisation boundary), and DSSE-KMS. s3fs exposes all of these via `use_sse` / `load_sse_c` and passes the corresponding headers. The important architectural point: the key policy is an independent principal boundary — even a compromised mount role cannot read objects encrypted with a key it does not have `kms:Decrypt` on.
- **NFS**: the default flavour is `sec=sys`, described by exports(5) as "the default--no cryptographic security". Options: `krb5` (authentication), `krb5i` (integrity), `krb5p` (privacy — encryption of the RPC payload). Modern Linux adds RPC-with-TLS (RFC 9289) via `tlshd` with `xprtsec=`, which exports(5) describes as particularly useful "when using non-cryptographic security flavors such as sec=sys". At rest, NFS has no built-in encryption: it depends on the server's disks and the filesystem underneath.
- **Concession**: the object path is simpler to make confidential. TLS is one default, key management is a managed service, and there is no Kerberos realm to build. This is the one dimension where the architecture review should simply accept that s3fs is ahead and NFS deployments often need a bolt-on (TLS or IPsec) they do not have.

### 9.3 Audit

- **S3**: CloudTrail data events record object-level `GetObject`/`PutObject`/`DeleteObject` with the principal and time; server access logs record requests per bucket. Both are per-request, and both name the IAM principal. See [audit_as_code_guide.md](audit_as_code_guide.md) for turning that into evidence.
- **NFS**: the server logs (or otherwise records) what the server is configured to record — typically nothing per file operation by default; audit is whatever the server's audit subsystem or the client's auditd gives you, and reconciling it across a fleet is bespoke work. For the banking angle in §14, this is not a minor point: "who wrote the EOD file" has a per-request answer on S3 and a much weaker answer on NFS.
- **The s3fs catch**: because a mount is one principal, the CloudTrail record says *the mount's role* wrote the object. It does not say which local process, let alone which human. If the audit requirement is "attributable to a person", neither the mount nor the NFS server gives you that for free; the difference is that on S3 you can make the mount principal itself narrow (one role per job, per prefix, per environment) so that "role/job/nyc-eod-report" is at least attributable to a *job*.

### 9.4 Which is harder to give a least-privilege path to

The honest answer differs by axis, and both answers are mechanical.

**Per-workload isolation: S3 is easier.** A policy can name a prefix, a set of actions, a KMS key, a condition on `aws:SourceVpc`/`aws:SourceVpce` or `aws:PrincipalTag`, and it can be attached to exactly one role that exactly one job uses. There is no filesystem equivalent of "this process may write only `s3://bucket/outbox/2026-12-23/`" that is enforced by the storage server regardless of what the process does. An NFS export is a directory tree with client-host rules; the client host is trusted to tell the truth about uid. If the requirement is "each job can only write its own directory and cannot even list the rest", S3 expresses that in one resource ARN and one condition; NFS expresses it as Unix ownership on subdirectories, which a root process on an allowed host can ignore (and which relies on `root_squash` actually being on for that export).

**Per-human-user isolation on a shared mount: NFS is the only one that has the concept.** If forty people must read the same share with different rights, an NFS export with uid/gid ownership and Kerberos gives per-request identity; s3fs gives one principal and a `uid` header. There is no way to make s3fs enforce per-user permissions against S3, because the local mode bits are metadata that the daemon writes, not an authorisation decision the server makes.

**The asymmetric risk that follows**: the s3fs risk is *over-privileged mounts*. A single role with `s3:*` on a bucket mounted with `allow_other` on a jump host is a very large blast radius that looks like a folder. The NFS risk is *misconfigured exports*: `no_root_squash` where it was not needed, `sec=sys` on an untrusted network, a wildcard client in `/etc/exports`, or an `rpcbind`/`mountd` exposure. Both lists are short and both are checkable in one page of config review — which is an argument for writing the config review rather than for picking a side.

### 9.5 Two s3fs-specific security notes

- **The credential file is a file.** `passwd_file` must be `chmod 600` and owned appropriately (README gives the recipe). The man page also warns that a `use_cache` directory shared with other users can be hijacked: "Other users must not be able to replace the files in the cache", with a note that in a world-writable directory such as `/tmp` another user can create the directory structure first and keep s3fs from using the cache. This is a local-privilege consideration, and it is why the cache belongs in its own directory owned by the daemon's user.
- **Licence is not an access-control issue but does come up.** s3fs-fuse is GPL v2 (README). Distributing it inside a product is a licensing question for legal, not a security question. It is mentioned here only because storage decisions in banks get reviewed by a committee that asks.

---

## 10. Cost

Every number here is a **planning range, not a quote**: it is what the vendor's public pricing page displayed on the date checked, in the region that page defaulted to. Rates change, regions differ, private pricing exists, and tax and currency are excluded. Check the page before putting a number in a business case.

### 10.1 Line items, checked 23 December 2026

**Amazon S3** (aws.amazon.com/s3/pricing; the figures below are the values the page displayed for its default region selector, which match the published US East (N. Virginia) rates; the [cloud_object_storage_comparison_guide.md](cloud_object_storage_comparison_guide.md) recorded the same $0.023 first-tier rate on 19 September 2026):

| Line item | Rate displayed | Note |
|---|---|---|
| S3 Standard storage | $0.023 /GB-month first 50 TB; $0.022 next 450 TB; $0.021 over 500 TB | Page states S3 measures in binary GB (1 GB = 2³⁰ bytes) |
| `PUT`, `COPY`, `POST`, `LIST` requests | $0.005 per 1,000 | Page: "LIST requests for any storage class are charged at the same rate as S3 Standard PUT, COPY, and POST requests" |
| `GET`, `SELECT` and all other requests | $0.0004 per 1,000 | The column is labelled "GET, SELECT, and all other requests"; `HEAD` is charged here |
| `DELETE` / `CANCEL` | Free | Page: "DELETE and CANCEL requests are free" |
| S3 Express One Zone storage | $0.11 /GB-month | Also the only class with `RenameObject`; PUT $0.00113/1,000, GET $0.00003/1,000 |
| S3 Standard-IA / One Zone-IA | $0.0125 / $0.01 per GB-month | 30-day minimum storage duration; 128 KB minimum billable object size |
| Versioning, replication, retrieval | Separate line items | Retrieval charges apply to IA/Glacier tiers, not to Standard |

**Amazon EFS** (aws.amazon.com/efs/pricing, same date, "Regional (Multi-AZ) with Elastic Throughput" view):

| Line item | Rate displayed |
|---|---|
| EFS Standard (SSD) | $0.30 /GB-month |
| EFS Infrequent Access | $0.016 /GB-month |
| EFS Archive | $0.008 /GB-month |
| Reads | $0.03 /GB transferred |
| Writes | $0.06 /GB transferred |

**Google Filestore** (cloud.google.com/filestore/pricing, same date, Iowa / `us-central1`): Basic HDD is listed as $0.045205479 per instance-hour plus $0.000219178 per GiB-hour — which is **≈ $0.16 per GiB-month** and **≈ $33 per instance-month** at 730 hours, arithmetic done here rather than quoted from the page. Filestore is provisioned-capacity: you buy GiB and an instance, whether or not you use them.

**Azure Files** (azure.microsoft.com/pricing/details/storage/files, same date): the page states two media tiers (SSD/"premium" and HDD/"standard") and both provisioned and pay-as-you-go pricing models ("Provisioned v2", and pay-as-you-go). The numeric tables did not render in text extraction for this pass — **the Azure per-GiB figures are unverified here**, and anyone costing Azure Files should read the page directly or use the Azure pricing calculator. Do not quote a number from this guide for Azure Files.

### 10.2 The structural difference

Storage per byte is not where the argument is:

- S3 at $0.023/GB-month versus EFS at $0.30/GB-month is roughly a **13×** difference on the storage line for the same 1 TB (arithmetic on the rates above, not a quoted ratio).
- But EFS is a file service you do not operate, and S3 is an object store: the comparison only means something once you state what you would otherwise run — a self-managed NFS server (computing you already pay for, plus a human), FSx/EBS-backed NFS, or EFS. The [cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) §5.3 and [finops_guide.md](finops_guide.md) cover that trade-off in the other direction.
- S3's per-request pricing is what makes s3fs cost behaviour *unusual*: storage is cheap, but the access pattern s3fs generates — many small requests, listings, repeated HEADs — is billed per request. On a general purpose filesystem nobody meters your `stat()` calls. On s3fs every uncached `stat()` is a billable `HEAD`.

### 10.3 Illustrative worked calculation: cheap storage is expensive when you list it

**Illustrative, not a customer case.** Arithmetic on the rates above, region as in §10.1, dated 23 December 2026.

Assume a bucket with **10,000,000 objects of 100 KB each** (≈ 1 TB), the shape you get when a business drops one file per transaction per day into a prefix.

| Item | Arithmetic | Cost |
|---|---|---|
| Storage, S3 Standard | 1,000 GB × $0.023 | **$23.00 /month** |
| One full `LIST` of the namespace | 10,000,000 / 1,000 keys per page = 10,000 requests × $0.005/1,000 | $0.05 |
| One `HEAD` per object (a stat walk) | 10,000,000 × $0.0004/1,000 | $4.00 |
| One namespace walk that lists **and** stats | $0.05 + $4.00 | **$4.05** |
| The same walk, hourly, for a month | 720 × $4.05 | **$2,916** |
| One `GET` of every object | 10,000,000 × $0.0004/1,000 | $4.00 |

The punch line is the ratio: one scan costs **$4.05, about 18% of the monthly storage bill**; running that scan hourly costs **$2,916, roughly 127× the storage bill**. The `LIST` calls are 1.2% of the walk cost; the per-object `HEAD`s are 98.8%. Which is why the mitigation is never "make listing cheaper" — it is "stop walking 10 million objects": exclude the mount from `updatedb` (§7.6), stop the indexer, keep a manifest, or use an inventory report rather than a live listing.

Second illustration, for the rename path (**illustrative**): 100,000 renames per day of 50 MB objects. Each rename is one `COPY` request ($0.005/1,000 → **$0.50/day** for the whole day's renames). The requests are not the cost. The cost is the server-side copy time, the transient double-counting of 5 TB of storage while the copies exist, and the window in which a consumer can see a partially handed-off state (§3.3). A rule that "we'll just rename instead of rewriting" is therefore *correct about the request charges* and *wrong about everything that matters*.

Third illustration (**illustrative**): a 5 GB object appended to 1,000 times a day. Each append re-uploads the object in ~10 multipart parts plus a completion request → roughly 11 requests per append, ≈ $0.06/day in request charges. Again the requests are trivial; the 5 TB/day of internal copy and the latency on the application's `close()` path are not.

### 10.4 What the numbers mean for the decision

- If the workload is **read-mostly large files**, s3fs is cheap in exactly the way the storage line suggests, and the request line is noise.
- If the workload is **millions of small files**, the request line can exceed the storage line, and the dominant cost is the *walk*, not the read. This is the single most useful piece of arithmetic in this guide.
- If the workload needs **POSIX semantics**, the comparison is EFS/Filestore/FSx at $0.16–$0.30 per GiB-month against S3 at $0.023 — and the decision is then about whether the semantics or the 13× are worth more, plus whether a self-managed NFS server changes the arithmetic (it usually does at scale, and usually does not at small scale when you count the patching).
- EFS also bills per GB read and written ($0.03/$0.06 on the elastic-throughput view): a workload that reads the whole dataset daily pays more than the storage figure suggests, the same trap as S3's request line, from the other direction. Neither pricing model rewards traffic.

---

## 11. The Operational Burden

### 11.1 Who runs what

| | NFS | s3fs |
|---|---|---|
| The server | You do — or you buy EFS/Filestore/Azure Files/ANF/FSx. A self-managed NFS service is: kernel server on a host, `nfs-kernel-server`/`rpcbind`, exports and idmap configuration, a filesystem underneath, backup, capacity planning, HA (VIP + Pacemaker/DRBD, or a NAS appliance, or NFS-Ganesha scale-out), and a patching cadence for the whole stack | Nobody. AWS owns the storage service. The durability, availability and capacity story is S3's, documented in [s3_architecture_guide.md](s3_architecture_guide.md) |
| The client | Kernel NFS client on every node, mount options per mount, `idmapd` when v4 principals are in play | The s3fs daemon on every node: package (or container image), FUSE, libcurl, credential delivery and rotation, cache directory ownership and capacity, version pinning |
| Where the daemon can die | The server | Every client, independently |

The direction of the operational delta is easy to state: **NFS concentrates the burden in one place; s3fs distributes it across the fleet.** Concentrated burden is one server to patch, one config to review and one dashboard to watch — and one thing whose failure takes everyone down. Distributed burden is a fleet-wide dependency with no single console: forty hosts each with a FUSE daemon, each with its own cache directory, each with a credential file that can expire at a different time.

### 11.2 Mounting at boot

Both need the network up first, and on systemd both are solved the same way, with slightly different option sets:

- **`_netdev`** — instructs the mount unit to wait for the network. s3fs documents this itself: the README's `/etc/fstab` example is
  `mybucket /path/to/mountpoint fuse.s3fs _netdev,allow_other,nosuid,nodev 0 0`, and the FAQ's "Could not connect at booting" answer is "add `_netdev`" and "start `netfs` service". The README adds a note that `netfs` may need to be running at boot for the fuse module to be loaded.
- **`x-systemd.automount`** (with `x-systemd.idle-timeout`) — mounts on first access instead of at boot. Useful for s3fs (no cost until something touches the path) and dangerous for NFS if the application races the automount.
- **`nofail`** — keeps a missing NFS server from dropping the host into emergency mode. For s3fs the analogous concern is a bucket or endpoint that is not reachable at boot; `nofail` stops the boot from blocking, but then the application may start against an empty mountpoint.
- **`allow_other` + `default_permissions`** — where other local users need access; the man page recommends pairing with `nosuid,nodev`.
- **`bg`/`fg`**, `soft`/`hard`, `intr` — NFS-specific and the usual source of "the host didn't boot" incidents.

The rule for both: any mount that a system needs at boot is a boot-time dependency, and a boot-time dependency on a remote service is a way to take down a fleet during someone else's outage. `nofail` plus an application that fails closed is the pattern; `_netdev` alone is not.

### 11.3 Monitoring

| What to watch | NFS | s3fs |
|---|---|---|
| Is it up | `nfsstat`, `mountstats`, RPC retransmit counters, `stat` on the mountpoint with a timeout | `mountpoint -q`, daemon process, a canary `stat`/`write`/`read` round-trip — and be aware a successful `stat` may be served from the stat cache |
| Is it healthy | Server CPU/disk/network, lease and delegation pressure, `rpc.statd`/lockd health on v3 | S3 request metrics: 4xx (credential/policy), 5xx and throttling, `LIST` volume per prefix, bytes in/out, plus the client's own cache-disk free space and daemon logs (`dbglevel`, `curldbg` while debugging) |
| What the user sees | I/O wait, `D`-state processes, `ESTALE` in application logs | Latency on `close()`/`fsync()` (that is the upload), `EIO` from `close()`, disk-full on the cache volume, OOM from namespace walkers |

The s3fs monitoring trap is the one from §7: a mount can be *mounted* and *useless*. The health check must exercise the object path — write a byte, read it back, delete it — not just confirm the mount exists.

### 11.4 What an on-call engineer can actually do at 03:00

**NFS incident.** There is a server to look at. Check whether it is up and reachable (`ping`, `showmount -e`, `rpcinfo`), check the exports and the underlying filesystem, check whether the outage is a failover that did not happen, restart `nfs-server` if the server is up but stuck, and if the server is gone, the decision is failover or restore from backup. Client-side, `umount -f`/`umount -l` clears a dead mount; applications get `EIO`/`ESTALE` and need restarting. Everything here is a runbook step against infrastructure the team owns. The hard moment is the one where the server is up and the clients still block: that is lease/state recovery, and the answer is usually "wait for lease expiry, then restart the client's `rpc.statd`".

**s3fs incident.** There is no server. The steps are: confirm the S3 control plane is healthy (AWS Health Dashboard), confirm the mount principal still has credentials and permission (`aws sts get-caller-identity`, then a direct `aws s3 ls` against the same prefix — bypassing the mount is the fastest diagnostic), check the local cache filesystem for space, check for a walker generating a LIST storm, then bounce the mount (`fusermount3 -u`, restart the daemon, remount) and check for lost dirty data. If the data was written but not closed, it is gone; the recovery is a re-run of the job, and someone needs to find out which job's `close()` returned an error that nobody checked.

The difference in flavour: **NFS gives you a box to log into and a state to repair. s3fs gives you a permission question and a client to restart.** Teams that are good at infrastructure operations find the first more comfortable even when it is more work. Teams with no infrastructure ownership — application teams inside a bank, for example — usually find the second more comfortable until the first time a `close()` fails silently.

---

## 12. The Honest Use-Case Matrix

Verdicts are per workload. No row is a recommendation of one product over another in general.

| Workload | Needs | s3fs fit | NFS fit | Verdict, and why |
|---|---|---|---|---|
| **Shared config / golden files** (small, read-mostly, rarely change) | Read by many, written by few, small | Good with `use_cache` and a warm stat cache. Writes are rare, so the rewrite cost is irrelevant | Good; the classic NFS case since 1985 | Either. If the files already live in S3 and change monthly, s3fs is fine and avoids a second copy. If they change hourly and forty hosts re-read them, EFS removes the per-request cost. The failure to watch is the stat cache hiding a change |
| **Big sequential reads** (TB-scale datasets, model training, image rendering) | Throughput, streaming, no writes | Good; this is what it was built for. Consider **Mountpoint for Amazon S3**, which AWS explicitly positions for "large-scale read-heavy applications" including ML training and image rendering | Bounded by the server's bandwidth unless you buy scale-out (FSx for Lustre, FSx ONTAP, ANF) | s3fs or Mountpoint if the data is in S3; Lustre-class if the workload also writes at scale. The cost of NFS here is the server you must size, not the protocol |
| **Small-file workloads** (millions of files, metadata heavy) | Low-latency `stat`/`create`/`readdir` at high rate | **Poor.** Per-object requests, `LIST` pages, HEAD-per-entry walks, request bills that exceed storage bills (§10.3) | Better per operation; the server's inode/fsync path becomes the limit | Neither. An object store read through a filesystem API is the worst of both. Use the object API with a manifest, or a lakehouse table format ([cloud_object_storage_lakehouse_guide.md](cloud_object_storage_lakehouse_guide.md)) |
| **HPC / parallel writes** (MPI, many writers, byte-range, barriers) | Concurrent writers, locks, POSIX, high IOPS | **No.** Whole-object rewrite per write, no locks, no client coordination | v4.1+pNFS or, honestly, Lustre/BeeGFS/GPFS — NFS alone is a single-server bottleneck | A parallel filesystem (FSx for Lustre on AWS). This is the row where the sibling guide's landscape is the right answer and both columns of this guide are wrong |
| **Container shared volumes** (RWX across pods) | Mount per pod, multi-writer, ownership | Risky: one principal per pod, no coordination, and pod restarts re-mount with cached metadata. CSI drivers exist (the README links `csi-s3`) | Standard answer: EFS via the EFS CSI driver, CephFS via Rook/ODF | NFS-class (EFS/CephFS) for RWX. The exception: read-only dataset mounts where every pod only reads — s3fs or Mountpoint is a reasonable and much cheaper answer |
| **Data-lake landing zone** (raw files dropped by batch, read by engines) | Write-once, large volume, engines read by prefix | Works: the files land as normal objects, readable by Athena/Spark/Spectrum. The risk is that a *producer* using s3fs relies on rename or lock behaviour it does not have | Unusual for a lake; adds a NAS layer that the engines do not want | The API (producer) + engine-native readers. s3fs is acceptable only for a legacy producer that cannot be changed and writes one object once |
| **Backups** (large sequential writes, occasional restores) | Sequential write, cheap capacity, restore throughput | Good: big sequential multipart uploads are its best case; restore is a streaming read | Capacity is expensive (EFS $0.30/GB-month, §10.1) and restores compete with production I/O | Use the backup tool's S3 connector, not a mount, unless the tool insists on a path. If it insists, s3fs is one of the least-bad ways to satisfy it |
| **ML checkpoints** (large files rewritten frequently, latest-complete must be readable) | Overwrite semantics, atomic replace, quick recovery | **Awkward.** Overwriting a checkpoint rewrites the whole object; the write is atomic per key, so a reader sees old or new — but "which checkpoint is complete" needs a manifest, and a crash mid-write loses everything not flushed | Works: write `ckpt.tmp`, rename over `ckpt.latest` — atomic on NFS | NFS/parallel FS for checkpointing, or write each checkpoint to a unique key and publish a pointer object. The second option is cheaper and is what distributed training frameworks already do |

### 12.1 Read this row before picking s3fs for anything shared

If the workload satisfies all four of these, s3fs is a reasonable engineering choice and the caveats in this guide do not bite:

1. **One writer** (one process, one host, one job at a time per prefix).
2. **Write-once, read-many**: files are created and then only read.
3. **No rename** in the application's logic — or a rename that is not part of a correctness argument.
4. **No locking**, and no reliance on `flock`/`O_EXCL` for exclusion.

That is a large fraction of real batch workloads: an export job dumps files, a consumer reads them, nobody renames anything. For those, s3fs gives a shared view of the same data that the analytics tools already read, at object-storage prices, with no server. The measured cost of the compromise in that regime is near zero.

### 12.2 The case against this guide's own thesis

It is worth stating plainly where s3fs wins and this guide's emphasis would mislead you:

- **Read-only dataset distribution to many readers.** s3fs (or Mountpoint) with `use_cache` on a large read-only bucket is cheaper, simpler and more scalable than any NFS deployment, and no POSIX promise is being violated because no promises are being asked for.
- **Legacy applications that only speak paths.** A vendor binary that takes a directory path, writes one file once, and reads it once is not going to be rewritten for an SDK. s3fs is the cheapest way to give it persistent, cheap, durable storage with no server.
- **Cost at low friction.** At small scale, the EFS bill ($0.30/GB-month plus per-GB read/write) versus S3 ($0.023/GB-month) settles the argument for any workload that can tolerate the semantics. Add the absence of an NFS server to patch and it is not close.
- **Single-writer pipelines.** See §12.1. Most pipelines are single-writer, and the "no coordination between clients" limitation is then a statement about a scenario that does not occur.
- **The vendor is converging on the same answer.** Amazon S3 Files (April 2026, §5.6) is AWS putting a file system in front of S3 — which means the argument is not "object storage cannot be a filesystem", it is "s3fs was an early, cheap approximation of one, and there are now better-funded approximations in the same position".

### 12.3 The case for the case against: where s3fs is the wrong answer, plainly

Stated so the two sections do not cancel out:

- Any hand-off that relies on **atomic rename** for correctness (§3.3, §14).
- Any workload that relies on a **lock** for mutual exclusion (§8.4).
- Any **multi-writer** workflow on the same file or prefix (§8.1).
- Any **metadata-heavy** or small-file workload, on cost grounds alone (§10.3).
- Any **checkpoint/overwrite/latest** pattern at speed (§12, final row).

---

## 13. Where Neither Is Right

Three shapes of problem appear in the "s3fs or NFS?" conversation and belong in neither column.

### 13.1 It is a block device

A database, a write-ahead log, a message broker's journal, or anything doing `O_DIRECT`-style aligned I/O with its own buffer manager wants a block device, not a filesystem. Neither NFS nor s3fs is correct: the database will open a file, `fsync` in its own pattern, and rely on write ordering and error semantics that no network filesystem promises and that an object emulation certainly does not. The answer is EBS-class block storage attached to the node, or the managed database service. (The sibling [cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) covers the Ceph RBD side of this; the point here is only that this decision is upstream of the one in this guide.)

### 13.2 It needs a filesystem, not a mount

If the requirement is "full POSIX, multiple writers, locks, atomic renames, and it must sit on top of object storage", then the answer is neither s3fs nor NFS-as-you-would-run-it — it is a filesystem that took POSIX seriously and put a metadata service in front of the object store. JuiceFS is the open option in this repo's survey (§4.5; [cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) §5.1), with the honest caveats: a metadata engine to run (Redis/TiKV/MySQL, and its HA story), and vendor-published performance claims that need your own bake-off. Amazon S3 Files is the managed option, which is the vendor building the same architecture (file system + sync layer + object store as source of truth). And EFS/Filestore/FSx are the option that skips object storage entirely and charges accordingly.

The reason to name this section at all: teams arrive at "s3fs is flaky, let's use NFS" or "NFS is expensive, let's use s3fs" and both of those moves are usually wrong for a workload that needs all the promises. The third option is a different system, not a different choice between the same two.

### 13.3 The data is really a stream of events

A surprising number of "shared folder" requirements are a queue wearing a directory's clothes: files appear one at a time in order, a consumer takes each and acknowledges it, and the producer must not lose one. A filesystem — NFS included — is a poor queue: no acknowledgement, no redelivery, no ordering guarantee, and polling is how you discover new work. Neither s3fs nor NFS gives you delivery semantics; a queue (SQS, Kafka) or a database table with `SELECT ... FOR UPDATE` does. The filesystem-shaped version of this pattern is the manifest (§8.5), and even that is a queue with one item.

### 13.4 "Do not share a filesystem between services"

The pattern worth naming because it is the cheapest fix available: if two services share a mounted filesystem as their integration contract, the contract is invisible. It is not typed, not versioned, not observable as an interface, and it fails in whichever of the two ways this guide has described. Replacing the mount with an explicit interface — an object plus a manifest, an event, an API call — makes the failure modes part of the design instead of part of the incident. This is a well-worn argument; the s3fs-vs-NFS framing only adds that the argument is *stronger* when the shared thing is a mount over an object store, because two of the four POSIX guarantees the shared code probably assumed were never there.

The counterpoint, because there is one: shared-filesystem integration is not going away for vendor software, for COTS products that only read directories, and for legacy settlement systems. When the alternative to a mount is a multi-year application change, a mount is the answer and the question becomes which mount, which is what this guide is about.

---

## 14. A Cymbal Bank Worked Example

**Cymbal Bank** is this repo's fictional bank. The scenario below is constructed to exercise the mechanics, not lifted from an incident. The regulatory pressure is named generically: **end-of-day (EOD) regulatory reporting, with a hard cut-off and an audit trail**. The specific filing format and the specific regulator are deliberately out of scope — what matters is Cymbal Bank's own control statement, which reads:

> The complete set of EOD extract files for the reporting date was produced, received, deduplicated, and made available to the submission process before the 02:00 SGT cut-off; the set is reproducible for audit.

### 14.1 The layout and the hand-off

| Element | Detail |
|---|---|
| Producer | `cymb-eod-extract`, a batch job on three EC2 workers, writes one CSV per legal entity per sequence number |
| Consumer | `cymb-eod-assemble`, validates each file, records it in its processed ledger, then deletes it from the landing prefix |
| Landing prefix | `s3://cymb-eod-landing/2026-12-23/`, mounted on all four hosts with s3fs (three producers read-write, one consumer read-write) |
| Timing | Batch runs 23:00 → 01:30; consumer polls every 60 s; cut-off 02:00; submission window opens 03:00 |
| The POSIX pattern the developers reached for | Write `…-001.csv.part`, `mv` it to `…-001.csv`, and rely on the consumer polling for `*.csv` as the "ready" signal |

Every part of that pattern is idiomatic on a local filesystem and on NFS. On s3fs it breaks in four separate ways, three of which are silent.

### 14.2 What actually happens on the s3fs mount

| Step | What the producer's s3fs does | What the consumer's s3fs can observe |
|---|---|---|
| 1. `open` + `write` of `…-001.csv.part` | Bytes buffered locally; nothing on S3 until `close()` | Nothing |
| 2. `close()` | `s3fs_flush` → multipart upload → object `…-001.csv.part` appears (atomic, complete) | A listing now shows the `.part` object. A consumer filtering `*.csv` ignores it; a consumer filtering `*.csv*` starts processing it — a torn read of a file still being written, from the *consumer's* perspective |
| 3. `mv …-001.csv.part → …-001.csv` | `CopyObject` of the whole file, then `DeleteObject` of the source. The destination appears complete; the source disappears after | During the copy: only `.part` exists. After the copy: **both** names exist until the delete lands. A poll that lands in that window sees 48 files where the run produced 47 |
| 4. Consumer polls the prefix | — | The listing is `ListObjects` pages of 1,000 keys, taken with no snapshot isolation. Nothing stops it observing step 3's intermediate state |
| 5. Consumer `stat`s the file it just saw | — | If its s3fs mount previously `stat`ed that name and got `ENOENT`, the **negative cache entry is still live** (enabled by default; `stat_cache_expire` 900 s). The file exists in S3 and the consumer's mount says it does not |
| 6. Consumer deletes what it processed | `DeleteObject` (free) | The "complete set" is now partly gone from the landing prefix. What the set *was* at 01:47 can no longer be reconstructed by listing |
| 7. Retry, if worker 2 times out at 01:20 | Re-runs `mv` for the same name → another copy, another delete | If the first copy's delete had failed, two objects with the same name exist under versioning, and both are "visible" to a version-aware consumer |

And the multi-writer problem that has nothing to do with rename: **two workers writing the same key is last-write-wins with no error, no lock and no notification.** AWS states it plainly — the request with the latest timestamp wins, and S3 does not support object locking for concurrent writers. The consumer cannot tell that a file it already processed was silently replaced by the other worker's copy. If the checksum in the contract were the only defence, the file would still be "valid" — just not the one that was supposed to win.

The negative-cache row is the one that ends careers at 01:55: a file created at 01:46 is invisible to a consumer whose stat cache holds an `ENOENT` for that name until 02:01, one minute after the cut-off. This is not a race in the nanosecond sense; it is a fifteen-minute staleness window in the default configuration, against a 60-second poll interval and a fixed deadline.

### 14.3 What NFS would have fixed, and what it would not

**Fixed:**

- `mv` is a `RENAME` RPC, "required to be atomic to the client" (RFC 1813 §3.3.14). The consumer sees `…-001.csv.part` or `…-001.csv`; it never sees both, and it never sees a name appear before the bytes are there.
- Close-to-open: the producer's `close()` flushes to the server; the consumer's `open()` revalidates. There is no 900-second staleness window for a name that did not exist a minute ago (the client revalidates on open; the `cto` option is the default).
- The "ready" marker pattern is sound: write `.part`, close, rename, and a consumer that waits for the sentinel has a genuine happens-before.

**Not fixed:**

- **Two workers writing the same key is still last-write-wins.** NFS's per-RPC serialisation makes it a file of interleaved bytes rather than one worker's whole file, which is arguably worse. The multi-writer design flaw is the application's, in both columns.
- **Duplicates from retries.** NFS would not deduplicate a re-run either; `rename` over an existing name simply replaces it (atomically), and the consumer that already processed the first version has no way to know.
- **A hard mount at 01:50.** If the NFS server is unavailable during the window, the default `hard` mount blocks the batch past the cut-off. An s3fs mount would have failed the request and let the job retry. NFS trades silent incorrectness for a loud, deadline-breaking hang — better, but it still breaks the deadline.
- **Attribution.** Without Kerberos (`sec=krb5`), the NFS server trusts whatever uid the client claims; with it, the audit trail is per-uid but needs a realm and keytabs on all four hosts. Neither gives you "this object was produced by run `2026-12-23-1930` on worker 2".

### 14.4 The design that meets the control

Neither mount does, because the control is about a **set** and a **deadline**, and a directory has no concept of either. The design that passes all six lines of the control statement:

1. **Unique key per attempt, never a rename.** The producer writes to
   `s3://cymb-eod-landing/2026-12-23/run=2026-12-23T2330Z-7f3a/cymb-eod-<entity>-<seq>.csv`.
   A re-run gets a new `run=` segment. No key is ever overwritten, so nothing is lost by a collision and no lock is needed.
2. **A manifest written last.** After every file is uploaded and its checksum computed, the producer writes
   `…/run=2026-12-23T2330Z-7f3a/MANIFEST.json` containing: run id, producer identity (job name + instance + attempt), file count, and for each file the key, byte size and SHA-256. The manifest is the *only* thing the consumer polls — one `GET` of a known key, not a listing of a prefix. It is the "ready" marker, and unlike a directory's state, a manifest either exists in full or does not exist at all.
3. **The consumer is idempotent per `run=`.** It reads the manifest, validates count and checksums, and records the run id in its processed ledger. A duplicate manifest (retry) is a no-op. A partial run cannot be consumed because its manifest does not exist.
4. **The cut-off is a timestamp assertion, not a directory listing.** "Complete before 02:00" is checked against the manifest's write time and the object timestamps, both recorded in the manifest. The submission job refuses a manifest whose declared set is short of the expected entity count.
5. **Reproducible for audit.** Nothing is deleted. The `run=` prefix and its manifest are retained (lifecycle transitions them to a colder class, not to oblivion). "What was submitted on 23 December" is answerable by `GET` of one manifest object, and the manifest is written once per run and never rewritten — a re-run is a new `run=` with its own manifest — and if the audit requirement is WORM, S3 Object Lock exists for exactly that (see [s3_architecture_guide.md](s3_architecture_guide.md) §7 on versioning and §9 on security controls).
6. **Attribution.** The manifest names the job and the attempt; CloudTrail data events name the role and the time for every `PutObject`; the two together answer "who produced this set" without an NFS uid in sight. See [audit_as_code_guide.md](audit_as_code_guide.md) for the evidence pipeline, and [market_data_integrity_guide.md](../banking/market_data_integrity_guide.md) / [risk_data_aggregation_guide.md](../banking/risk_data_aggregation_guide.md) for the consumption-side controls this feeds.

### 14.5 The control-by-control comparison

| Control | s3fs + rename + polling | NFS + rename + polling | Unique key + manifest |
|---|---|---|---|
| Complete set at cut-off | Fails: 15-minute negative-cache window, non-snapshot listings, 60 s poll | Holds for visibility (atomic rename, close-to-open); the set is still a listing, so a concurrent writer can still be missed | Holds: the manifest *is* the set, and it is written after the last file |
| No duplicates | Fails on retry; both names exist in the copy+delete window | Fails on retry (rename replaces, but a consumer that already consumed has no signal) | Holds by construction: new `run=`, idempotent consumer |
| Reproducible at audit | Fails unless nothing was ever deleted; no record of intent | Weak: files may be deleted after processing; listing later cannot reconstruct the set | Holds: manifests retained, checksums recorded |
| Attributable to a producer | Weak: CloudTrail names the mount role, not the worker | Weak without Kerberos; per-uid with it, still no job identity | Holds: run id, job, instance, attempt in the manifest |
| Survives an infrastructure failure in the window | Retry-safe for writes; credentials and mount health are the risks | **Hangs past the cut-off** on a hard mount | Retry-safe; no server; a failed run simply has no manifest |
| Cost at this volume | Storage negligible; the walk/HEAD cost of a 47-file landing prefix is trivial — the request bill is not the problem here, correctness is | EFS at $0.30/GB-month (§10.1) for a few hundred MB is also trivial | Same storage as the s3fs design; the manifest adds one small object per run |

### 14.6 What a Cymbal Bank architect should take from this

- The hand-off failed because *a directory listing was used as a control*. That is the root cause; the mount is the proximate cause. Replacing s3fs with NFS would fix the visibility mechanics and leave the control dependent on a listing, on a poll, and on nothing being deleted.
- The rename pattern is not the villain in itself — it is the right pattern on NFS and a hopeful one on s3fs, and the reason is a protocol requirement (RFC 1813 §3.3.14) that S3 has no equivalent of on a general purpose bucket. Note that even the one S3 feature named "rename" (`RenameObject`) exists only in S3 Express One Zone — a single-AZ, $0.11/GB-month directory bucket, which is not where you would put a regulatory landing zone.
- If the legacy producer cannot be changed at all, then the honest options are: a real filesystem (EFS, or Amazon S3 Files if the bucket must remain authoritative), or accept a documented manual control ("a named operator confirms the file count at 01:45 before submission"). The second is a real option in banking — it is a compensating control — but it must be written down, assigned, and tested, not assumed to be covered by the filesystem.
- And note what the manifest design costs: an application change. That is the whole trade. The mount is free; the semantics are not.

---

## 15. Claims Audit

Everything asserted in this guide as fact, with where it came from and when it was checked. All checks were performed on **23 December 2026**.

| # | Claim | Status | Source | Checked |
|---|---|---|---|---|
| 1 | s3fs-fuse is a FUSE filesystem that mounts a bucket on Linux, macOS, FreeBSD and AIX | verified | README, github.com/s3fs-fuse/s3fs-fuse (master) | 23 Dec 2026 |
| 2 | s3fs features: "large subset of POSIX including reading/writing files, directories, symlinks, mode, uid/gid, and extended attributes", random writes and appends, multi-part for large files, renames via server-side copy, optional SSE, MD5 integrity, in-memory metadata caching, local disk data caching, v2/v4 signatures | verified (quoted) | README, "Features" list | 23 Dec 2026 |
| 3 | s3fs limitations: whole-object rewrite for random writes/appends (optimised with multipart copy), poor directory-listing performance, eventual consistency on non-AWS providers, **no atomic renames**, **no coordination between multiple clients**, no hard links, inotify local-only | verified (quoted) | README, "Limitations" list | 23 Dec 2026 |
| 4 | Latest s3fs-fuse release is v1.98, published 13 December 2026 | verified | GitHub Releases API, `releases/latest` | 23 Dec 2026 |
| 5 | s3fs-fuse licence is GPL v2 | verified | README, "License" | 23 Dec 2026 |
| 6 | `stat_cache_expire` default 900 s; `max_stat_cache_size` 100,000 entries (~40 MB); `retries` 5; `multipart_size` 10 MB; `multipart_threshold` 25 MB; `multipart_copy_size` 512 MB; `max_dirty_data` 5120 MB; `list_object_max_keys` 1000; `connect_timeout` 300 s; `readwrite_timeout` 120 s; `max_thread_count` 10; `use_cache` disabled by default; negative cache enabled by default | verified | man page `doc/man/s3fs.1.in`, master | 23 Dec 2026 |
| 7 | s3fs documents 76 options; `complement_stat` is not among them | verified | option list extracted from the man page | 23 Dec 2026 |
| 8 | s3fs utility mode: `--incomplete-mpu-list [-u] bucket` and `--incomplete-mpu-abort[=all \| =<date format>] bucket` | verified (quoted) | man page, SYNOPSIS | 23 Dec 2026 |
| 9 | s3fs maximum object size is 5 GB with a single PUT and 5 TB with multipart (per S3's limits) | verified (quoted) | man page, NOTES | 23 Dec 2026 |
| 10 | s3fs FAQ: local cache "is unbounded"; data uploaded when `close()` provokes `s3fs_flush`; `fsync` forces synchronous upload; mode/uid/gid/mtime stored in `x-amz-meta-*` headers; objects from other tools render as `d---------`/`----------`; `updatedb` causes LIST/HEAD traffic and can trigger the OOM killer; `_netdev`/`netfs` for boot | verified (quoted) | GitHub wiki, s3fs-fuse FAQ | 23 Dec 2026 |
| 11 | s3fs default behaviour for an unlinked-but-open file is to rename it to a hidden `.fuse_hidden*` object and delete on last close, at the cost of "an extra server side copy" | verified (quoted) | man page, `hard_remove` | 23 Dec 2026 |
| 12 | S3 is strongly read-after-write consistent for PUT and DELETE in all Regions; a GET/LIST after a successful PUT reflects it; a single key update is atomic and never returns partial or corrupt data; writes across keys are not atomic; S3 does not support locking for concurrent writers — latest timestamp wins | verified (quoted) | AWS docs, Amazon S3 data consistency model (`Welcome.html#ConsistencyModel`) | 23 Dec 2026 |
| 13 | Bucket *configurations* have an eventual consistency model | verified (quoted) | same page, following paragraph | 23 Dec 2026 |
| 14 | AWS announced strong read-after-write consistency for all applications in December 2020 (s3fs README links the announcement that "Amazon S3 now delivers strong read-after-write consistency automatically for all applications") | verified (title and page exist; publication month per the announcement's dated URL) | aws.amazon.com/about-aws/whats-new/2020/12/… | 23 Dec 2026 |
| 15 | `RenameObject` is supported only by S3 Express One Zone, and is priced as PUT/COPY/POST/LIST | verified (quoted) | aws.amazon.com/s3/pricing, footnote on the requests table | 23 Dec 2026 |
| 16 | S3 Standard $0.023/GB-month (first 50 TB); PUT/COPY/POST/LIST $0.005 per 1,000; GET/SELECT/other $0.0004 per 1,000; DELETE and CANCEL free; LIST charged at the PUT rate; pricing measured in binary GB | verified (quoted) | aws.amazon.com/s3/pricing | 23 Dec 2026 |
| 17 | S3 Express One Zone $0.11/GB-month; directory buckets organise objects into hierarchical directories rather than the flat structure of general purpose buckets | verified (quoted) | aws.amazon.com/s3/pricing; AWS S3 docs, "What is Amazon S3?" | 23 Dec 2026 |
| 18 | Multipart uploads: "You can read multipart upload objects after they are complete"; individual parts of an in-progress upload are readable via the part-number path; parts persist until completed or aborted | verified (quoted) | AWS docs, multipart upload overview | 23 Dec 2026 |
| 19 | EFS (Regional, Multi-AZ, Elastic Throughput view): Standard $0.30/GB-month, IA $0.016, Archive $0.008, reads $0.03/GB, writes $0.06/GB | verified (quoted) | aws.amazon.com/efs/pricing | 23 Dec 2026 |
| 20 | Filestore Basic HDD: $0.045205479 per instance-hour + $0.000219178 per GiB-hour in Iowa (`us-central1`); ≈ $0.16/GiB-month and ≈ $33/instance-month at 730 h | rate verified; derived monthly figures are this guide's arithmetic | cloud.google.com/filestore/pricing | 23 Dec 2026 |
| 21 | Azure Files offers SSD ("premium") and HDD ("standard") tiers and both provisioned and pay-as-you-go models; per-GiB figures **not verified** | partially verified | azure.microsoft.com/pricing/details/storage/files (numeric tables did not render) | 23 Dec 2026 |
| 22 | Mountpoint for Amazon S3: a FUSE file client (not NFS); "available for production use on your large-scale read-heavy applications"; can list/read and create, cannot modify existing files or delete directories, no symlinks, no file locking; reads files up to 50 TB; Linux only; excludes Glacier Flexible Retrieval, Glacier Deep Archive and Intelligent-Tiering archive tiers; AWS recommends FSx for Lustre for full POSIX | verified (quoted) | AWS docs, "Mount an Amazon S3 bucket as a local file system" | 23 Dec 2026 |
| 23 | Mountpoint's GA announcement post is dated 9 August 2023; the sibling [cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) §5.2 dates it "GA 2025", which does not match this post | verified (page metadata `datePublished`); sibling guide's date is inconsistent with it | AWS News Blog, "Mountpoint for Amazon S3 – Generally Available and Ready for Production Workloads" | 23 Dec 2026 |
| 24 | Amazon S3 Files: shared file system that connects AWS compute to S3 data "as files with full file system semantics and low-latency performance", built using Amazon EFS, mounted over **NFS port 2049** via mount targets; bidirectional synchronisation; imports files below a configurable threshold (default <128 KiB) to high-performance storage; streams reads ≥1 MiB from S3; data expires from high-performance storage after a configurable 1–365 day window (default 30) | verified (quoted) | AWS docs, "Working with Amazon S3 Files" and "Mounting your S3 buckets on compute resources" (doc pages dated 7 April 2026) | 23 Dec 2026 |
| 25 | JuiceFS: fully POSIX-compatible, 8,813 pjdfstest cases passed, flock and fcntl global locks, strong consistency claimed, 64 MiB chunk / 4 MiB block, metadata in Redis/MySQL/SQLite/TiKV, Apache 2.0 | verified (quoted) | JuiceFS README, main | 23 Dec 2026 |
| 26 | JuiceFS latest release v1.4.2, 22 October 2026 | verified | GitHub Releases API | 23 Dec 2026 |
| 27 | JuiceFS benchmark page benchmarked against EFS and s3fs with fio and mdtest, "Redis is used as Metadata Engine", claims "10x better than Amazon EFS and S3FS" | verified (quoted) — **vendor-published** | juicefs.com/docs/community/benchmark | 23 Dec 2026 |
| 28 | s3fs README describes goofys as "similar to s3fs but has better performance and less POSIX compatibility" | verified (quoted) | README, References | 23 Dec 2026 |
| 29 | NFSv3 RENAME "is required to be atomic to the client"; `NFS3ERR_STALE` means the file handle is invalid / access revoked | verified (quoted) | RFC 1813 §3.3.14, §2.6 | 23 Dec 2026 |
| 30 | RFC numbers and titles: RFC 1813 NFS Version 3 Protocol Specification (June 1995, Informational); RFC 7530 NFS Version 4 Protocol; RFC 8881 NFS Version 4 Minor Version 1 Protocol; RFC 7862 NFS Version 4 Minor Version 2 Protocol | verified | rfc-editor.org RFC texts | 23 Dec 2026 |
| 31 | RFC 8881: "The NFSv4.1 protocol only provides close-to-open file data cache semantics" | verified (quoted) | RFC 8881 §13.10 | 23 Dec 2026 |
| 32 | RFC 7862 adds Server-Side Copy, Application I/O Advise, Space Reservations, Sparse Files, Application Data Blocks, Labeled NFS | verified (quoted) | RFC 7862 abstract | 23 Dec 2026 |
| 33 | NFS mount options `hard` (default) retries indefinitely, `soft` errors after retries; `cto`/`nocto` selects close-to-open cache coherence and is the default; `lock`/`nolock` selects NLM | verified (quoted) | nfs(5), man7.org | 23 Dec 2026 |
| 34 | NFS exports: root squash is the default, uid 0 mapped to anonymous, exportfs default 65534; `no_root_squash`, `all_squash`, `anonuid`/`anongid`; `sec=` flavours `sys` (default, no cryptographic security), `krb5`, `krb5i`, `krb5p`; RPC-with-TLS per RFC 9289 via `tlshd` | verified (quoted) | exports(5), man7.org | 23 Dec 2026 |
| 35 | "NFS Tricks and Benchmarking Traps" is a USENIX Annual Technical Conference 2003, FREENIX Track paper | verified (title/venue/year) | usenix.org event page | 23 Dec 2026 |
| 36 | The illustrative cost arithmetic §10.3 (18% of storage bill per scan; $2,916/month for hourly walks; 127×; 1.2%/98.8% split) | arithmetic on the rates in row 16, performed in this pass | this guide | 23 Dec 2026 |
| 37 | EFS storage-to-S3 ratio ≈ 13× ($0.30 vs $0.023) | arithmetic on rows 16 and 19 | this guide | 23 Dec 2026 |

Claims **not** verified are listed in §16 and left out of the table rather than dressed up.

---

## 16. What Could Not Be Verified

Honest gaps, in the order they mattered while writing.

1. **No neutral, reproducible s3fs-vs-NFS head-to-head exists to cite.** A search during this pass (23 December 2026) returned practitioner blog posts, a 2003 NFS benchmarking-traps paper, and vendor comparisons (JuiceFS's own charts, AWS's Mountpoint positioning). Nothing found published a method, hardware, dataset size, cache configuration, and both sides measured by a party with no product to sell. Every performance statement in §6 is therefore mechanistic, not numerical.
2. **A latency figure for S3 Standard.** AWS publishes "single-digit millisecond" for S3 Express One Zone and no latency number in the S3 Standard documentation pages reviewed. Any ms figure quoted for `HEAD`/`LIST`/`GET` against S3 Standard in a design document is either measured locally or someone's blog post; it is not from AWS.
3. **Azure Files per-GiB rates.** The pricing page's tables are rendered client-side and did not appear in the text extracted in this pass. §10.1 says so and gives no number. Anyone costing Azure Files must read the page or use the calculator.
4. **Whether s3fs exposes S3 conditional writes.** S3 supports `If-None-Match`/`If-Match` on `PutObject`. This guide asserts that s3fs's filesystem layer does not use them to emulate `flock` or `O_EXCL`; that assertion was **not** confirmed by a documented statement in the man page or README, only by the absence of any lock option in the option list and the README's statement that s3fs provides no coordination between clients. Treat the "no lock" claim as documented; treat "does not use conditional writes internally" as unverified.
5. **`flock()`'s exact local behaviour on a s3fs mount.** §8.4 describes it as "at best local to that machine (depending on kernel and FUSE version)". The specific behaviour of the kernel's local lock manager for FUSE filesystems that do not implement remote locks was not verified against FUSE documentation in this pass.
6. **The JuiceFS benchmark charts.** The page was fetched; the numbers inside its SVG charts and any method page behind them were not re-verified. The quoted "10x" claim, the metadata engine (Redis) and the tools (fio, mdtest) are verified; the configuration and date are not stated in the text retrieved.
7. **Author list of the FREENIX 2003 paper.** Title, venue and year verified from the USENIX event page; the author list was not re-read, so the paper is cited without author names.
8. **s3fs rename's behaviour with versioning enabled.** The interaction (whether the delete of the source creates a delete marker that a version-aware lister still shows) follows from how S3 versioning works rather than from s3fs documentation, and was not tested. §14.2 step 7 flags the observation as conditional on versioning.
9. **Whether the current s3fs release issues a `HEAD` per directory entry during `readdir`.** This matters for the cost arithmetic (a per-entry `HEAD` is 98.8% of the walk cost in §10.3). The illustration states the assumption explicitly ("if the tool stats each object"); the current implementation's exact request pattern for `readdir` was not confirmed from the source or docs. Read the method as "a listing plus per-entry stats", which is what the man page's `enable_negative_cache`/`disable_negative_cache` language implies ("may increase the number of HeadObject requests to check if an object exists") but does not quantify.
10. **Exact GA date of Mountpoint beyond the blog post date, and the reason the sibling guide says 2025.** The post carrying the announcement title is dated 9 August 2023. The discrepancy with [cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) §5.2 could not be resolved without editing that guide, which this pass deliberately did not do.

Two older claims that this guide deliberately does **not** make anywhere: that S3 is eventually consistent for object reads (false for AWS S3 since December 2020 — §2.2), and that NFS cannot do atomic renames (false — RFC 1813 §3.3.14 requires it).

---

## 17. Glossary, Cross-References and The Close

### 17.1 Glossary

| Term | Meaning here |
|---|---|
| **s3fs-fuse** | The C++ FUSE filesystem that mounts an S3 bucket at a path. "s3fs" in this guide means this project. Not to be confused with the Python `fsspec`/`s3fs` library |
| **POSIX promise set** | The bundle of guarantees an application assumes from a filesystem: write-at-offset, atomic rename, locking, close-to-open coherence, hard links, a first-class metadata namespace, and errors that mean something (§2.1) |
| **Close-to-open (CTO) consistency** | The NFS model in which modified data is flushed at `close()` and attributes are revalidated at `open()`. NFSv4.1's only data-cache guarantee (RFC 8881 §13.10). Disabled by the `nocto` mount option |
| **Object (S3)** | Immutable whole unit addressed by bucket + key (+ version). Replaced, not modified |
| **Multipart upload** | An object uploaded in parts (1–10,000, 5 MB minimum per part except the last) and assembled on completion. Invisible as an object until completed |
| **Server-side copy** | `CopyObject`: the store copies the object internally, no data round-trips through the client. s3fs uses it for rename; NFSv4.2 has an analogous Server-Side Copy operation |
| **Negative cache** | A cached "this object does not exist" answer. On by default in s3fs (`enable_negative_cache`); the reason a newly created object can be temporarily invisible to a client that looked too early |
| **Delegation** | An NFSv4 grant of caching rights to a client, recalled when another client needs the file. The source of the "dead client blocks everyone" failure signature |
| **Root squash** | NFS export behaviour mapping uid 0 to the anonymous uid (65534 by default); the default. `no_root_squash` disables it |
| **`sec=` flavours** | NFS security flavours: `sys` (no cryptographic security, the default), `krb5`, `krb5i`, `krb5p` (exports(5)) |
| **`_netdev`** | fstab/mount option telling systemd to wait for the network before mounting. Used by both NFS and s3fs mounts |
| **Manifest pattern** | Write files to unique keys, then write a small object listing the completed set. The object-native replacement for "rename when done" (§14.4) |
| **EOD / cut-off** | End-of-day regulatory reporting; the deadline by which a complete, deduplicated set must be handed to the submission process |
| **Listing (LIST)** | `ListObjects`/`ListObjectsV2`, paginated (default page 1,000 keys). Charged at the PUT/COPY/POST rate on S3; not a snapshot |

### 17.2 Cross-references

Within this repository, from `technology/`:

- [cephfs_alternatives_guide.md](cephfs_alternatives_guide.md) — the storage landscape this guide sits beside; §5.1 JuiceFS, §5.2 POSIX-on-object, §5.3 managed cloud filesystems.
- [s3_architecture_guide.md](s3_architecture_guide.md) — S3 internals: consistency, storage classes, versioning, security, performance.
- [cloud_object_storage_comparison_guide.md](cloud_object_storage_comparison_guide.md) — cost structure, egress, lock-in of object stores.
- [cloud_object_storage_lakehouse_guide.md](cloud_object_storage_lakehouse_guide.md) — the "read it with a table format instead of mounting it" answer.
- [storagegrid_guide.md](storagegrid_guide.md) — a self-hosted S3 endpoint (relevant to §7.5's non-AWS consistency paragraph).
- [ephemeral_filesystem_linux.md](ephemeral_filesystem_linux.md) — tmpfs/overlayfs, the local-filesystem baseline.
- [finops_guide.md](finops_guide.md) and [audit_as_code_guide.md](audit_as_code_guide.md) — the cost discipline behind §10 and the audit evidence behind §9.3 and §14.4.
- [data/delta_lake_vs_iceberg.md](data/delta_lake_vs_iceberg.md) — commit protocols and manifests as the object-native answer to the rename problem.
- [../banking/risk_data_aggregation_guide.md](../banking/risk_data_aggregation_guide.md) and [../banking/market_data_integrity_guide.md](../banking/market_data_integrity_guide.md) — the downstream data-integrity controls that consume files like the ones in §14.
- [../banking/ai_genai_banking_compliance_guide.md](../banking/ai_genai_banking_compliance_guide.md) — the compliance framing for reproducible, attributable data sets.

External sources used, all checked 23 December 2026: the s3fs-fuse README, man page and wiki FAQ; AWS S3 documentation (consistency model, Mountpoint, multipart upload, S3 Files) and the S3, EFS and Filestore pricing pages; the JuiceFS README and benchmark page; RFC 1813, 7530, 7862, 8881; Linux nfs(5) and exports(5); the USENIX FREENIX 2003 paper cited in §6.4.

### 17.3 The Close

The question in the title is not "which is faster" or "which is cheaper". It is: **which promises does this application actually rely on, and which layer is going to keep them?**

s3fs-fuse is a good tool with a written, accurate list of the promises it does not keep. Everything in §3, §7 and §8 reduces to one design decision by its maintainers: translate filesystem calls into object requests, and be honest about what the translation cannot carry. That honesty is worth respecting. It is also the reason a shared s3fs mount should be treated as an *access mechanism* rather than a *shared filesystem*: it gives many hosts a view of the same objects, at object prices, with no server to run — and it does not give them a shared namespace in the sense an application developer means.

NFS keeps more of the promises and charges for them in the two currencies this guide has spent most of its length on: a server to run and patch, or a managed service at roughly thirteen times the per-gigabyte price; and an identity model that has to be right before any audit conversation starts. It fails loudly and blocks, which at 03:00 is usually a kindness.

The way out of the choice is the one the worked example ends on. When a hand-off needs a **set** to be complete, deduplicable and reproducible at a deadline, no directory state — remote or local — is going to carry that assertion. A manifest does, because a manifest is the assertion. The mount is free; the semantics are not; and paying the application change once is cheaper than paying for the incident on the day the cut-off is missed.

Neither product is the answer. The control is.

---

**Jack Liu Shurui** — Solution Architect, Cymbal Bank (Singapore)
*Maintained in [github.com/jackliusr/research](https://github.com/jackliusr/research). Corrections welcome via issue.*
