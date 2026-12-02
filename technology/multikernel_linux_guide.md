# Multikernel Linux - many kernels, one machine, and a name that travels

> **Standfirst.** This guide is about a word that outran its mechanism. In 2009 a group at ETH Zurich and Microsoft Research Cambridge published a design called the multikernel: one operating system, structured as a network of independent cores that share no memory and keep replicated copies of OS state consistent by agreement. In 2026 a small company in San Jose shipped an out-of-tree Linux patchset called Multikernel Linux: several complete, independent Linux kernels on one machine, each owning a private slice of cores, memory and devices, sharing nothing but a region of memory used as a filesystem. The two designs are answers to the same question - what should be shared between cores - and they give different answers. The paper says replicate the state and pay for agreement. The product says partition the hardware so that there is no shared kernel state to replicate, and pay for fragmentation instead. Almost every mistake a reader can make about Multikernel Linux comes from assuming the second is an implementation of the first. It is not, the vendor says so in its own FAQ, and the interesting engineering is in the gap. This guide therefore does four things: it states what the 2009 paper actually claims, in the authors' words and with their numbers deliberately left out; it states what Multikernel Linux verifiably is, from the vendor's documentation and the public record, which contains no peer-reviewed evaluation at all; it argues the strongest case for the architecture the multikernel was invented to replace, because Linux paid the coherence bill and the bill turned out to be payable; and it prices all three architectures in the currencies they actually spend. It refuses four claims. It does not claim that Multikernel Linux implements Baumann's design. It does not claim that multikernels are faster, or that Linux is finished, or that the out-of-tree patchset is on any path into mainline - there is no such path and no timeline. It prints no performance figure of any kind, from the paper or from the vendor, because a number lifted from a 2009 prototype or a 2026 vendor blog is not evidence about your workload. And it does not pretend the repository it lives in contains the source material: section 1.2 measures that inversion and prints the result.

> **Byline:** Jack Liu Shurui, Solution Architect  \
> **Repo:** personal research library | **Series:** Operating Systems & Systems Architecture | **Domain:** OS Architecture / Virtualization  \
> **Date:** December 2026 | **Sources read:** 2026-12-02

> **How to read it.** Section 1 is the housekeeping: it defines eleven terms twice over, prints the measurement that motivates the whole guide, and states the thesis and its boundary. Section 2 is the problem the multikernel was invented to solve - cache coherence - and it is written to be understood by someone who has never read a coherence protocol. Section 3 is the centre of the guide and the only section that must be understood before the rest is useful: the three design principles, the inversion that makes the model radical, and the premise it silently depends on. Section 4 is Barrelfish, the prototype, read honestly as a research vehicle rather than a product. Section 5 separates microkernel from multikernel, because conflating them is the most common error in this literature. Sections 6 and 7 are the empirical core: what Multikernel Linux verifiably is, and the decomposition question its name obscures. Section 8 is the counter-argument, and it is deliberately the second strongest section in the file: Linux paid the coherence bill, and the payment is the most important fact in the argument. Section 9 scores the dispute. Section 10 puts three cost ledgers side by side. Section 11 examines the analogy that connects this literature to the agent guide it came from, and section 12 lists the ways this kind of reasoning fails. Section 13 is a worked example with a real decision in it. Sections 14 to 16 are the apparatus: the claims audit, what could not be verified, and the glossary.

---

**Contents**

1. [Overview, Decoder, the Measured Inversion, Thesis and Boundary](#1-overview-decoder-the-measured-inversion-thesis-and-boundary)
2. [The Coherence Problem](#2-the-coherence-problem)
3. [The Multikernel Architecture](#3-the-multikernel-architecture)
4. [Barrelfish: the Prototype](#4-barrelfish-the-prototype)
5. [Microkernel Versus Multikernel](#5-microkernel-versus-multikernel)
6. [Multikernel Linux: What It Verifiably Is](#6-multikernel-linux-what-it-verifiably-is)
7. [The Decomposition Question](#7-the-decomposition-question)
8. [The Counter-Argument: Linux Paid the Bill](#8-the-counter-argument-linux-paid-the-bill)
9. [Where the Argument Actually Stands](#9-where-the-argument-actually-stands)
10. [The Cost Ledger](#10-the-cost-ledger)
11. [The Analogy, Examined](#11-the-analogy-examined)
12. [The Failure Modes of This Reasoning](#12-the-failure-modes-of-this-reasoning)
13. [Worked Example: Cymbal Bank Asks Whether It Should Care](#13-worked-example-cymbal-bank-asks-whether-it-should-care)
14. [The Claims Audit](#14-the-claims-audit)
15. [What Could Not Be Verified](#15-what-could-not-be-verified)
16. [Glossary, Cross-References and Closing](#16-glossary-cross-references-and-closing)

---

## 1. Overview, Decoder, the Measured Inversion, Thesis and Boundary

### 1.1 Decoder: eleven terms, two registers

The vocabulary in this guide has three provenances and they do not agree. Some words come from the 2009 paper, some from the vendor's documentation, and some from the Linux kernel's own documentation. The same word can mean different things in each, and the differences are where the argument lives. The table defines each term in the register that matters most and then states which sense the bare word carries in the rest of the file.

| Term | In the 2009 paper | In this guide, and at the vendor | Bare word means |
|---|---|---|---|
| **multikernel** | One OS structured as a distributed system of per-core OS nodes that share no memory and communicate by explicit messages; global state is replicated and kept consistent by agreement protocols | The family of designs that answer "what should be shared between cores" by refusing to share kernel state; the 2009 design is one member, the 2026 product is another | The family, not the paper's specific member. When the paper's design is meant, the guide writes "the 2009 design" or "replicate-and-agree" |
| **Multikernel Linux**, **mklinux** | Does not exist | A commercial out-of-tree Linux patchset from Multikernel Technologies, Inc. that runs several independent Linux kernels on one machine by partitioning hardware | The product. It is a proper noun and it is not a synonym for the paper's design |
| **kernel domain** | Does not exist; the paper says "OS node" | One complete Linux kernel plus the cores, memory and devices assigned to it | Vendor sense only |
| **microkernel** | A kernel reduced to the mechanisms that cannot live outside it - address spaces, threads, IPC - with drivers and file systems as unprivileged servers | Same, and the guide keeps Liedtke's functional membership criterion | OS sense throughout. It is a different axis from multikernel (section 5) |
| **message passing** | The only inter-core communication the OS design may rely on; explicit, and the unit of cost | The same idea, but in the product the messages are descriptors in shared rings rather than kernel-to-kernel calls | OS sense |
| **cache coherence** | The hardware protocol that lets the OS keep assuming a single shared memory; the thing the paper expects to become a bottleneck | The same, plus the thing Linux engineers around rather than removes | OS sense |
| **replication** | The default treatment of shared state: every node holds a replica, consistency by agreement, updates split-phase and long-running | Used only for the 2009 design. The product does not replicate kernel state | Paper sense. Applying it to the product is the error section 7 exists to prevent |
| **partition** | Not a multikernel concept; the paper argues against tuning an OS to a particular hardware model, so a fixed split is close to the opposite of its prescription | The product's core mechanism: each resource belongs to exactly one kernel domain at a time | Vendor sense |
| **agreement** | The protocol family that makes replicas consistent; shown in the paper's Figure 1 as running between OS nodes | The cost centre of the 2009 design, and absent from the product because there is nothing to agree about | Paper sense |
| **single system image** | What a conventional OS provides and the multikernel gives up at the OS level while trying to preserve it for applications | The property a bank's operations team actually depends on, and the one that makes the product's fleet-of-kernels model operationally expensive | Conventional OS sense |
| **kexec** | Not discussed | The Linux mechanism the product extends so that a new kernel boots alongside the running one instead of replacing it | Linux sense |

Two consequences follow immediately. First, the word "multikernel" is doing double duty across a seventeen-year gap, and a reader who collapses the two senses will predict the wrong costs: they will look for agreement protocols in a system that has none, and they will miss the fragmentation cost that the system actually pays. Second, six of these terms have a stable referent across all three provenances - microkernel, message passing, coherence, replication, partition, single system image - so the borrowing is not decorative. The instability is concentrated in the one word the guide is named after.

### 1.2 The measured inversion, and a note on how to grep

This repository contains the borrowed argument and none of the source it borrows from. That is not an impression; it is a measurement, run on 2026-12-02 over `/home/ubuntu/research`, case-insensitive, restricted to `*.md`, counting files rather than occurrences:

```
pattern                     files
multikernel                     0
\bBarrelfish\b                  0
\bmicrokernel\b                 1   -> technology/ai_llm/agent_microkernel_guide.md
\bseL4\b|L4 microkernel         1   -> technology/ai_llm/agent_microkernel_guide.md
\bNUMA\b                       10
cache.coheren                   4
\bkernel\b (any sense)         99
```

Read the first four rows together and the inversion is exact. The repository holds a nine-hundred-line guide that argues by analogy with the microkernel literature, and it holds not one file that mentions the multikernel, Barrelfish, or the verified microkernel outside that guide. The borrowing guide is the only place in the library where this literature appears at all. The source material - the 2009 paper, the Barrelfish site, the Liedtke papers, the seL4 proofs - lives on the web, not here. That is why this guide exists as a separate file rather than as a section of the other one: the analogy needed its source supplied, and the source had never been read into the repository.

The last three rows need care, and this is the part that matters methodologically.

**`kernel` is the repository's worst false friend.** Ninety-nine files match `\bkernel\b`, and almost none of them are about OS architecture. They are infrastructure guides that mention the Linux kernel in passing - kernel parameters, kernel modules, eBPF, kernel tuning, kernel versions in a compatibility matrix. A crude count therefore says the repository is saturated with kernel material, when the honest reading is that it is saturated with Linux operations material and contains exactly one file about kernel structure as a design question. **The corrected measurement is the narrow one: one file for the microkernel lineage, zero for the multikernel.** Any future guide in this library that cites a `kernel` count as evidence of coverage should be read with suspicion, including this one if it ever does it.

**The grep itself is a hazard.** During this pass the first measurement loop used `\\b` inside a double-quoted shell string, which passes a literal backslash to the pattern, and printed a false zero for `microkernel` against a file that plainly contains the word. The corrected form is `\b` inside single quotes. The same class of error appears with alternation: `\bseL4\b|L4 microkernel` is a grouped alternation and matches either side, but an escaped `\|` is a literal pipe character and matches nothing, returning a confident zero. Both mistakes produce the same output - a clean, plausible, wrong count - and neither produces an error message. A guide that prints a measurement without printing the pattern is asking to be believed rather than checked, so the patterns are printed above and the numbers can be reproduced in one command.

### 1.3 What the repository does contain

Four things, and the distinction between them is the guide's reason for existing.

- **The borrowed argument.** `technology/ai_llm/agent_microkernel_guide.md`, read 2026-12-02. It argues that the microkernel idea transfers to LLM agents "only in one specific, narrow, and useful way", and it is careful in ways that section 11 credits in detail. It also states plainly that "agent microkernel" is not an established term, and its section 3 concedes that an OS kernel has hardware-enforced privilege and an MMU while an agent runtime has neither. It is not naive about the borrowing. What it does not do - cannot do, at its length and for its subject - is supply the OS literature it borrows from.
- **Adjacent infrastructure material.** Ten files mention NUMA, four mention cache coherence, and the low-latency guides in `technology/` discuss interrupt affinity and jitter as tuning problems. That is the operating engineer's view of the same hardware facts the multikernel paper reasons about architecturally, and the gap between the two views is itself part of the story.
- **Nothing on the multikernel.** Zero files. Not a thin treatment; no treatment.
- **Nothing on Multikernel Linux.** Zero files, as of the measurement date, which is unsurprising for a project whose first public release was in August 2026.

### 1.4 Thesis and boundary

The thesis, stated once and defended for fifteen sections:

> The multikernel is a claim about what should be shared between cores, not a claim about speed; and the interesting fact about Multikernel Linux is that it answers that question differently from the paper it takes its name from.

Both halves are load-bearing. The first half is a correction aimed at the way the word is usually used. "Multikernel" sounds like a performance technique, and the 2009 paper does make a performance argument, but the argument is conditional: it says that if the machine increasingly resembles a network, then an OS structured as a network will adapt better than one that is not. That is a claim about the shape of future hardware and the cost of adapting software to it, not a benchmark result that transfers to your server. The second half is the guide's own observation, and it is the one a reader can disagree with most productively: the product and the paper share a name, a slogan and a founder's intuition about isolation, and share almost no mechanism.

The boundary is as important as the thesis. This guide claims:

- that the 2009 design replicates OS state and pays for agreement, and that this is visible in the paper's own text;
- that Multikernel Linux partitions hardware and therefore has no replicated kernel state to agree about, and that this is visible in the vendor's own documentation;
- that these are two different answers to one question, and that a third answer - Linux's own - is the one with the deployment record;
- that the three answers spend in different currencies, so "which is cheaper" is not a well-formed question without a workload.

This guide does not claim:

- that Multikernel Linux implements, approximates, or descends from Baumann's design. The vendor explicitly says it does not (section 6.6);
- that multikernels are faster than Linux, or will replace it, or should;
- that Multikernel Linux is merged, merging, shipping in distributions, or on a timeline to any of those. It is an out-of-tree vendor patchset with no mainline path (section 6.5);
- that any performance figure from either source is evidence about anything. There are no figures in this file, by design (section 12.4 explains why that is a rule and not a stylistic preference);
- that the absence of a peer-reviewed evaluation of the product proves anything about its quality. It is a fact about the public record, recorded in section 15, not a verdict.

### 1.5 How to read this guide

Three reading paths, depending on what you came for. If you want the argument, read 1.4, then 3, then 8, then 9. If you want to know whether the thing is real, read 6, then 15. If you have been handed a vendor deck and need to answer it in a meeting, read 7, then 10, then 13.

One stylistic note. The guide uses "the 2009 design", "replicate-and-agree", "the paper's design" and "Barrelfish's model" interchangeably for the same thing, and reserves "Multikernel Linux", "mklinux" and "the product" for the vendor's system. That is deliberate and it is the only defence against the equivocation the whole file is about.

---

## 2. The Coherence Problem

### 2.1 What coherence buys, and what it costs

Every multicore machine you have ever programmed lies to you, and the lie is called cache coherence. Each core has private caches. When two cores read the same memory location, each gets a copy, and the copies live in different caches. Without intervention, a write by one core would be invisible to the other, and a program that used a shared counter or a lock would be wrong in ways that are nearly impossible to debug. Coherence is the hardware mechanism that prevents this: it keeps the caches consistent by tracking which core owns which cache line and moving or invalidating lines when ownership changes. The result is that software can keep assuming a single shared memory even though the physical machine is a set of private caches connected by a network.

The cost is paid on every transition of ownership. A cache line that is written by one core and then read by another must move between caches. A line written by many cores in turn must move repeatedly. The protocol that arranges these moves is a distributed algorithm running in hardware, with a fixed latency budget and no ability to batch across unrelated operations. It is, in the precise sense the 2009 paper uses, a message-passing system that the hardware runs on the programmer's behalf and does not show them.

The paper states this plainly in section 2.3, "The interconnect matters", and the passage is worth quoting because it is the factual foundation of everything after it: message-passing hardware "has replaced the single shared interconnect for scalability reasons", so "hardware thus resembles a message-passing network"; while "the cache-coherence protocol between CPUs ensures that the OS can continue to safely assume a single shared memory", "networking problems like routing and congestion are well-known concerns on large-scale multiprocessors, and are now issues in commodity intra-machine interconnects". The authors add that future hardware "will comprise fewer chips but exhibit network effects inside the chip, such as with ring and mesh networks". ✅ (Baumann et al., SOSP 2009, section 2.3, read 2026-12-02.)

That paragraph is the whole argument in miniature. The machine is a network. Coherence is the layer that hides the network from software. Hiding it costs money, and the cost is proportional to how much sharing the software does. The multikernel's proposal is to stop hiding it - from the OS, not from applications.

### 2.2 The protocol is a distributed algorithm in hardware

It helps to say what coherence protocols actually do, because the multikernel argument is unintelligible without it. A snooping protocol has every cache watch every transaction on a shared bus, which works while the bus is shared and stops working when it is not. A directory protocol keeps a record of which caches hold which lines and sends targeted messages instead of broadcasting, which scales further but adds a lookup and a hop to every miss. Both are agreement protocols. Both have a state machine per line. Both degrade when many cores touch the same line, because the line becomes a serialization point: every writer must acquire it, every reader must be told when it changes, and the protocol's messages queue behind each other.

This is why the cost curve has the shape it has. A single core updating a private location pays nothing for coherence, because no other cache holds the line. Two cores updating the same line pay a transfer per alternation. Many cores updating the same line pay a transfer per alternation per core, and the line is never still. The cost grows with the number of sharers and with the number of distinct lines being written, and it is paid in stalls: the core that wants the line waits for the protocol, and while it waits it does no useful work. That last point is the one engineers feel, because a stalled core is not a slow core, it is an idle one.

### 2.3 The experiment, described without numbers

The 2009 paper's section 2.4, "Messages cost less than shared memory", contains the empirical core of the argument, and it is a comparison of two ways to update the same data structure. The guide describes its shape and deliberately omits its figures, for reasons section 12.4 gives.

In the shared-memory case, threads pinned to each core directly update the same small set of memory locations, without locking, and the coherence mechanism migrates the data between caches as required. The authors report that the cost per operation grows approximately linearly with both the number of threads and the number of modified cache lines. Their explanation is that the extra time is spent with the core stalled on cache misses, unable to do useful work while it waits.

In the message-passing case, client threads issue a lightweight remote procedure call, assumed to fit in a single cache line, to one server process that performs the update on their behalf. Here the cost varies little with the number of modified lines, because the lines stay in the server's local cache; what grows is the elapsed time per operation, because each request queues at the server in proportion to the number of clients. The authors also measure the server-side cost separately and note that it is largely independent of the number of threads, and that the single server's cache efficiency lets it perform more updates per second than all the shared-memory threads combined.

The shape of the result is a crossover. With one modified line the shared-memory path is cheaper, because a message costs a send and a receive and shared memory costs a transfer. As the number of modified lines rises, the shared-memory cost climbs and the message cost does not, and past a small number of lines the message path wins. The authors' conclusion is not that messages are always cheaper. It is that the shared-memory advantage is a function of how little you share, and that this function turns against you as sharing grows. They also note that an asynchronous or pipelined RPC removes the client's stall entirely, which changes the comparison from latency to throughput and favours messages further.

That is a much narrower claim than "message passing is faster", and it is the claim the rest of the paper builds on. The guide's summary of it: **the coherence penalty is proportional to sharing, so an OS that shares less pays less - provided it can afford the messages.**

### 2.4 Coherence is not a panacea, and the authors say so

Section 2.5 of the paper is titled "Cache coherence is not a panacea", and its argument is a forecast rather than a measurement. The authors write that as the number of cores and the complexity of the interconnect grow, "hardware cache-coherence protocols will become increasingly expensive", and that "it is a distinct possibility that future operating systems will have to handle non-coherent memory, or will be able to realize substantial performance gains by bypassing the cache-coherence protocol". They support this with three observations: programmable peripherals such as NICs and GPUs already do not maintain coherence with CPUs; several multicore processors had already demonstrated non-coherent shared memory; and other researchers had argued that the overhead of coherence restricts the ability to scale to large core counts. ✅ (Same paper, section 2.5, read 2026-12-02.)

Two things need saying about this. First, it is a forecast, and the paper is honest that it is one - the language is "distinct possibility", not "will". Second, the forecast has an unusual property: it is about hardware, and hardware is the part of the stack that has historically refused to cooperate with forecasts. The commodity server of the 2020s did not arrive non-coherent; it arrived with more elaborate coherence, more cache levels, and a directory protocol that pushed the cost down and out. Section 8 argues that this is the single most important fact in the whole dispute, and section 9 scores how much of the forecast came true.

### 2.5 The consideration that keeps this honest

There is a counter-consideration that the paper itself raises in section 2.6, and it deserves to be stated before the multikernel is presented, because it is the strongest thing that can be said against the multikernel's premise.

Coherence is expensive, but it is also the reason a general-purpose OS can exist. A kernel is, among other things, a set of data structures that many cores must read and write: the scheduler's run queues, the page allocator's free lists, the file system's inode cache, the network stack's socket tables. Coherence lets all of those be ordinary memory accesses with locks, which is to say it lets them be programmed by ordinary humans using ordinary techniques. Remove it and every one of those structures becomes a distributed protocol with its own failure modes, its own message formats, and its own debugging story. The paper acknowledges the concern - it devotes section 2.6 to "messages are getting easier" - and its answer is that shared data's convenience is "somewhat superficial" because shared data structures have correctness and performance pitfalls of their own, and that OS developers are already accustomed to thinking in state machines and message handlers.

That answer is not wrong, but it is an argument about which difficulty is more tractable, not an argument that one is absent. A reader should hold both: coherence is a lie, and the lie is load-bearing. The multikernel's bet is that the lie can be replaced by an honest protocol at acceptable cost. Linux's bet, seventeen years later, is that the lie can be kept and the sharing reduced until the lie is cheap. Section 8 is Linux's side of that bet, and it is the strongest section in this file after section 3.

---

## 3. The Multikernel Architecture

### 3.1 Three principles, verbatim

The paper states its design principles in section 1, in one sentence, and they are short enough to quote exactly: "We identify three design principles: (1) make all inter-core communication explicit, (2) make OS structure hardware-neutral, and (3) view state as replicated instead of shared." ✅ (Baumann et al., SOSP 2009, section 1, read 2026-12-02.)

Section 3 expands each. The first principle has a corollary the authors state outright: "no memory is shared between the code running on each core, except for that used for messaging channels". It does not forbid applications from sharing memory; it forbids the OS design from relying on it. The second principle separates the OS's structure from the hardware's details, so that the same OS structure can run on machines with different interconnects, different cache hierarchies, and different instruction sets - the paper's motivating observation being that cores are becoming heterogeneous within a single machine, not just across machines. The third principle is the one that carries the cost, and it gets its own treatment below.

The model that results is drawn in the paper's Figure 1: a set of OS nodes, one per core or per group of cores, each with its own state replica, connected by an interconnect, with "agreement algorithms" drawn as the thing that runs between the replicas. Applications sit above the nodes and may share memory with each other; the OS nodes do not. The figure is worth dwelling on because it is the clearest statement of what the design actually is: not a small kernel, not a fast kernel, but a kernel that has been turned inside out into a distributed system whose nodes happen to sit on the same die.

### 3.2 The inversion: replication is the interface, sharing is the optimization

Here is the sentence that makes the design radical, from section 3.3, verbatim: "any potentially shared state in a multikernel is accessed and updated as if it were a local replica." And two sentences later: "In general, the state is replicated as much as is useful, and consistency is maintained by exchanging messages. Depending on the consistency semantics required, updates can therefore be long-running operations to coordinate replicas, and so are exposed in the API as non-blocking and split-phase." ✅ (Same paper, section 3.3, read 2026-12-02.)

Read that against a conventional kernel and the inversion is visible. A conventional kernel treats shared state as the default and replication as an optimization: the scheduler's run queue is one data structure with a lock, and if contention becomes a problem, someone adds per-CPU run queues as a performance fix. The multikernel treats replication as the default and sharing as the optimization. The paper says so explicitly, describing an optimization it does not pursue: privately sharing a replica among closely coupled cores, protected by a shared-memory lock, so that "we can introduce (limited) sharing behind the interface as an optimization of replication". ✅

That is a complete reversal of the direction of engineering effort, and it has consequences that are easy to miss:

- **Every shared update becomes a protocol.** Not a lock acquisition, which is a protocol too but a short one with a fixed shape, but a multi-message exchange whose length depends on the consistency semantics required. The API has to expose this, which is why updates are non-blocking and split-phase: the caller cannot wait for a consensus round on every call, so the interface returns before the update is complete and the caller is told later.
- **The invariants get weaker.** A conventional kernel can promise that a global counter is exactly right at all times, because it is one memory location under one lock. A multikernel can promise that the counter converges, or that it is within some bound, or that it is exact after a barrier - but not that it is exact on every read, because the read is served from a local replica that may be stale. Every one of those weaker promises has to be reasoned about at every use site.
- **There is no cheap global lock and no cheap global counter.** This sounds like a minor loss until you try to build admission control, rate limiting, or a global epoch on top of it. The paper's own answer is to design around the need, which is correct and also an admission that some designs are now impossible.
- **Failure modes become distributed-systems failure modes.** A node can be slow, a message can be lost or delayed, a replica can be partitioned from the agreement protocol. Inside one machine, these are not supposed to happen, and the fact that they can is exactly the point: the design treats the interconnect as unreliable because at scale it behaves that way.

The paper's own framing of the trade is that this buys scalability, heterogeneity support, modularity, and the ability to reuse algorithms developed for distributed systems. It is a fair list. What it does not buy is simplicity, and the guide's claim - the one a reader should test - is this: **the multikernel does not remove the coherence problem; it relocates it from hardware into software, where it is more expensive per operation but visible, tunable, and expressible in a language that has forty years of distributed-systems theory behind it.** Whether that relocation is a good trade depends entirely on whether the software cost is lower than the hardware cost it replaces, and that is an empirical question the 2009 paper answers for one prototype on one machine.

### 3.3 What the model does to the OS's own structure

The paper's section 3.2 argues that OS structure should be hardware-neutral, and the argument has a consequence that is easy to skip: the OS stops being one program and becomes a set of programs with an interface between them. Each OS node runs the same code, but the code is parameterised by the hardware it runs on, and the interface between nodes is explicit messages rather than function calls into shared structures.

This is what makes heterogeneity tractable. If one core is a general-purpose x86 core, another is a smaller core with a different power profile, and a third is a GPU or an FPGA, a single kernel image that assumes homogeneity cannot schedule across them without special cases. A multikernel can give each its own node, with its own architecture-specific code, and let the agreement protocol handle the fact that they do not share a cache hierarchy. The paper's motivating hardware section is largely about this: cores are becoming diverse within a machine, and an OS that assumes they are the same will accumulate special cases until it is unmaintainable.

The price is that the OS loses the ability to make global decisions cheaply. A scheduler that can see every run queue can balance load with a single pass over shared structures. A scheduler that sees only its own node's replica must either ask other nodes (messages, latency, partial information) or act on stale data (approximation, oscillation). The paper accepts this and argues that distributed scheduling is a solved-enough problem. A reader who has operated a large Linux machine may doubt that, and the doubt is legitimate: Linux's scheduler is a global-ish algorithm precisely because global information is cheap when you have coherent shared memory.

### 3.4 The premise the model depends on

Everything above rests on one premise, and the paper states it in its motivation rather than its design section: **the machine increasingly resembles a network, and the resemblance will deepen.** If that premise is true, the multikernel is a design that matches the hardware. If it is false - if commodity machines keep providing cheap, broad coherence and the network-like effects stay at the edges - then the multikernel is a design that pays a software cost for a hardware problem that did not arrive.

Section 2.3 of the paper is the evidence for the premise, and it is good evidence of a specific kind: interconnects did become message-passing networks, routing and congestion did become intra-machine concerns, and future chips were expected to exhibit ring and mesh topologies. What the premise does not establish is the rate. A machine can be network-like in its interconnect and still provide coherence cheap enough that software never needs to know, which is more or less what happened in the commodity server market. The multikernel's premise was directionally right and quantitatively optimistic, and section 9 argues that this is the correct verdict rather than either "right" or "wrong".

### 3.5 The claim this section asks you to disagree with

Stated as a proposition, so that it can be attacked:

> A general-purpose OS should be structured as a distributed system because the hardware it runs on is one.

The 2009 paper asserts this, and the assertion is stronger than its evidence. The evidence supports a weaker claim: a general-purpose OS should not assume that sharing is free, and should be able to reduce sharing where it is expensive. Those are different claims. The first is an architectural prescription; the second is an engineering discipline. Linux adopted the second and declined the first, and section 8 argues that this was not a failure of imagination but a correct reading of the cost.

---

## 4. Barrelfish: the Prototype

### 4.1 What the site says

The Barrelfish project site is the primary source for what became of the design, and it is unusually candid. Read on 2026-12-02, it opens with a single sentence: "The Barrelfish project is no longer active." ✅ (barrelfish.org, read 2026-12-02.) It then describes Barrelfish as "a new research operating system being built from scratch and released by ETH Zurich in Switzerland, originally in collaboration with Microsoft Research and now partly supported by HP Enterprise Labs, Huawei, Cisco, Oracle, and VMware", exploring "how to structure an OS for future multi- and many-core systems". ✅ The same page announces the last release, dated 2020.03.23, with the git tag `release2020-03-23`. ✅

Those four facts - inactive, ETH Zurich, a list of industrial sponsors, a final release in 2020 - are the entire public life story of the strongest implementation of the multikernel idea, and they are worth reading without embellishment. A research OS, built from scratch, sponsored by a sequence of companies that found the question interesting, released for the last time six years before this guide was written, and now formally closed.

### 4.2 What Barrelfish actually demonstrated

The paper's contributions list is precise about what the prototype was for: to "explore the implications of applying the model to a concrete OS implementation", and to show "through measurement that Barrelfish satisfies our goals of scalability and adaptability to hardware characteristics, while providing competitive performance on contemporary hardware". ✅ (Baumann et al., section 1, read 2026-12-02.)

That is exactly what a prototype is for, and by that standard Barrelfish succeeded. It showed that the model boots: that you can build an OS as a set of per-core nodes with a message fabric, that you can keep replicated state consistent with agreement protocols, that you can run real workloads on it, and that the whole thing can be made to work on heterogeneous hardware. None of that was obvious in 2009, and the fact that it worked at all is the strongest evidence the multikernel idea has.

The paper's own evaluation claim deserves to be quoted exactly, because it is a claim and the guide treats it as one: "An evaluation of our prototype on multicore systems shows that, even on present-day machines, the performance of a multikernel is comparable with a conventional OS, and can scale better to support future hardware." ✅ (Abstract, read 2026-12-02.) Note the structure: comparable on present machines, better on future ones. The first half is a measurement on 2009 hardware; the second half is a forecast. The guide does not repeat the measurement's numbers, and it does not treat the forecast as a result.

### 4.3 What it did not do

Four things, stated plainly because the honest reading of a prototype includes its limits.

- **It did not become a product.** No commercial OS descends from Barrelfish. The sponsors funded research, not a product line.
- **It did not displace anything.** No deployed system migrated to it. It was never in a position to, and it is not a criticism of the work that it did not.
- **It did not produce a shipping descendant.** The ideas travelled - replicated state, hardware-neutral structure, explicit communication - into papers and into the vocabulary of the field, but not into an operating system anyone runs.
- **It did not settle the economics.** A prototype can show that a design works. It cannot show that the design is cheaper than the alternative at scale, in production, with a support organisation, because it does not have those things.

The guide's summary: **Barrelfish is the strongest evidence for the multikernel's feasibility and the weakest evidence for its economics.** Those are different questions and the literature routinely conflates them.

### 4.4 The evaluation claim, held at arm's length

There is a temptation, when a paper reports that its prototype is "comparable" to a conventional OS, to read that as "the overhead is negligible". The word does not support that reading. Comparable means in the same range on the benchmarks the authors chose, on the hardware they had, against the conventional OS they compared with. It does not mean comparable on every workload, and it certainly does not mean comparable after more than fifteen years of optimisation on the conventional side and none on the prototype's.

The honest way to hold the claim is this: the 2009 paper shows that a multikernel can be built and can perform in the same league as a conventional OS on contemporary hardware, while being structured to adapt better to hardware the authors expected. That is a real result and it is the reason the paper won a SIGOPS Hall of Fame award in 2020, which the Microsoft Research page for the paper records. ✅ (MSR publication page, read 2026-12-02.) It is not a result about 2026 servers, and no one should cite it as one.

### 4.5 The lesson about prototypes

The Barrelfish story contains a general lesson that section 12 turns into a failure mode. A prototype's success criterion is demonstration, and demonstration is achieved when the thing runs and the measurements are in the expected range. A product's success criterion is economics, and economics is achieved when someone chooses the thing over the alternative with their own money. These criteria can diverge completely, and when they do, the prototype's success says nothing about the product's prospects.

This cuts both ways, and the guide tries to be even-handed about it. The fact that Barrelfish did not become a product is not evidence that the multikernel is a bad design; plenty of good designs have no product. The fact that Barrelfish worked is not evidence that the multikernel is a good design for a bank's authorization service; plenty of working prototypes have no economic case. The only way to settle it is to look at what a production attempt actually does, which is sections 6 and 7, and at what the alternative actually costs, which is section 8.

---

## 5. Microkernel Versus Multikernel

### 5.1 Liedtke's definition, and the criterion that goes with it

The microkernel argument is older than the multikernel by more than a decade, and it asks a different question. Liedtke's 1995 paper, "On Micro-Kernel Construction", states the definition the field still uses: "Traditionally, the word kernel is used to denote the part of the operating system that is mandatory and common to all other software. The basic idea of the micro-kernel approach is to minimize this part, i.e. to implement outside the kernel whatever possible." ✅ (Liedtke, 15th ACM SOSP, December 1995, section 1, full text read 2026-12-02 at the ACM Digital Library.)

Two paragraphs later comes the criterion, and it is the most useful sentence in the literature because it is a test rather than a slogan: "The determining criterion used is functionality, not performance. More precisely, a concept is tolerated inside the micro-kernel only if moving it outside the kernel, i.e. permitting competing implementations, would prevent the implementation of the system's required functionality." ✅ (Same paper, section 2.)

Note what the criterion is not. It is not a line count. It is not a complexity budget. It is not a list of subsystems that are allowed in. It is a counterfactual: move the concept out, allow a competitor, and see whether something the system must do becomes impossible. That is why "microkernel" cannot be defined by size, and why any argument that says "this kernel is small, therefore it is a microkernel" has skipped the actual test.

Liedtke also states the assumption the whole argument rests on, in the same section, immediately before the requirements: "We assume that the target system has to support interactive and/or not completely trustworthy applications, i.e. it has to deal with protection. We further assume that the hardware implements page-based virtual memory." ✅ Protection hardware and an MMU. Without them the microkernel is a coding convention, because there is no mechanism that makes a boundary real.

And he records the retreat, which matters for section 9: "In some cases, the micro-kernel interface has been weakened and special servers have been re-integrated into the kernel to regain efficiency." ✅ That is the Mach-era story told from the other side, and it is the first evidence that a decomposition which costs more than it buys gets partially undone.

### 5.2 Two different axes, and why the words get confused

A microkernel and a multikernel are both decomposition arguments, which is why they get treated as members of one family. They are not. They decompose different things along different axes, and the questions they ask are not translations of each other.

| | Microkernel | Multikernel |
|---|---|---|
| **Question asked** | What must be privileged? | What must be shared? |
| **Unit of decomposition** | Privileged core versus unprivileged servers | OS node versus OS node, one per core or core group |
| **What is minimized** | The code that runs in privileged mode | The state that is shared between nodes |
| **Boundary enforced by** | Hardware protection and the MMU | The message interface; there is no shared memory to violate |
| **Cost currency** | IPC crossings, mode switches | Messages, agreement rounds, replica memory |
| **Typical failure** | Death by indirection; servers reabsorbed into the kernel | Distributed-systems complexity inside one box; weak invariants |
| **What it assumes about hardware** | Protection hardware and page-based virtual memory | That the machine is network-like and will become more so |

The axes are orthogonal in principle. A monolithic kernel can be partitioned across cores without being a microkernel, and a microkernel can run entirely on one core without being a multikernel. Barrelfish happens to sit at the intersection - a multikernel whose nodes are small - but the intersection is a design choice, not a definitional requirement.

The confusion has a cost, and it is not merely terminological. A team that believes microkernel and multikernel are the same family will evaluate a multikernel proposal by asking microkernel questions: how big is the privileged core, how many IPC crossings per operation, how well do the servers isolate. Those questions have answers, and the answers can be good, while the multikernel's actual costs - agreement latency, replica divergence, loss of global invariants - go unexamined. The reverse error is equally common: a team that has read the multikernel paper will ask about replication when evaluating a microkernel, and conclude that a system with one kernel and many servers has failed to replicate its state, when replication was never its problem.

### 5.3 seL4, and what a proof actually covers

The microkernel lineage's strongest empirical claim is seL4, and it is worth stating precisely because it is routinely over-read in exactly the way this guide warns about elsewhere. The project's verification page, read 2026-12-02, describes "machine-checked mathematical proofs from high-level specifications to binary code, for strong properties ranging from functional correctness to absence of information leakage", and states that seL4's uniqueness "lies in the formal mathematical proof that it behaves precisely as specified and enforces strong security boundaries for applications". ✅ (sel4.systems/Verification/, read 2026-12-02.)

Then the page does something unusual and admirable: it lists what the proofs assume. "What the seL4 proofs assume: assembly code, boot code, machine interface, hardware, and DMA. This is where manual validation and scrutiny can focus on." ✅ (Same page.)

That is the most transferable fact in the whole microkernel literature, and it is not really about seL4. It is that **verification is always relative to an assumed base, and the base is where the argument is actually won or lost.** A proof that stops at the machine interface has proved a property of software given a hardware behaviour it did not prove. That is not a weakness of seL4; it is the structure of every verification claim ever made. But it means a reader who hears "verified kernel" and concludes "no assumptions" has misunderstood what was verified.

The multikernel has the same structure, one level up. Its argument assumes a hardware trajectory - coherence getting relatively more expensive, machines becoming more network-like - and it does not prove that trajectory, it forecasts it. The design is correct relative to the forecast in the same way seL4's proofs are correct relative to the machine interface. Section 9 is where the forecast gets scored.

### 5.4 Why the category error is expensive

The reason to insist on the distinction is that the two arguments have opposite vulnerabilities, and a reader who merges them will misjudge both.

The microkernel's vulnerability is performance on the crossing. That is a measurable, bounded, engineering problem, and the field solved most of it: Liedtke's 1993 paper is a demonstration that the crossing can be made fast by design, and the follow-on literature is largely about making it faster still. A microkernel argument can therefore be settled with a benchmark, which is precisely why microkernel advocates kept producing benchmarks and why the argument eventually became boring - boring in the good sense, in that the numbers stopped being surprising.

The multikernel's vulnerability is different. It is not that any single operation is slow; it is that the system as a whole has weaker invariants, more failure modes, and a debugging story that requires distributed-systems expertise. None of that shows up in a microbenchmark. It shows up in the third production incident, when a replica is stale in a way nobody predicted and the tooling cannot show you the agreement state. That is why the multikernel debate cannot be settled the way the microkernel debate was, and why the 2009 paper's evaluation - which is a benchmark - is necessary but not sufficient evidence.

### 5.5 The claim this section asks you to disagree with

> Microkernel and multikernel are orthogonal axes, and treating the words as synonyms is the most consequential category error in this literature, because it causes each design to be evaluated by the other's tests.

A reader who thinks the two are the same family will find this overstated, and the disagreement is worth having, because the test is concrete: name the failure mode you would look for first. If it is IPC overhead, you are thinking about microkernels. If it is replica divergence, you are thinking about multikernels. If you cannot say, you have not yet decided which argument you are in.

---

## 6. Multikernel Linux: What It Verifiably Is

### 6.1 The company

Multikernel Linux is not an academic project with a thin paper trail. It is a small commercial vendor's product line, and the guide states that first because the brief behind this file assumed otherwise and the correction changes how everything should be read.

The company is Multikernel Technologies, Inc., in San Jose, California. Its About page, read 2026-12-02, describes the business as building "the multikernel architecture for Linux: independent kernels running side by side on one machine, for better performance, isolation, and reliability". ✅ It names Cong Wang as Founder and CEO and describes him as "a Linux kernel developer with 16 years of experience and maintainer of the networking traffic control subsystem since 2017", with "over 1000 commits to the Linux kernel", who "prior to founding Multikernel Technologies, led a software engineering team at ByteDance". ✅ (multikernel.io/about.html, read 2026-12-02.)

That biography matters for one reason and it is not credentialism. A maintainer of a Linux subsystem who has spent sixteen years inside the kernel is someone who knows what the kernel's own mechanisms can be made to do, and the product's mechanism - which is assembled almost entirely from hotplug, kexec, device trees and shared memory - reads like the work of someone who decided to solve the problem with parts Linux already has rather than by rewriting the kernel. That is an architectural choice with consequences, and section 7 is about those consequences.

The company sells three products on the same kernel tree: Private Cloud, for consolidating workloads on bare metal without a hypervisor; Sandbox, for running AI agents each in its own kernel; and LiveUpdate, for patching a running kernel without taking the system down. ✅ (Vendor site navigation and product pages, read 2026-12-02; the same three are described in itsfoss.com/news/multikernel-public-release/, 27 August 2026.) The Sandbox product is the one that matters most for the argument, because it is the vendor's own statement that the target workload is untrusted code execution rather than throughput, and section 13.4 returns to it.

### 6.2 The code

The source is `github.com/multikernel/linux`, described on the repository as "Linux kernel with Multikernel support". Facts as read on 2026-12-02: the default branch is `master`; the repository has 226 stars, 21 forks and 9 watchers; the tree is a full Linux source tree; and the only file at the top level that is not part of a stock Linux tree is `localversion-mk`. ✅ (GitHub repository page, read 2026-12-02.)

The README is, as the fact pack puts it, essentially the stock Linux README. That is a small detail with a large implication: the project has not written a front door for itself in its own source tree. The documentation lives on the vendor's website, not in the repository. For a reader trying to establish what the code does, that means the repository establishes provenance and the website establishes mechanism, and neither establishes evaluation.

The patchset is out-of-tree. It is not in mainline Linux, and the guide says "out-of-tree" rather than "not yet merged" because the second phrase implies a queue that the project is in, and there is no evidence it is in one.

### 6.3 The mechanism, in five steps

The vendor's "How It Works" page describes the lifecycle in five steps, and the description is specific enough to be checkable against Linux's own documentation, which is why the guide reproduces it rather than paraphrasing it into a diagram.

1. **Boot Linux as usual.** The machine boots a standard Linux kernel with the Multikernel patches. Firmware, bootloader and drivers are unchanged. This first kernel starts out owning the whole machine.
2. **Carve out resources.** Cores, a block of memory, and optionally devices are taken offline from the running kernel using standard CPU, memory and device hotplug, and set aside. The running kernel then writes a device tree describing exactly that hardware and nothing else.
3. **Spawn a new kernel.** Linux's kexec mechanism, "extended to boot alongside the running kernel rather than replace it", starts a fresh kernel with that device tree. The new kernel discovers only the cores, memory and devices it was handed, so it cannot touch anyone else's.
4. **Talk through shared memory.** Kernels never call into each other. They exchange data through a region mapped by both sides.
5. **Run, rebalance, retire.** Moving a core, a memory block or a device between kernels is a hotplug remove on one side and a hotplug add on the other. A kernel that is no longer needed is torn down and its resources return to the pool.

✅ (multikernel.io/how-it-works.html, read 2026-12-02.)

The shared region is DAXFS, which the technology page describes as "a filesystem built on shared memory with lock-free CAS-based coordination", used for message queues, container root filesystems, and data the kernels want to exchange without copying. ✅ (multikernel.io/technology.html, read 2026-12-02.)

Every one of those mechanisms is a documented Linux facility. CPU and memory hotplug exist. Device hotplug exists. kexec exists. Device trees exist, on the architectures that use them. DAX - direct access to persistent memory as a byte-addressable region - exists. The novelty is not any single mechanism; it is the composition, and in particular the extension of kexec from "replace this kernel" to "boot a second kernel alongside this one on a subset of the hardware". That is a real piece of engineering and it is the load-bearing one: everything else in the design depends on a second kernel being able to come up on hardware that the first kernel has deliberately released.

### 6.4 The split-kernel configuration, which is what the products actually ship

The general model does not care what each kernel does. The configuration the vendor's products are built on does, and it is the one that makes the architecture legible as a performance design.

The page describes it plainly: give all the physical devices to a single kernel, the device-kernel, and give none to the others, the app-kernels. The device-kernel "runs every driver and takes every interrupt". Each app-kernel "sees a virtual NIC and virtual disk whose queues live in shared memory, so packets and blocks stay in place and only descriptors cross the boundary". ✅ (multikernel.io/how-it-works.html, read 2026-12-02.) The technology page adds that the device-kernel gives each app-kernel its own descriptor rings in shared memory, that "packet frames stay in place, only descriptors cross kernels", and that there is "no software switch, no SR-IOV". ✅

The performance argument for this configuration is about interrupt attribution, and it is a real argument that has nothing to do with the 2009 paper. In a conventional kernel, device interrupts and the softirq work they trigger can land on any core, including a core running a latency-sensitive application; the kernel provides affinity controls and threaded interrupt handlers to push that work away, but within one kernel the bottom-half machinery can always reach an application core. In the split-kernel configuration, the app-kernel has no physical device drivers and takes no device interrupts, so the interference is structurally absent rather than tuned away. That is a genuine architectural difference from `isolcpus` and IRQ affinity, and it is the strongest thing the product has to say for itself.

It is also a completely different argument from the one the 2009 paper makes. The paper's argument is about the cost of shared kernel state. The product's argument is about the cost of shared cores between device processing and application processing. Both are arguments about sharing. They share almost nothing else.

### 6.5 The release record, and the mainline question

The first public release was mklinux v7.0-mk2, covered by Phoronix in late August 2026 and by It's FOSS on 27 August 2026. It's FOSS describes it as "the first public release of the multikernel Linux tree it's been building since last year", a "direct fork of the Linux kernel with a bunch of patches added", which at that point supported x86_64 only. ✅ (itsfoss.com/news/multikernel-public-release/, 27 August 2026, read 2026-12-02.) PC Perspective's coverage of 31 August 2026 confirms the x86_64 limitation and notes that "Multikernel Technologies says the architecture-specific code is already modular enough for other ports to follow later". ✅ (pcper.com, 31 August 2026, read 2026-12-02.)

The second release, mklinux 7.0-mk5, was covered by Phoronix on 18 November 2026. It is "based atop the upstream Linux 7.0 kernel", and the headline change is that "the patches have been extended to work on 64-bit ARM (ARM64 / AArch64)", where "up to now Multikernel just worked on x86_64 hardware". The same article records improvements "around device losses and DMA confinement, VT-d integration work, chained takeovers, and other improvements". ✅ (phoronix.com, 18 November 2026, read 2026-12-02.)

On mainline: the patches are out-of-tree, and no merge into mainline Linux exists. The public record contains no timeline for one. This is a hard fact about status and the guide states it without hedging, because the most common way to overclaim this project is to imply that it is on a path into the kernel that everyone will soon be running.

### 6.6 The disclaimer, which is the most important sentence in the file

The vendor's FAQ answers "What is multikernel?" with a paragraph that begins by citing the 2009 paper and then separates itself from it. The sentence is worth quoting in full, because it settles the central question of this guide and it settles it against the more flattering reading:

> "Unlike the original academic definition which treats machines as distributed systems with message-passing cores, our implementation focuses on practical kernel isolation and performance optimization."

✅ (multikernel.io/faq.html, read 2026-12-02.)

The vendor is telling you, in its own documentation, that it is not implementing the 2009 design. It links to the paper, describes what the paper does, and then says its implementation does something else. That is unusually direct, and it should end any argument about whether Multikernel Linux is a multikernel in Baumann's sense. It is not, by the vendor's own account.

What remains interesting - and this is the guide's central observation - is *why* the vendor's design does not need the paper's machinery, and what it pays instead. That is section 7.

### 6.7 The publication record

There is no peer-reviewed paper by this project. Not a thin one, not a workshop paper, not a preprint: none that this pass could find. The public record consists of vendor documentation and an FAQ, release announcements on the kernel mailing list, benchmark blog posts on the vendor's site, the GitHub repository, and technology-press coverage from Phoronix, It's FOSS, PC Perspective and aggregators such as daily.dev.

This is a different kind of thin record than "a few papers". A project with a few papers has been examined by reviewers who do not work for the vendor. A project with no papers has been examined by journalists, who are competent at reporting what the vendor says and are not in a position to audit a kernel patchset. The guide draws no conclusion about quality from this. It does conclude something about evidence: every performance claim in the public record is either the vendor's own measurement or a journalist repeating it, and section 12.4 explains why that makes the numbers unusable in an architecture argument even if they are accurate.

### 6.8 What is verifiable, stated as a list

To keep the rest of the guide honest, here is exactly what this pass established and what it did not.

Verified at the vendor's own documentation, the repository, or dated press coverage: the company and its founder; the repository and its description; the two releases and their dates; the x86_64-then-ARM64 platform progression; the five-step mechanism; the split-kernel configuration; the DAXFS shared-memory region; the products; the absence of a mainline merge; and the FAQ's own disclaimer.

Not established: whether any independent party has evaluated the patchset; the scale of any production deployment; the internal design of DAXFS beyond the vendor's description; the content of the kernel patches themselves, which were not read line by line in this pass; and any performance characteristic whatsoever, which is the subject of section 12.4's rule.

---

## 7. The Decomposition Question

### 7.1 Three answers to one question

The question is: what should be shared between cores? There are three answers in this guide, and putting them side by side is the cleanest way to see what Multikernel Linux actually is.

| | Share-and-cohere | Replicate-and-agree | Partition-and-pass-descriptors |
|---|---|---|---|
| **Exemplar** | Linux, and conventional kernels generally | The 2009 multikernel; Barrelfish | Multikernel Linux's split-kernel configuration |
| **What is shared** | Kernel data structures, in coherent memory, under locks or RCU | Nothing at the lowest level; state is replicated per node | Nothing: each resource belongs to exactly one kernel |
| **How consistency is achieved** | Hardware coherence plus software synchronisation | Agreement protocols between replicas | Not required for kernel state; descriptor rings for I/O |
| **What the design pays for** | Coherence traffic, lock contention, IPIs, TLB shootdown | Messages, agreement rounds, replica memory, weaker invariants | Resource fragmentation, per-kernel overhead, I/O mediation, a fleet to patch |
| **What it preserves** | A single system image and cheap global state | A single OS with per-node structure | Unmodified Linux semantics inside each domain |
| **Scales by** | Making the shared thing rare on the hot path | Replicating and agreeing | Adding domains and moving resources between them |

The third column is the guide's own framing, and it is the observation this file exists to make. **Multikernel Linux is a third answer to the question, not an implementation of the second answer.** It does not replicate kernel state, so it has nothing to agree about; it partitions the hardware so that the question of shared kernel state does not arise. The shared thing that remains - a DAXFS region and the descriptor rings - is not kernel state at all. It is a data channel.

Once the three are laid out, most of the confusion in the public discussion resolves. A reader who expects agreement protocols looks for them, does not find them, and concludes either that the product is not a real multikernel (correct, and the vendor says so) or that the paper's machinery was unnecessary (wrong - it is unnecessary *for this design*, which is a different claim). A reader who expects a conventional kernel looks for locks and coherence traffic between the domains, does not find them either, and concludes that the product has solved the coherence problem (wrong - it has removed the sharing that would create the problem, at the cost of removing the sharing that made the system convenient).

### 7.2 Why partition is not replication, in mechanical terms

The distinction is not philosophical. It shows up in what the system has to do at runtime.

Under replicate-and-agree, an update to a piece of global OS state is a protocol. A node that wants to change the scheduler's notion of which core is idle must send a message to the other nodes holding replicas, wait for enough acknowledgements to satisfy the consistency semantics, and expose the operation as split-phase because it cannot block. The cost is per update, it scales with the number of replicas and the strength of the consistency required, and it is paid forever, on every update, for as long as the system runs.

Under partition-and-pass-descriptors, there is no global OS state to update, because there is no global OS. Each kernel's scheduler sees only its own cores. Each kernel's page allocator owns only its own memory. Each kernel's network stack has its own socket table. The only cross-domain operations are resource movement, which is a hotplug remove on one side and a hotplug add on the other, and I/O, which is a descriptor written into a shared ring. Neither is a consensus protocol. Neither requires agreement about shared state, because neither side holds a replica of anything the other owns.

That is a genuinely different architecture, and its costs are genuinely different. The next section prices them.

### 7.3 The bill the product pays

The partition model's costs are real, and they are not the costs the 2009 paper was worried about. Four of them, stated without numbers because the guide has none and would not trust any it was given.

**Resource fragmentation.** A core belongs to exactly one kernel domain. If one domain needs more parallelism for a burst and another has idle cores, the cores must be moved by hotplug, which is a heavyweight operation relative to waking a thread. Static partitioning can be a special case of dynamic allocation, as the vendor's FAQ argues, but the reverse is not true, and the dynamic case pays a control-plane cost that a single kernel does not have. Memory is worse: a domain's memory is its own, so a domain that is short cannot borrow from a domain that is long without the same hotplug machinery.

**Per-kernel overhead.** Each domain is a complete Linux kernel: its own boot, its own memory footprint for kernel text and data structures, its own per-CPU areas, its own workqueues and timers. On a machine with a handful of large domains this is noise. On a machine with many small domains it is the dominant cost, and it sets a floor on how small a domain can usefully be. The vendor's answer is that modern servers have enough cores to make dedicated allocation practical; that is an argument about a hardware class, and it is a fair one, but it is an argument about scale, not a claim that the overhead is absent.

**I/O mediated through a device-kernel.** The split-kernel configuration buys interrupt isolation at the price of a mediation layer. Every packet and every block in an app-kernel goes through a virtual device whose descriptor rings live in shared memory, and the device-kernel does the actual DMA. That is the same shape as a virtio datapath, minus the hypervisor, and it inherits the same costs: a descriptor round trip per operation, a shared-memory protocol that must be correct under concurrency, and a device-kernel that is now a shared dependency for every app-kernel's I/O. The vendor argues that packets stay in place and only descriptors cross, which is the right design and is exactly what makes virtio fast; it does not make the mediation free.

**A fleet of kernels to patch and attest.** This is the cost that infrastructure teams will feel first and vendor decks mention last. Each domain is a kernel with its own version, configuration and vulnerability exposure. A security patch for a kernel CVE must be applied to every domain, or the fleet runs mixed versions, or the domains are rebuilt. The vendor turns this into a feature - LiveUpdate, which patches a kernel without downtime - and it is a real feature. But a feature that exists because the architecture created the problem is not evidence that the problem is absent.

There is a fifth cost that is harder to price and worth naming: **the loss of cheap global observation.** A single kernel can answer "what is the machine doing" with one set of counters. A fleet of kernels answers it with a federation of counters that must be collected, correlated and reconciled, and the tooling for that is not standard Linux tooling. The vendor's products presumably address it. The public documentation read for this guide does not describe how.

### 7.4 What the name does

The name "Multikernel Linux" is accurate in English and misleading in the literature, and the gap between those two facts is worth analysing rather than deploring.

In English, the product is a multikernel: multiple kernels on one machine. That is exactly what it is, the phrase is descriptive, and a reader with no OS background would understand it immediately and correctly. In the literature, "the multikernel" is a proper noun naming a specific 2009 architecture with three design principles, and the product implements none of the three in the sense the paper means. It does not make inter-core communication explicit as an OS design principle; it partitions so that most inter-core communication does not happen. It is not hardware-neutral in the paper's sense; it is deeply tied to Linux's hotplug, kexec and device-tree mechanisms. And it does not view state as replicated; it views state as owned.

So the word travels because it is descriptively true and technically false at the same time, which is the normal condition of technical vocabulary and not a scandal. The vendor's FAQ is unusually honest about it, and the honest reading is that the company chose a name that describes its product and evokes a research lineage, and then documented the difference. A reader who is surprised by the difference was not reading carefully; a reader who concludes the product is dishonest was reading too harshly.

What the name costs is this: it invites the product to be evaluated against the paper's claims. Someone who has read the paper will ask about agreement protocols and replica consistency, and the product has no answer because it has no replicas. Someone who has not read the paper will assume the name means "many kernels, therefore faster", which is not a claim the architecture supports in general. Both readers are misled by the same word in opposite directions, and the only fix is the one this guide attempts: separate the senses, then price each design on its own terms.

### 7.5 The observation this guide is built on

Stated once, plainly, because it is the thing worth taking away:

> The 2009 multikernel replicates kernel state and pays for agreement. Multikernel Linux partitions the hardware so there is no shared kernel state to replicate, and pays for fragmentation, per-kernel overhead, I/O mediation and a fleet of kernels to operate. These are not the same architecture at different levels of maturity. They are different answers to "what should be shared", and the second answer is available precisely because the first answer's problem - shared kernel state - has been designed out rather than solved.

That reframing has a practical consequence for anyone evaluating the product. The question is not "does this implement the multikernel?" - it does not, and the vendor says so. The question is "is partition-and-pass-descriptors a better answer than share-and-cohere for my workload?", and that question has a specific shape: it depends on whether the interference I am trying to remove is caused by sharing cores with device processing, and on whether I can afford to operate a set of kernels instead of one. Section 13 works an example where the answer is no and an example where it is yes.

---

## 8. The Counter-Argument: Linux Paid the Bill

This is the strongest section in the file after section 3, and it is written to be as strong as the thesis, because a guide that presented the multikernel argument without its best objection would be advocacy rather than research.

The objection is simple. The 2009 paper's case rests on the claim that sharing coherent memory is expensive and will become more so. Linux has spent two decades making that claim irrelevant in practice, not by eliminating coherence but by making the shared thing rare on the hot path. Three mechanisms do most of the work, and each is documented in the kernel's own documentation, which is the source surface this section uses.

### 8.1 Per-CPU data: take the line out of the hot path

The simplest and most consequential technique is to give each CPU its own copy of the data, so that the common case touches no shared cache line at all.

The kernel's documentation for this_cpu operations, authored by Christoph Lameter and Pranith Kumar, explains the mechanism: the operations "are a way of optimizing access to per cpu variables associated with the _currently_ executing processor", implemented through segment registers or a dedicated register holding the base of the per-CPU area. Because the offset is encoded in the instruction, "there are no atomicity issues between the calculation of the offset and the operation on the data", and "it is not necessary to disable preemption or interrupts to ensure that the processor is not changed" between the address calculation and the access. ✅ (kernel.org/doc/html/latest/core-api/this_cpu_ops.html, read 2026-12-02.)

The document is explicit about the consequence that matters here: "Access to the variable without the lock prefix is not synchronized but synchronization is not necessary since we are dealing with per cpu data specific to the currently executing processor. Only the current processor should be accessing that variable and therefore there are no concurrency issues with other processors in the system." ✅ And it warns that "accesses by remote processors to a per cpu area are exceptional situations and may impact performance and/or correctness". ✅

That is the whole technique in three sentences. A counter that would otherwise be a shared cache line bounced between cores becomes a per-CPU counter incremented with a single instruction and no lock prefix; the line is never shared, so coherence never has to move it. The document notes that "the main use of the this_cpu operations has been to optimize counter operations" ✅, which is exactly the case the 2009 paper's experiment measures - threads updating a small set of shared locations - and it is the case Linux solved by changing the data layout rather than the memory model.

The cost does not vanish; it moves. Someone eventually has to read all the per-CPU copies to produce a global total, and the document warns that remote writes are discouraged and that a remote write "will evict the cache line from the processor that most likely will access it". ✅ But that cost is paid once per report, not once per update. The hot path becomes local, and the sharing becomes an occasional aggregation.

### 8.2 RCU: make readers wait-free

The second mechanism attacks a different shared thing: the read-mostly data structure that many cores read and few write. Locks make readers write to the lock word, which is a shared cache line, and the line bounces. RCU removes the write.

The kernel's RCU documentation describes the idea: "The basic idea behind RCU is to split updates into 'removal' and 'reclamation' phases." The removal phase "removes references to data items within a data structure (possibly by replacing them with references to new versions of these data items), and can run concurrently with readers". It is safe because "the semantics of modern CPUs guarantee that readers will see either the old or the new version of the data structure rather than a partially updated reference". The reclamation phase frees the old version, and "must not start until readers no longer hold references to those data items". ✅ (kernel.org/doc/html/latest/RCU/whatisRCU.html, read 2026-12-02.)

The document also states RCU's design target: it "is a synchronization mechanism that was added to the Linux kernel during the 2.5 development effort that is optimized for read-mostly situations". ✅

The consequence for the coherence argument is direct. A reader in an RCU read-side critical section does not take a lock, does not increment a shared reference count, and does not write to any shared cache line. It reads a pointer and dereferences it. The cache line holding the pointer is read-only for the duration, so it can be replicated in every core's cache in shared state and never needs to move. The cost of the update moves to the updater, which pays a grace period - a wait until all pre-existing readers have finished - and to memory, which holds two versions for a while. Readers, which are usually the many, pay nothing.

This is a precise answer to the paper's cost model. The paper says shared-state updates cost coherence traffic proportional to the number of sharers. RCU says: do not update shared state in place. Publish a new version and let the old one be reclaimed when it is safe. The number of readers stops mattering, because readers never write.

### 8.3 NUMA: turn the interconnect into a placement decision

The third mechanism addresses the hardware fact the paper is built on - that access to remote memory is slower than access to local memory - and it addresses it by treating placement as a policy rather than as an architectural constraint.

The kernel's NUMA memory policy documentation states the frame: "In the Linux kernel, 'memory policy' determines from which node the kernel will allocate memory in a NUMA system or in an emulated NUMA system." ✅ (docs.kernel.org/admin-guide/mm/numa_memory_policy.html, read 2026-12-02.) It describes a hierarchy of policies: a system default, a per-task policy, and a per-VMA policy, with the system default using local allocation once the system is up. Applications can set policies explicitly through system calls, and the tooling exists to do it without code changes.

The architectural point is that NUMA turns the paper's central hardware trend into a scheduling and allocation problem. If remote access is expensive, put the memory near the thread and the thread near the memory. Linux does this with per-node data structures, per-node slab allocation, NUMA-aware scheduling, and automatic balancing that migrates tasks and pages toward each other. ⚠ (The last of these is documented practice: the memory-policy page read this pass covers the policy interface, not the balancing mechanism.) None of it eliminates the interconnect; all of it makes the interconnect's cost a function of placement decisions that the kernel and the application can influence, rather than a fixed tax on every shared access.

This is a different answer from the multikernel's, and it is arguably a more conservative one: it keeps the shared-memory model and manages locality within it. The multikernel's answer is to stop pretending there is one memory. Linux's answer is to keep pretending, and to make the pretence cheap by placing data well.

### 8.4 The shape of the answer, stated precisely

The three mechanisms share a structure, and the structure is the argument.

None of them makes coherence free. Per-CPU data still requires aggregation. RCU still requires grace periods and double memory. NUMA still pays remote access when placement fails. What they do is change the frequency: they move sharing off the hot path, so that the operations a system performs most often touch no shared line, and the operations that do touch shared lines happen rarely enough that their cost does not dominate.

That is why the correct statement of Linux's position is not "coherence is cheap". It is: **coherence is affordable if you never touch the same line twice in a hot path, and a general-purpose kernel can be engineered to satisfy that condition for almost everything that matters.** The 2009 paper's experiment measures the cost of a workload that violates the condition deliberately - many threads updating the same small set of lines - and it is right about that workload. Linux's answer is that production workloads do not have to look like that, and two decades of kernel engineering have been spent making sure they do not.

### 8.5 The paper concedes the point, in passing

The strongest evidence that this counter-argument is serious is that the 2009 paper anticipates it and does not fully answer it.

Section 2.1 of the paper discusses the difficulty of optimising a general-purpose OS for diverse hardware, and in the course of it notes that scalability improvements to Windows 7 to remove the dispatcher lock touched thousands of lines of code across dozens of files and were described as "heroic", and that "The Linux read-copy update implementation required numerous iterations due to feature interaction". ✅ (Baumann et al., section 2.1, read 2026-12-02.)

The authors' point is that these efforts are expensive and fragile, and that is a fair point. But read it from the other side: the efforts happened, they succeeded, and the result is a kernel that scales across core counts the 2009 authors were worried about. The paper's argument is that this approach does not generalise to future hardware; the counter-argument is that "future hardware" has arrived twice since 2009 and the approach has generalised each time. Neither side can claim the other is being stupid, which is the mark of a real disagreement.

### 8.6 What the counter-argument does and does not prove

It proves that the multikernel's premise - that shared-memory costs will force a structural change - is not self-evident, and that a well-engineered conventional kernel has repeatedly postponed the forced change by making sharing rare.

It does not prove that Linux can postpone it forever. There is a real argument, made by the paper and by others, that the engineering effort required grows faster than the core count, that each new hardware generation requires new point solutions, and that at some scale the accumulation of point solutions becomes unmaintainable. The paper's phrase for this is that the knowledge required for effective sharing "is encoded implicitly in its implementation", which means it does not transfer when the hardware changes. ✅ That is a genuine structural criticism and the counter-argument does not answer it; it only observes that the bill has been payable so far.

It also does not prove that the multikernel is worse. A design can be more complex and still be correct for a workload where the complexity buys something. The split-kernel configuration's interrupt isolation is an example: it is not a coherence argument at all, and Linux's per-CPU and RCU machinery does nothing for it.

### 8.7 The claim this section asks you to disagree with

> Linux did not make coherence free; it made the shared thing rare on the hot path, and that is an engineering discipline rather than an architecture - which is why the argument cannot be settled by counting cores, and why "coherence will not scale" is a forecast rather than a finding.

A reader who thinks the multikernel is inevitable will find this too comfortable, and the objection is fair. The reply is available and it is not rhetorical: name the workload where Linux's discipline fails. If you can name one, you have found the multikernel's case. If you cannot, you have found the reason the multikernel has been a research programme for seventeen years and a product for one.

---

## 9. Where the Argument Actually Stands

### 9.1 Three claims, separated

The 2009 paper makes three claims of different kinds, and they have had different fates. Separating them is the only way to score the argument without either cheering for it or dismissing it.

**Claim one, about hardware:** coherence costs grow with sharing, and the machine is becoming more network-like, so the cost of hiding the network will rise. This is a claim about physics and economics, and it is testable in principle.

**Claim two, about design:** therefore OS state should be replicated by default and made consistent by agreement, rather than shared under locks. This is a claim about which structure is better matched to the hardware, and it is testable by building both and comparing.

**Claim three, about architecture:** therefore a general-purpose OS should be structured as a distributed system. This is a prescription, and it does not follow from the first two without an additional premise about the cost of the software complexity it introduces.

Most of the public argument treats the three as one claim. They are not, and the evidence supports them to very different degrees.

### 9.2 What came true

The hardware half of claim one came true, and it is the paper's most durable contribution.

Interconnects did become message-passing networks. Routing and congestion did become intra-machine concerns. Chips did acquire ring and mesh topologies, and the topology did start to matter for performance in ways that a kernel ignoring it would get wrong. The paper's section 2.3 is a better description of a 2026 server's interconnect than most of what was written about the subject in 2009, and the reason the paper won a SIGOPS Hall of Fame award is that this part of it was right and mattered.

The narrower claim - that coherence specifically would become the bottleneck forcing a structural change - is partly confirmed and partly not. It is confirmed in the sense that coherence traffic is a real and measurable cost that kernel engineers spend serious effort avoiding. It is not confirmed in the sense the paper needed: commodity machines did not go non-coherent, and the general-purpose OS did not have to handle non-coherent memory. What happened instead is that coherence got cheaper per operation and the kernel got better at not needing it.

### 9.3 What did not come true, and the reason is more interesting than the fact

Claim three did not come true, and the interesting question is why. The answer is not that the paper was wrong about hardware. It is that the paper's prescription assumed the OS's shared state was the dominant cost, and Linux found a cheaper way to deal with it: replicate selectively, at the granularity of individual data structures, chosen by engineers who know which ones are hot.

This is worth stating carefully because it is the sharpest point in the whole dispute.

**Linux is full of replication.** A per-CPU counter is a replica. A per-CPU run queue is a replica. A per-node slab cache is a replica. An RCU-protected data structure with two live versions is a replica, with a consistency protocol (grace periods) that is cheaper than agreement because it is asymmetric: readers never coordinate. Linux did not reject the multikernel's third principle. It applied it, aggressively, at the level of data structures rather than at the level of the OS architecture.

What Linux refused is the part of the principle that says replication should be the *interface*. Per-CPU variables are an implementation detail invisible to applications and mostly invisible to most of the kernel; the programmer who increments a per-CPU counter does not have to reason about split-phase updates or replica divergence, because the aggregation is deferred to a read that happens somewhere else. The multikernel makes replication the contract: every potentially shared access is a replica access, and the caller is told that updates are non-blocking and long-running. Linux makes replication an optimisation that a subsystem author applies when profiling says the line is hot.

That is the real disagreement, and it is not about hardware at all. It is about **who decides what to replicate and when**. The multikernel says the architecture decides, uniformly, in advance. Linux says the engineer decides, locally, after measurement. The first is more principled. The second has a deployment record.

### 9.4 Why the product is not a test of the paper

It is tempting to read Multikernel Linux's existence as evidence for the 2009 thesis, and the temptation should be resisted for a precise reason: the product does not test the paper's hypothesis. The paper's hypothesis is that replicating shared OS state and agreeing about it beats sharing it. The product's hypothesis is that partitioning hardware so that device processing cannot interfere with application cores beats sharing cores. These are different hypotheses about different shared resources, and the product's success or failure says nothing about the paper's.

The confusion is easy to fall into because both are called multikernels and both are about multiple kernels. But the test of the paper's hypothesis would be a system that replicates kernel state at scale and is compared with a conventional kernel on a workload where the state is genuinely shared. Multikernel Linux does not replicate kernel state, so it is not that system. Section 7's three-column table is the antidote: put the product in the third column, and the question of whether it validates the second column disappears.

This matters for how the product should be evaluated. If it succeeds commercially, the correct conclusion is that partition-and-pass-descriptors is a good answer for workloads where interrupt interference dominates. It is not that the 2009 design was right. If it fails, the correct conclusion is that the operational cost of a kernel fleet outweighed the isolation benefit for the customers it targeted. It is not that the 2009 design was wrong. Anyone who draws the broader conclusion from either outcome has conflated the columns.

### 9.5 The amended thesis

The thesis from section 1.4 stands, but it can now be stated with more precision, and the precision is the guide's actual conclusion:

> The multikernel forecast the hardware correctly and prescribed the software too strongly. Linux answered the same problem by replicating selectively instead of architecturally, and that answer has a deployment record the multikernel does not. Multikernel Linux is a third answer - partition rather than replicate - which inherits the name, the isolation intuition, and none of the agreement machinery, and which pays for its isolation in fragmentation and operational surface rather than in messages.

Three sentences, three different claims, and each is separately checkable. The first is a judgement about the paper's forecast and prescription, supported by sections 2, 3 and 9.2. The second is a judgement about Linux, supported by section 8. The third is a judgement about the product, supported by sections 6 and 7. A reader who disagrees with one can still accept the others, which is the property a thesis should have.

### 9.6 The claim this section asks you to disagree with

> Linux did not refute the multikernel; it absorbed the useful half of it - replication - at a granularity the multikernel's interface would have made impossible.

This is the section's most contestable sentence, and the objection is obvious: absorbing an idea at a different granularity is not the same as adopting it, and a multikernel advocate would say Linux got the benefit of replication without paying for the general mechanism, which is exactly what a point solution is. That objection is correct as far as it goes. The reply is that a point solution which works everywhere it has been tried, for seventeen years, across every core count the industry has shipped, is not obviously inferior to a general mechanism which has been tried once, in a research prototype, and never in a product. The argument is about which kind of evidence counts, and it will not be settled here.

---

## 10. The Cost Ledger

### 10.1 Three bills, side by side

The purpose of this section is to make the three architectures comparable without pretending their costs are commensurable. Every cell is a cost that a real team would have to pay, described in the currency it is actually paid in. There are no numbers anywhere in the table, and section 12.4 explains why that is a rule.

| | Replicate-and-agree (2009 design) | Share-and-cohere (Linux) | Partition-and-pass-descriptors (Multikernel Linux) |
|---|---|---|---|
| **Currency** | Messages and agreement rounds | Coherence traffic and synchronisation | Fragmentation and operational surface |
| **Where the cost lands** | Every update to potentially shared state, forever | Every contended access on a hot path | Every resource allocation decision and every kernel lifecycle event |
| **Who pays first** | The OS developer, who must expose split-phase APIs and reason about consistency | The subsystem maintainer, who must find and fix the hot line | The platform team, who must operate a fleet |
| **Failure signature** | Replica divergence, stale reads, agreement stalls, distributed deadlock | Lock contention, IPI storms, TLB shootdown, grace-period latency, noisy neighbours | Stranded cores, stranded memory, I/O mediation latency, patch skew across domains |
| **Observability** | Poor by default; the agreement state is not visible in ordinary tools | Good; the kernel's own tracing and counters cover it | Split across domains; no single view without new tooling |
| **What you cannot do cheaply** | Global exact counters, global locks, cheap global invariants | Isolate a device interrupt from an application core structurally | Share a page of memory between two domains without the DAXFS path |
| **Reversibility** | Architectural; hard to back out once the API is split-phase | Local; a subsystem can change its locking strategy | Operational; resources can be moved, but the fleet persists |
| **What it buys** | Hardware neutrality, adaptation to heterogeneous and non-coherent machines | A single system image and a mature tooling ecosystem | Structural interrupt isolation without a hypervisor |

### 10.2 Why the bills are not commensurable

The table's columns cannot be added up, and the reason is not that the units differ. It is that the costs are paid by different people at different times with different budgets.

A message cost is paid by the OS developer at design time and by the CPU at runtime, in a currency (latency per operation) that is measurable and that a benchmark can compare. A fragmentation cost is paid by the platform team at operations time, in a currency (stranded capacity, kernel count, patch windows) that is not measurable by any benchmark and that does not appear in any paper. A coherence cost is paid by the subsystem maintainer at engineering time and by the machine at runtime, in a currency that is measurable but only for the specific access pattern being measured.

This is why arguments that compare the three by quoting numbers fail. A benchmark that shows one architecture ahead on a microbenchmark is measuring one cell of one column. A vendor that shows a speedup on a workload is measuring the cell where its design wins. Neither is lying; both are comparing incommensurable things and presenting the comparison as if it settled something.

The honest form of the comparison is conditional: *for a workload whose cost is dominated by X, architecture A is cheaper, provided the organisation can absorb cost Y.* Every clause matters, and the last one is the one engineers forget.

### 10.3 Who pays, in organisational terms

There is a version of the ledger that matters more than the technical one, and it is the version a bank's architecture review will actually apply.

**Replicate-and-agree** is paid by the people who write the kernel. In an organisation that consumes an OS rather than writes one, this cost is invisible - it was paid by a research group and a prototype - and the organisation's exposure is that the design has no vendor, no support contract, and no ecosystem. That is not a technical cost, and it is decisive.

**Share-and-cohere** is paid by the people who tune the system: the performance engineer who finds the contended lock, the DBA who sets NUMA policy, the SRE who notices that latency rises when a neighbour is busy. It is a recurring operational cost, it is well understood, and there is an enormous supply of people who know how to pay it.

**Partition-and-pass-descriptors** is paid by the platform team, and it is paid in a new kind of work: capacity planning across domains instead of across hosts, patch management across a fleet of kernels instead of one, and a debugging workflow that has to correlate across kernel boundaries. That is skilled work, it is not yet a standard skill, and the supply of people who can do it is the vendor's problem to solve as much as the customer's.

The organisational view explains something the technical view cannot: why a design can be technically superior and still lose. The 2009 design's costs land on the OS developer, and there are very few OS developers. Linux's costs land on the operator, and there are millions of operators. The product's costs land on the platform team, and platform teams are the bottleneck in most large organisations. An architecture that moves cost onto the scarcest role in the building has an adoption problem that has nothing to do with whether it is right.

### 10.4 What the ledger implies for a decision

Three implications, and they are the ones section 13 uses.

First, **the decision is not "which is faster"**. It is "which cost can this organisation pay without failing at something else". A team that cannot operate a kernel fleet should not adopt a design whose main cost is a kernel fleet, regardless of its benchmark position.

Second, **the workload has to name the interference it is trying to remove**. Partition buys isolation from device processing. It does not buy isolation from a noisy neighbour on the same core group, because there is no core group; it does not buy better cache behaviour for a shared data structure, because there is no shared data structure; and it does not buy lower syscall latency, because syscalls are unchanged. A team that cannot name the interference precisely is not in the market for this architecture.

Third, **the cost that decides is usually the one nobody measured**. In the guide's experience of architecture reviews - and this is a judgement, not a finding - the technical comparison is usually the easy part, and the decision turns on patch management, on-call load, or the supply of people who understand the system. The ledger's last two rows are the ones that decide, and they are the ones no vendor deck contains.

### 10.5 The claim this section asks you to disagree with

> The three bills are not commensurable, so any claim that one architecture is cheaper in general is a category error, and the only defensible claims are conditional on a workload and on an organisation's capacity to absorb a particular cost.

A reader who wants a ranking will find this evasive. The reply is that a ranking requires a common unit, and the only candidate - money over a fixed period - depends on prices for cores, engineering time and incident cost that vary by two orders of magnitude between organisations. The conditional form is not a refusal to answer. It is the only form in which the answer is true.

---

## 11. The Analogy, Examined

### 11.1 The borrowing guide, and what it already concedes

This guide exists because of another one. `technology/ai_llm/agent_microkernel_guide.md` argues that the microkernel idea transfers to LLM agents "only in one specific, narrow, and useful way" - not as a diagram of small modules, but "as a claim about where authority is held". ✅ (Repository file, read 2026-12-02.)

It is worth saying clearly that the borrowing guide is careful, because the easy move here would be to treat it as naive and correct it. It is not naive. It states that "agent microkernel" is not an established term and that there is no specification behind it. It states that Mach's disappointing IPC performance and Liedtke's response are OS claims from a specific period, not agent claims. Its section 2.8 ends with the sentence that makes the whole transfer honest: an OS kernel has protection hardware and an MMU, and "An agent has neither." ✅ (Same file, section 2.8.)

Its section 3 already concedes the three limits that matter. An OS kernel has hardware-enforced privilege and an MMU; an agent runtime has neither. The crossing is priced in context tokens and narration, not cycles. And the failure mode inverts - its section 8.3 is titled "the failure inverts", and the argument is that an OS microkernel fails loudly with a benchmark number while an agent microkernel fails silently, because the description of authority the model reads is not the enforcement the kernel performs. ✅ (Same file, sections 3 and 8.3.)

That is candid, and the credit is deserved. What the borrowing guide cannot do, at its length and for its subject, is supply the source it borrows from. It cites the microkernel literature; it does not reproduce it. A reader who wants to check whether Liedtke's membership criterion really says what the guide says it says has to leave the repository and find a paper. This file is that paper, read and summarised, plus the multikernel material the analogy needs for its second hop.

### 11.2 Two hops, and what each one loses

The analogy from operating systems to agents is not one analogy. It is two, chained, and each hop loses something specific.

**Hop one: a machine is a network.** This is the multikernel's premise, and it is a claim about hardware. It is true in a precise sense - the interconnect is a message-passing fabric, coherence is a protocol hiding it, topology matters - and false in another: the machine has a shared physical address space, a single boot, a single failure domain at the chassis level, and latencies that are orders of magnitude below any real network. The hop is useful because the cost structures rhyme. It is dangerous because the magnitudes do not, and a design that is correct at network latencies can be absurd at cache latencies, and vice versa.

**Hop two: an agent runtime is an OS.** This is the borrowing guide's premise, and it is a claim about authority. It is true in a precise sense - both mediate access to scarce resources on behalf of untrusted principals, both have a privileged core that must be small enough to trust, both price a boundary crossing - and false in the sense the borrowing guide itself concedes: there is no MMU, no mode bit, no hardware that refuses an unauthorised call. The hop is useful because the questions transfer. It is dangerous because the enforcement does not, and a design that assumes enforcement it does not have is worse than no design at all, because it looks principled.

The chained analogy - a machine is a network, therefore an agent runtime is a distributed OS - is where the reasoning gets weakest, and nobody in this literature actually makes that argument in full. What they make is the first hop, to establish that decomposition along communication lines is a serious idea, and then the second hop, to establish that the authority boundary is the right line. Both hops are defensible on their own. The chain is not a proof of anything, and treating it as one is failure mode F1 in section 12.

### 11.3 The inversion of failure modes

The borrowing guide's best observation is that the failure mode inverts, and it is worth extending because it explains why the OS literature's evidence cannot be transferred directly.

An OS microkernel fails loudly. If IPC is slow, a benchmark shows it, the numbers are published, and the design is either fixed or abandoned. That is what happened to Mach and what Liedtke's 1993 paper is a response to: the failure was measurable, public, and correctable. The entire microkernel debate was conducted in numbers, which is why it eventually converged.

An agent microkernel fails silently. If the authority description the model reads diverges from the authority the runtime enforces, nothing crashes. The agent does what it was told, the trace records what the kernel permitted, and the two disagree in a way that only shows up when someone asks the right question after an incident. There is no benchmark that detects this, because the failure is not a performance property.

The consequence for this guide is direct: **the OS literature can discipline the agent case, but the agent case cannot validate the OS case.** Reading Liedtke tells an agent architect what a membership criterion looks like and why enforcement matters; it does not tell them whether their kernel is correct. Reading an agent architecture tells an OS architect nothing about coherence. The analogy is asymmetric, and the asymmetry is why this file spends its effort on the OS side: that is the side where the evidence is real.

### 11.4 What the source supplies to the analogy

Three things, and they are the three the borrowing guide could not provide from inside the repository.

**The membership criterion, in the author's words.** Liedtke's counterfactual - move it out, allow a competitor, see whether required functionality becomes impossible - is the disciplined version of "what belongs in the kernel". The borrowing guide uses the same shape of argument for agents and calls it a derivation. Seeing the original makes clear both how strong the method is and how much it depends on being able to say what "required functionality" means, which for an agent is a much blurrier question than for a kernel.

**The failure history.** Mach's retreat, Liedtke's response, the reabsorption of servers into kernels: the field has already run the experiment of decomposing along a boundary that turned out to be too expensive, and it has already run the experiment of refusing to. An agent architect who has not read that history will reinvent the decomposition and be surprised by the cost. One who has read it will know that the question is not whether the decomposition is principled but whether the crossing is cheap enough to be used.

**The verification boundary.** seL4's proofs assume assembly, boot code, the machine interface, hardware and DMA. That is the cleanest available statement of a general truth: every guarantee rests on something unguaranteed. For an agent kernel the unguaranteed base is credential custody - a perfectly mediated dispatch path sitting on plugins that each hold their own database password has verified the wrong thing. The borrowing guide makes this point, and the seL4 material is what makes it more than a metaphor.

### 11.5 The claim this section asks you to disagree with

> The analogy is load-bearing in one direction only: the OS case disciplines the agent case, and the agent case cannot validate anything about the OS case.

A reader who thinks analogies are symmetric will object, and the objection is worth stating: both are systems that mediate access on behalf of untrusted principals, so evidence about one should inform the other in both directions. The reply is that the directions differ in evidentiary kind. The OS case has proofs, benchmarks and forty years of deployed systems; the agent case has a handful of years, no specifications, and failure modes that are silent by construction. Information flows from the case with measurement to the case without it. The reverse flow is speculation wearing the clothes of evidence.

---

## 12. The Failure Modes of This Reasoning

Nine ways this argument goes wrong, each with the test that catches it. The list is not exhaustive, and the first four are the ones this guide is most at risk of committing itself. The last three are the ones that have done the most damage in public discussion of this topic, because they are the ones that sound like ordinary competence.

### 12.1 F1: name-first architecture

**What it looks like.** A system adopts the vocabulary of a design without adopting its mechanism, and the vocabulary then does the work of the argument in every subsequent discussion. "We are building a multikernel" is treated as a description of a property rather than a choice of words.

**Why it happens.** Names are cheap, mechanisms are expensive, and the name carries the credibility of the paper without the obligation to implement it. This is not usually dishonest; it is how technical vocabulary normally travels, and the vendor's FAQ is more honest about it than most.

**The test.** Ask what the system shares and how it keeps the shared thing consistent. If the answer is "nothing, and it does not need to", the system is a partition design, whatever it is called. If the answer is "replicas, kept consistent by agreement", it is a replicate-and-agree design. If the answer is "shared data structures under locks and RCU", it is a conventional kernel. The name is settled by the answer, not the other way round.

### 12.2 F2: prototype-to-product slippage

**What it looks like.** A research prototype's existence is read as evidence of commercial viability, or its non-existence as evidence that the design is unsound. Barrelfish is the canonical case in both directions: it worked, therefore multikernels are viable; it is inactive, therefore multikernels failed.

**Why it happens.** Prototypes and products are both "systems that run", and the difference between them - support, operations, a customer, a cost structure - is invisible in a paper.

**The test.** Ask what the prototype's success criterion was, and whether anyone has since paid money to use the design. If the answer is "demonstration" and "no", the prototype tells you about feasibility and nothing about economics.

### 12.3 F3: partition/replication conflation

**What it looks like.** Treating Multikernel Linux as an implementation of the 2009 design, and then either criticising it for missing agreement protocols or crediting it for solving the coherence problem.

**Why it happens.** The names match, the isolation intuition matches, and the vendor's own marketing leans on the lineage. The FAQ disclaimer is one paragraph on one page, and it is easy to miss.

**The test.** Name the shared object. In the 2009 design it is kernel state, replicated per node. In the product it is a DAXFS region and a set of descriptor rings, and neither is kernel state. If you cannot name a replicated kernel object, you are not looking at a replicate-and-agree design.

**The other conflation, which is older and more common.** The same word-shape error happens between microkernel and multikernel, and it predates the product by decades. A microkernel shrinks what runs privileged; a multikernel replicates what runs privileged. They answer different questions, they decompose along different axes, and they fail in different ways (section 5.2 has the table). The error is to evaluate a multikernel by microkernel tests - how large is the privileged core, how many IPC crossings per operation, how well do the servers isolate - and to conclude either that the multikernel is a microkernel with extra steps or that a microkernel with many servers is already a multikernel. Section 5.4 explains why the tests are not interchangeable: a microkernel's cost is on the crossing and can be measured with a benchmark, while a multikernel's cost is in replica divergence and weak invariants and cannot. The test is the same shape as above: name the thing that was decomposed. If it is privilege, it is a microkernel argument. If it is shared state between nodes, it is a multikernel argument. If both, the design has two arguments and needs two evaluations.

### 12.4 F4: benchmark laundering, and why this file has no numbers

**What it looks like.** A number produced by one party, on one machine, for one workload, enters an architecture argument as if it were a property of the architecture. It is then repeated without its conditions, and eventually it is repeated without its source.

**Why this guide prints none.** Three reasons, and they compound.

First, the 2009 paper's numbers are measurements on 2009 hardware against a 2009 baseline. They establish that the design was competitive then, which is what the authors claim and no more. Quoting them in a 2026 argument would import a fifteen-year-old hardware configuration into a decision about current servers.

Second, the vendor's numbers are the vendor's own, published on the vendor's site, about the vendor's product, and not reviewed by anyone. They may be entirely accurate. A reader has no way to tell, and an architecture argument that rests on them is resting on an assertion.

Third, and most importantly, **a number in a guide becomes a number in a decision**. A reader who sees a figure remembers the figure, not its conditions, and the figure then does the work that the conditional analysis should have done. The guide's rule is therefore absolute: no performance figures, from either source, in any section, even where the source is reputable and the figure is probably right. What replaces them is a description of the shape of the result - latency rises with the number of cores updating the same lines; the message path's cost is independent of the number of lines; there is a crossover - which is what a reader actually needs in order to reason, and which cannot be lifted out of context and quoted as a fact about their server.

**The variant that survives scrutiny, and is worse.** A benchmark can be honestly run, correctly reported, and still measure the wrong thing, and this is the failure that settles most coherence arguments in the wrong direction. Three shapes of it:

- **Measuring the lock and calling it coherence.** A shared counter under a mutex costs an atomic read-modify-write on the lock word, a line transfer, and a wakeup; the counter itself is a few bytes that nobody would notice. The cost is the synchronisation primitive, not the shared state. Shard the counter per CPU, or use per-thread accumulation with periodic aggregation, and the contention disappears without changing the memory model at all. A benchmark that does not separate the primitive from the data cannot tell you which one you paid for, and the multikernel's case is weaker than it looks if the answer was the lock.
- **Measuring a workload the architecture was not about.** The 2009 experiment deliberately makes many threads write the same small set of lines, which is the worst case for coherence and the best case for a server. A benchmark where each core works on private data shows no coherence cost on either design, and a benchmark where the working set fits in one core's cache shows nothing at all. Neither result is wrong; both are answers to a question nobody asked.
- **Extrapolating a microbenchmark to an estate.** A microbenchmark holds everything constant except the variable under test, which is what makes it legible and what makes it useless as a capacity argument. Production has interrupts, page faults, other tenants, and a scheduler; the microbenchmark's clean crossover can vanish in that noise, in either direction.

The test is to ask what was varied and what was held constant, and whether the thing held constant is the thing you care about. A coherence claim that does not name its benchmark's sharing pattern is a claim about the author's benchmark, not about coherence.

**The test.** For any performance claim, ask: who measured it, on what, against what baseline, and who reviewed it. If any of the four answers is missing, the claim is an anecdote. If all four are present but the workload is not yours, the claim is a hypothesis about your workload.

### 12.5 F5: the tautology of not sharing

**What it looks like.** "It scales because it does not share." This is true by construction and uninformative, because it says nothing about what the absence of sharing costs. A system that shares nothing scales perfectly and does nothing useful.

**Why it happens.** The multikernel's argument is genuinely about removing sharing, so the tautology looks like the thesis. It is not the thesis; it is the setup. The thesis is that removing sharing costs less than keeping it, and that is the claim that needs evidence.

**The test.** Ask what the system does instead of sharing, and what that costs. For the 2009 design the answer is messages and agreement, with a per-update cost that grows with the number of replicas. For the product the answer is partition, with a cost in fragmentation and operations. A design that has no answer to "what instead" has not removed a cost, it has hidden one.

### 12.6 F6: single-cause hardware determinism

**What it looks like.** "Coherence will not scale, therefore the OS must change." The first clause is a forecast, the second is a prescription, and the "therefore" hides a premise about the rate of change and the cost of the alternative.

**Why it happens.** Hardware trends are legible and software costs are not, so the trend gets treated as destiny and the software cost gets treated as an implementation detail.

**The test.** Ask for the timescale and the alternative's cost. A forecast without a timescale cannot be falsified, and a prescription without a cost for the alternative is not a comparison. The 2009 paper is unusually good on this - it says "distinct possibility", not "will" - and much of the secondary literature is worse than the paper it cites.

### 12.7 F7: currency confusion

**What it looks like.** A message cost is compared with a fragmentation cost, or a benchmark result is compared with an operational burden, and the comparison is presented as a ranking.

**Why it happens.** Numbers look like a common unit even when they measure different things, and a table with three columns invites the reader to add them up.

**The test.** Ask who pays and when. If the costs land on different roles at different times, they are not comparable without a model of the organisation, and the ranking is an artefact of the model rather than a finding.

### 12.8 F8: borrowed authority without the privilege boundary

**What it looks like.** A design borrows an operating-system argument - a privileged core, a mediated crossing, a capability check - and applies it in a setting where nothing enforces the boundary. The vocabulary survives the transplant; the mechanism does not. The result is a diagram that reads like a security architecture and functions like a naming convention.

**Why it happens.** The OS argument is the best-worked example of principled decomposition that exists, so it is the natural thing to reason by analogy with. And the analogy is genuinely useful: it tells you which questions to ask. What it cannot do is supply the enforcement, because the enforcement came from hardware - a mode bit, a page table, a trap - and the new setting has none of those.

**The test.** Name the mechanism that refuses an unauthorised action. Not the component that decides, the mechanism that refuses. In an OS it is the MMU and the privilege level, and the refusal is final because the hardware will not execute the instruction. In an agent runtime the refusal is code checking a table, and it is final only if the table's storage is outside the reach of everything it constrains - which is a custody question, not an architectural one. If the answer to "what refuses" is "the component we designated", the boundary is nominal. This is the transfer this guide's companion makes, and it makes it with the limit stated (section 11.1); the failure mode is for a later reader to drop the limit and keep the diagram.

### 12.9 F9: the architecture that wins the argument and loses the deployment

**What it looks like.** A design is more principled, better matched to the hardware, and demonstrably correct on the dimension it optimises, and it is adopted by nobody. Its rival is less elegant, pays a cost the principled design avoids, and runs everywhere.

**Why it happens.** Because the costs are paid by different people (section 10.3). A design whose cost lands on the OS developer needs OS developers, and there are very few of them; a design whose cost lands on the operator needs operators, and there are millions. Adoption is a function of who can afford to pay, not of which design is right, and the two are uncorrelated often enough that "better architecture" is not a prediction of anything.

Barrelfish is the clean case: it worked, it demonstrated the model, and it has no shipping descendant. The 2009 paper is widely cited and holds a SIGOPS Hall of Fame award, and the architecture it describes is not what anyone runs. That is not a refutation of the paper - the paper's claims were about feasibility and adaptability, and it established both - but it is a refutation of the inference from "the argument is sound" to "the design will be adopted".

**The test.** Ask whose budget the cost lands on, and whether that role exists in the organisation being asked to adopt it. Then ask what the rival costs and who pays that. If the answer is "the platform team" and the platform team is three people with a change freeze, the argument is already lost, however good it is. The product in this guide has this risk explicitly: its costs land on the platform team, which section 10.3 identifies as the bottleneck in most large organisations.

### 12.10 The tests, collected

| Failure | One-line test |
|---|---|
| F1 Name-first | What does the system share, and how is the shared thing kept consistent? |
| F2 Prototype slippage | What was the prototype's success criterion, and has anyone paid to use the design? |
| F3 Partition/replication | Can you name a replicated kernel object? If not, it is not replicate-and-agree |
| F4 Benchmark laundering | Who measured it, on what, against what baseline, reviewed by whom? |
| F5 Tautology | What does the system do instead of sharing, and what does that cost? |
| F6 Hardware determinism | What is the timescale, and what does the alternative cost? |
| F7 Currency confusion | Who pays, and when? |
| F8 Borrowed authority | What mechanism refuses, as opposed to decides? |
| F9 Argument wins, deployment loses | Whose budget does the cost land on, and does that role exist here? |

The table is the section's practical output. A reader who applies it to any multikernel claim - including every claim in this file - will find that most of the claims that survive are conditional, and that the conditional ones are the only ones worth acting on.

---

## 13. Worked Example: Cymbal Bank Asks Whether It Should Care

### 13.1 The setting

Cymbal Bank runs its card authorization path on an estate of Linux hosts in two data centres, and it runs an internal AI tool platform on a separate estate. The platform architecture team has been asked, twice in one quarter, whether the bank should adopt Multikernel Linux, and the two requests are not the same request. The first came from a performance engineering lead who had seen a vendor deck. The second came from the head of the AI platform, who has a threat model rather than a latency problem. Treating them as one question is the mistake this section exists to prevent.

The people in the room: Priya, the platform lead, who owns the authorization estate and has a latency objective agreed with the card scheme; Marcus, the performance engineer, who has spent two years finding the tail; Wei, the risk architect, who owns the PCI DSS scope and the third-party assessment; and the author of this guide, in the solution architect's chair, whose job is to make the decision legible rather than to have an opinion about kernels.

### 13.2 The first conversation: the authorization path

**Priya:** The vendor says one machine runs several kernels with no hypervisor, and the app kernel never takes a device interrupt. Our authorization hosts are noisy. Could we put the authorization service in its own kernel and stop the interrupt tail?

**Marcus:** Before we answer that, what is the tail made of? I have traced it. The slow requests are slow because the issuer takes a long time to respond, or because the JVM pauses, or because a connection pool is exhausted and the request waits. Device interrupts are not in the top handful of causes. We already pin the interrupt queues away from the application cores and we already use threaded handlers. The kernel workarounds are doing their job.

**Priya:** So the isolation would not buy us anything on the path we care about.

**Marcus:** It would buy us something real but small. The app kernel would have no device drivers, so there would be no path by which bottom-half work reaches the application core, not even in the cases where our affinity configuration is wrong. That is a structural guarantee instead of a tuning. But the thing that makes our tail is not in that category.

**Wei:** And it would cost us a second kernel in scope. Right now the QSA assesses one kernel build, one patch process, one hardening baseline. A device-kernel plus app-kernels is a fleet, and every kernel in the fleet is an asset with a vulnerability exposure. I would need to know who patches the device-kernel, on what cadence, and what happens to the app-kernels when it is patched. The vendor has a live-update product, which tells me the problem is real.

**The author:** Then the answer to the first question is no, and it should be said as a no with a reason rather than a maybe. The architecture is designed to remove a specific interference - device processing sharing cores with application processing - and the authorization path's tail is not caused by that interference. The correct next step is not a pilot; it is to keep the trace that produced this answer, because it is the same trace that would tell us if the situation changed.

**Marcus:** I would add one thing. If we ever move the fraud scoring model into the same process as the authorization decision, the picture changes, because then we have a compute-heavy stage competing with the I/O stages on the same cores. That is a different workload and it would deserve a different answer.

That is the honest outcome: the bank should not care about Multikernel Linux for its authorization path, and the reason is not that the product is bad. It is that the product's cost is a fleet of kernels and its benefit is structural interrupt isolation, and the authorization path needs neither. A team that adopted it here would pay the operational cost and get a guarantee about a cause that is not in its tail.

### 13.3 What would change the answer on the payments side

It is worth naming the condition, because a "no" without a condition is indistinguishable from prejudice.

The authorization path would become a candidate if the bank moved to a workload where packet processing and application logic compete for the same cores and the application logic is latency-critical: a market-data feed handler for the trading desk, a real-time fraud scorer that has to run in the same host as the capture path, or a network function that terminates a high rate of small connections and does per-connection work in user space. In those workloads the interference that partition removes is the dominant term, and the guarantee that the app kernel takes no device interrupts is worth a fleet.

Note what the condition is not. It is not "the bank gets bigger", or "core counts rise", or "the vendor's benchmarks improve". Those are arguments about the general case, and the general case does not decide anything. The condition is a change in the workload's cost structure, and it is testable with a trace.

### 13.4 The second conversation: the AI tool platform

**The head of AI platform:** Different problem. We run agent workloads that execute model-generated code - data transforms, report generation, sometimes shell commands the model wrote. The threat model is a tenant escaping its container through a kernel bug and reading another tenant's memory. Containers share one kernel, so one kernel bug is everyone's bug. That is the thing I cannot fix with configuration.

**The author:** That is the workload the architecture is actually aimed at, and the vendor sells a product for it. Each tenant gets its own kernel, so a kernel exploit in one tenant lands in that tenant's kernel and the other kernels are separate. It is the same argument as the authorization case, but here the interference being removed is not latency, it is reachability.

**Wei:** Then I have three questions before I would sign anything. First, the vendor's own trust model. Their FAQ says the kernel is the trust boundary and that a compromised kernel could potentially affect other kernels on the same node, mitigated by signed kernels and lockdown. That is an honest statement and it means the isolation is not absolute. If my threat model is a determined attacker with a kernel exploit, separate kernels raise the cost of the attack, they do not eliminate it.

**The author:** That is exactly right, and it is the most important thing in the vendor's documentation. The isolation is a boundary between kernels, not a proof that a kernel cannot be compromised. It is stronger than containers, because a container escape is a single bug away and a cross-kernel attack needs the shared-memory path as well. It is weaker than separate machines, which is the comparison the marketing invites and which the trust model does not support.

**Wei:** Second question: the shared memory. The kernels share a DAXFS region and descriptor rings. That is a new attack surface between domains, and it is the one place where a bug in one kernel can reach another. Who reviews that code, and is it in scope for our assessment?

**The author:** It has to be, and the honest answer is that the public documentation describes DAXFS as a filesystem on shared memory with lock-free compare-and-swap coordination, and does not describe its internal design. That is a gap this guide records in section 15. For an assessment, it is the first thing I would ask the vendor to walk through.

**Wei:** Third question: the fleet. Every tenant kernel is a kernel to patch, and the whole point of the isolation is that a compromised tenant kernel is contained. If I fall behind on patching, the containment argument gets weaker for every tenant at once. What is the patch cadence, and what does an emergency kernel CVE do to my change window?

**Priya:** And capacity. If each tenant gets dedicated cores, what happens when one tenant's workload spikes and the others are idle? We move cores by hotplug, which is not free, and someone has to decide when. That is a new capacity planning problem and it lands on my team.

**The author:** That is the ledger from section 10, in a specific room. The benefit is real and it is the one the product was built for. The costs are real and they are operational. The decision is not "is the architecture sound", it is "can this team operate a fleet of kernels, and is the containment worth the operating cost".

### 13.5 The decision

The bank's answer, written the way an architecture decision record would write it:

- **Authorization estate: no.** The interference the architecture removes is not the interference that produces the tail. No pilot. Revisit only if the workload's cost structure changes in the specific way described in 13.3.
- **AI tool platform: a bounded pilot, conditional on three answers.** The containment benefit is real and maps to a threat the bank cannot otherwise fix. The pilot proceeds only if the vendor can (a) document the DAXFS and descriptor-ring threat model and submit it for the bank's assessment, (b) commit to a patch cadence and an emergency process that the platform team can meet, and (c) describe how capacity is rebalanced between domains without an operator in the loop for every move. If any of the three is unanswered, the pilot does not start, because the cost lands on the team that has to run it and the benefit lands on a threat model that a partial deployment does not address.
- **Everything else: no change.** The bank keeps one kernel per host, keeps its per-CPU and NUMA tuning, and keeps its patch process. The architecture is not on a roadmap and does not need to be.

Note what the decision does not contain. It does not say the product is bad. It does not say the 2009 paper was wrong. It does not say Linux is the end of history. It says that one workload needs the product and two do not, and it names the conditions under which the answer would change.

### 13.6 The amended thesis, in the room

The conversation ends where the argument does. The multikernel - the paper's version - asked whether an OS should replicate its state and pay for agreement, and answered yes for reasons that were right about hardware and too strong about software. Linux answered the same question by replicating selectively, at the granularity of individual data structures, and its answer has a deployment record. Multikernel Linux asks a third question - whether the machine should be partitioned so that kernels share nothing but descriptors - and its answer is genuinely useful for workloads where the interference being removed is reachability or interrupt attribution, and genuinely useless for workloads where it is not.

Cymbal Bank should care about exactly one of those workloads, and the reason it should care is not that the architecture is elegant. It is that the bank has a threat it cannot otherwise fix, and the product fixes it at a price the bank can name. That is what a decision looks like when the analysis is done honestly: a specific yes, a specific no, and a list of conditions rather than a verdict about which architecture is better.

---

## 14. The Claims Audit

**Legend.** ✅ = verified at the named source on the named date, during this pass. ⚠ = true but from a secondary or self-descriptive surface, only partly confirmable, or verified on an earlier pass and attributed. ❌ = checked and wrong, corrected here. Every row carries a kind. No row rests on a retrieval that did not happen.

| # | Claim | Status | Source (kind, URL, date) |
|---|---|---|---|
| 1 | The paper is "The Multikernel: A new OS architecture for scalable multicore systems", by Andrew Baumann, Paul Barham, Pierre-Evariste Dagand, Tim Harris, Rebecca Isaacs, Simon Peter, Timothy Roscoe, Adrian Schuepbach, Akhilesh Singhania, in that order; Systems Group ETH Zurich, Microsoft Research Cambridge, ENS Cachan Bretagne; 22nd ACM SOSP, October 2009, published by ACM. | ✅ | Published paper, sigops.org/s/conferences/sosp/2009/papers/baumann-sosp09.pdf and the MSR publication page, both read 2026-12-02; the MSR page records the venue and "SIGOPS Hall of Fame Award 2020" |
| 2 | The three design principles are, verbatim: "(1) make all inter-core communication explicit, (2) make OS structure hardware-neutral, and (3) view state as replicated instead of shared." | ✅ | Published paper, same PDF, section 1, read 2026-12-02 |
| 3 | The abstract claims the multikernel "treats the machine as a network of independent cores, assumes no inter-core sharing at the lowest level, and moves traditional OS functionality to a distributed system of processes that communicate via message-passing". | ✅ | Published paper, abstract, read 2026-12-02; identical text on the MSR publication page |
| 4 | The evaluation claim, quoted as the authors' claim and not as a finding: "the performance of a multikernel is comparable with a conventional OS, and can scale better to support future hardware." | ✅ | Published paper, abstract, read 2026-12-02 |
| 5 | The coherence mechanism: message-passing hardware replaced the shared interconnect, so hardware resembles a message-passing network; coherence is what lets the OS keep assuming a single shared memory; routing and congestion are now intra-machine concerns; future chips exhibit ring and mesh network effects. | ✅ | Published paper, section 2.3, read 2026-12-02 |
| 6 | The shared-memory versus message-passing experiment: cost grows with the number of threads and the number of modified cache lines in the shared case; the message case issues a lightweight RPC to a single server and its cost varies little with the number of lines; the shape is a crossover. No figures are reproduced in this guide. | ✅ | Published paper, section 2.4, read 2026-12-02. The shape is verified; the figures are deliberately omitted under this guide's own rule (section 12.4) |
| 7 | Coherence is not a panacea: the authors expect coherence protocols to become increasingly expensive, consider it a distinct possibility that future OSes handle non-coherent memory or bypass the protocol, and note that peripherals already do not maintain coherence and that non-coherent shared memory has been demonstrated. | ✅ | Published paper, section 2.5, read 2026-12-02 |
| 8 | Replication is the interface and sharing the optimisation: "any potentially shared state in a multikernel is accessed and updated as if it were a local replica"; "the state is replicated as much as is useful, and consistency is maintained by exchanging messages"; updates "are exposed in the API as non-blocking and split-phase"; and privately sharing a replica behind the interface is an optimisation of replication. | ✅ | Published paper, section 3.3, read 2026-12-02 |
| 9 | Figure 1 draws agreement algorithms running between OS nodes with a state replica per node, and applications above them. | ✅ | Published paper, Figure 1 and its caption, read 2026-12-02 |
| 10 | "The Barrelfish project is no longer active." Barrelfish is a research OS built from scratch and released by ETH Zurich, originally with Microsoft Research, later partly supported by HP Enterprise Labs, Huawei, Cisco, Oracle and VMware; the last release on the site is 2020.03.23, git tag release2020-03-23. | ✅ | Project site, barrelfish.org, read 2026-12-02 |
| 11 | Barrelfish is a prototype and research vehicle with no shipping descendant; this is a reading of the record, not a statement on the site. | ⚠ | Inference from barrelfish.org (inactive, last release 2020.03.23) and the absence of any commercial descendant in the material read, 2026-12-02 |
| 12 | Liedtke's definition of kernel and of the microkernel approach: "the word kernel is used to denote the part of the operating system that is mandatory and common to all other software. The basic idea of the micro-kernel approach is to minimize this part, i.e. to implement outside the kernel whatever possible." | ✅ | Published paper, Liedtke, "On Micro-Kernel Construction", 15th ACM SOSP, December 1995, section 1, full text at dl.acm.org/doi/pdf/10.1145/224057.224075, read 2026-12-02 |
| 13 | Liedtke's membership criterion: "The determining criterion used is functionality, not performance. More precisely, a concept is tolerated inside the micro-kernel only if moving it outside the kernel, i.e. permitting competing implementations, would prevent the implementation of the system's required functionality." | ✅ | Same paper, section 2, read 2026-12-02 |
| 14 | Liedtke assumes protection hardware and page-based virtual memory, and records that in some cases "the micro-kernel interface has been weakened and special servers have been re-integrated into the kernel to regain efficiency." | ✅ | Same paper, sections 1 and 2, read 2026-12-02 |
| 15 | Liedtke 1993 is "Improving IPC by Kernel Design", 14th ACM SOSP, Asheville NC, December 1993, pp. 175-188. | ⚠ | Page range and venue confirmed from the 1995 paper's own bibliography, not from the 1993 paper, which was not re-opened this pass; read 2026-12-02 |
| 16 | seL4's proofs are "machine-checked mathematical proofs from high-level specifications to binary code", and they assume "assembly code, boot code, machine interface, hardware, and DMA". | ✅ | Project verification page, sel4.systems/Verification/, read 2026-12-02 |
| 17 | The vendor is Multikernel Technologies, Inc., San Jose, California; founder and CEO Cong Wang, described as a Linux kernel developer with 16 years of experience, maintainer of the networking traffic control subsystem since 2017, over 1000 commits, previously led a software engineering team at ByteDance. | ✅ | Vendor documentation, multikernel.io/about.html, read 2026-12-02 |
| 18 | The code is github.com/multikernel/linux, "Linux kernel with Multikernel support", master branch, 226 stars, 21 forks, 9 watching, with localversion-mk as the only non-stock top-level file. | ✅ | Code repository, github.com/multikernel/linux, read 2026-12-02 |
| 19 | First public release mklinux v7.0-mk2, August 2026, x86_64 only; mklinux 7.0-mk5 on 18 November 2026 adds ARM64/AArch64, based on upstream Linux 7.0, with device-loss, DMA confinement, VT-d and chained-takeover work. | ✅ | Technology press: phoronix.com 18 November 2026; itsfoss.com 27 August 2026; pcper.com 31 August 2026, all read 2026-12-02 |
| 20 | The mechanism: one kernel boots owning the machine; cores, memory and optionally devices are taken offline by standard hotplug and a device tree is written; kexec, extended to boot alongside rather than replace, starts a full independent kernel on that hardware; kernels never call into each other and share a DAXFS region; resources move by hotplug remove and add. | ✅ | Vendor documentation, multikernel.io/how-it-works.html and /technology.html, read 2026-12-02 |
| 21 | The split-kernel configuration: a device-kernel owns all physical drivers and interrupts; app-kernels see virtual NIC and block devices whose descriptor rings live in shared memory, so packets and blocks stay in place and only descriptors cross. | ✅ | Vendor documentation, multikernel.io/how-it-works.html and /technology.html, read 2026-12-02 |
| 22 | The vendor's FAQ states: "Unlike the original academic definition which treats machines as distributed systems with message-passing cores, our implementation focuses on practical kernel isolation and performance optimization." | ✅ | Vendor documentation, multikernel.io/faq.html, read 2026-12-02 |
| 23 | The vendor's FAQ states the trust model: "The kernel itself is the trust boundary. While a compromised kernel could potentially affect other kernels on the same node, this risk is mitigated through kernel signing via kexec and kernel lockdown." | ✅ | Vendor documentation, multikernel.io/faq.html, read 2026-12-02 |
| 24 | The patchset is out-of-tree and no merge into mainline Linux exists; the public record contains no timeline for one. | ⚠ | Technology press describes the patches as out-of-tree (phoronix.com, 18 November 2026, read 2026-12-02); the absence of a merge is an observation about the record searched, not a proof of future intent |
| 25 | No peer-reviewed paper by this project was found in this pass; the public record is vendor documentation and FAQ, release announcements, benchmark blog posts, the GitHub repository, and technology-press coverage. | ⚠ | Web searches and page extraction, 2026-12-02. An empty search result is a statement about what the tool returned (section 15, entry 1), not proof of non-existence |
| 26 | Linux's per-CPU position: this_cpu operations give each CPU its own copy, need no lock prefix, and create "no concurrency issues with other processors in the system"; remote access to a per-CPU area is "exceptional" and costly. | ✅ | Documentation, kernel.org/doc/html/latest/core-api/this_cpu_ops.html, read 2026-12-02 |
| 27 | Linux's RCU position: updates are split into removal and reclamation phases; readers see either the old or the new version and never take a lock; reclamation waits until pre-existing readers are done; RCU is optimised for read-mostly situations. | ✅ | Documentation, kernel.org/doc/html/latest/RCU/whatisRCU.html, read 2026-12-02 |
| 28 | Linux's NUMA position: memory policy determines from which node the kernel allocates; the system default uses local allocation; policy can be set per task and per VMA. | ✅ | Documentation, docs.kernel.org/admin-guide/mm/numa_memory_policy.html, read 2026-12-02 |
| 29 | The repository contains the borrowed argument and none of its source: 0 files for multikernel, 0 for Barrelfish, 1 for microkernel, 1 for seL4 or L4 microkernel, all in the same agent guide; 10 for NUMA, 4 for cache coherency, 99 for kernel in any sense. | ✅ | This guide's own measurement, case-insensitive, `--include='*.md'`, /home/ubuntu/research, 2026-12-02 |
| 30 | Multikernel Linux is a third answer to "what should be shared" - partition rather than replicate or share - and is not an implementation of the 2009 design. | ⚠ | This guide's reasoning (sections 7 and 9), grounded in the vendor's own disclaimer (row 22) and the mechanism description (rows 20 and 21). The framing of three answers is this guide's, not any source's |

**Reading of the audit.** Twenty-five rows are verified at a primary or authoritative source opened during this pass, five are marked ⚠, and none is marked ❌. The ⚠ rows cluster in two places, and the clustering is informative. Rows 15, 24 and 25 are claims about absence or about a document not re-opened: a page range taken from another paper's bibliography, a merge that has not happened, a literature that a search did not return. Rows 11 and 30 are readings rather than findings - one about what Barrelfish's fate means, one about how to frame the product. Row 6 is the interesting one: the claim is verified, and the numbers that would normally accompany it are deliberately withheld, which makes it the only row where the guide's evidentiary standard is stricter than the source's.

Row 29 is the row a reader can falsify in a minute, and should. It is the measurement that motivates the file, and it is reproducible with the patterns printed in section 1.2 - including the two grep errors that produce a confident zero, which is why the patterns are printed rather than just the counts.

---

## 15. What Could Not Be Verified

Ten entries, each stating what is unknown and what would settle it. The list is deliberately longer than the audit's ⚠ rows, because a guide's silences are as informative as its claims.

1. **Whether any peer-reviewed evaluation of Multikernel Linux exists.** None was found. Searches for a paper by the project or its founder returned nothing usable, and the vendor's site does not cite one. An empty search result from the tools used here is a statement about what those tools returned, not a proof that no such work exists; a paper may be in submission, in a venue the search did not index, or simply not written. What would settle it: a citation from the vendor or a proceedings entry.

2. **The scale of any production deployment.** The vendor sells three products and runs a design-partner programme; the public documentation does not state how many customers, how many machines, or at what scale. This matters because the architecture's costs - fragmentation, fleet patching - are scale-dependent, and a claim that they are manageable is a claim about a fleet size that has not been disclosed.

3. **Whether the kexec-alongside patches will ever be proposed upstream.** No timeline is given anywhere in the material read, and the patchset is out-of-tree. The engineering question - whether mainline would accept an extension of kexec that boots a second kernel alongside the first - is genuinely open, and it is not answered by the vendor's roadmap or by the press coverage.

4. **The 2009 paper's page range and DOI.** The ACM Digital Library record was not retrieved in this pass, and no page numbers or DOI are printed anywhere in this guide. The venue, year, authors and affiliations are verified from two sources; the pagination is not.

5. **The internal design of DAXFS.** The vendor describes it as a filesystem on shared memory with lock-free compare-and-swap coordination, and says it is used for message queues, container root filesystems and data exchange. What that means at the level of on-disk format, consistency guarantees, failure semantics under a kernel crash, and the threat model for a malicious writer in another domain is not described in the public documentation read for this guide. For a security assessment this is the first gap to close, and section 13.4 says so.

6. **Whether the 2009 design's agreement protocols were ever adopted by any shipping OS.** No evidence was found in this pass. The ideas travelled into the literature and into the vocabulary of OS research; whether any production kernel implements replicated OS state with agreement is a question this guide cannot answer, and it would change the weight of section 9 if the answer were yes.

7. **The content of the Multikernel Linux patches themselves.** The repository was read at the level of its description, its file listing and its metadata. The patches were not read line by line, so no claim in this guide rests on an audit of the code. A reader who needs to know what the patches do to the scheduler, the memory allocator or the interrupt path should read them.

8. **Liedtke 1993 at first hand.** The 1993 paper was not re-opened during this pass; its venue and page range are taken from the 1995 paper's bibliography. The 1995 paper was read in full at the ACM Digital Library and its quotations are first-hand.

9. **Barrelfish's later technical trajectory.** The project site, the 2009 paper and the MSR record were read; the later papers, the release notes and the mailing list were not. The guide therefore says what Barrelfish demonstrated in 2009 and that the project is now inactive, and says nothing about what it became in between.

10. **What "comparable performance" meant in the 2009 evaluation, in any detail.** The claim is quoted as the authors' claim. The benchmarks, the baselines and the conditions were not examined, and no figure from them is reproduced. A reader who wants to know how the prototype compared should read section 5 of the paper, which this guide deliberately summarises at the level of shape rather than result.

Two of these entries - 1 and 3 - are the ones that would most change a reader's decision, and both are about the product's future rather than its mechanism. That is characteristic of a young system: the mechanism is documented, the trajectory is not.

---

## 16. Glossary, Cross-References and Closing

### 16.1 Glossary

| Term | Meaning in this guide |
|---|---|
| **Multikernel** | The family of designs that answer "what should be shared between cores" by refusing to share kernel state. The 2009 design is one member; the 2026 product is another, and they share a name rather than a mechanism (sections 1.1 and 7.5) |
| **Replicate-and-agree** | The 2009 design: every node holds a replica of potentially shared state, consistency is maintained by agreement protocols, updates are split-phase (section 3.2) |
| **Share-and-cohere** | The conventional kernel: shared data structures in coherent memory under locks or RCU, with replication applied selectively as an optimisation (section 8) |
| **Partition-and-pass-descriptors** | Multikernel Linux's split-kernel model: each resource belongs to exactly one kernel domain, cross-domain traffic is descriptors in shared rings, kernel state is never replicated (section 7.1) |
| **Kernel domain** | One complete Linux kernel plus the cores, memory and devices assigned to it; the product's unit of isolation |
| **Cache coherence** | The hardware protocol that keeps private caches consistent so software can assume a single shared memory; the cost the 2009 paper expects to rise (section 2) |
| **Coherence traffic** | The cache-line transfers and invalidations the protocol generates; proportional to how much data is shared and how often ownership changes |
| **Agreement** | The protocol family that makes replicas consistent; the cost centre of the 2009 design and absent from the product (sections 3.2 and 7.2) |
| **Split-phase** | An API shape in which an operation returns before it completes, so the caller is not blocked on a consensus round; a consequence of replication being the interface |
| **Single system image** | The property a conventional OS provides and the product gives up at the machine level while preserving it inside each domain |
| **DAXFS** | The vendor's filesystem on shared memory, with lock-free compare-and-swap coordination, used as the only intentional channel between domains |
| **Device-kernel** | In the split-kernel configuration, the domain that owns all physical drivers and takes all device interrupts |
| **App-kernel** | In the split-kernel configuration, a domain with no physical devices, running a virtual NIC and block device over shared-memory descriptor rings |
| **kexec** | Linux's mechanism for booting a kernel from a running kernel; the product extends it to boot alongside rather than replace |
| **Hotplug** | The standard Linux interfaces for taking a CPU, memory block or device offline and online; the product's mechanism for moving resources between domains |
| **Tolerance criterion** | Liedtke's test for kernel membership: a concept stays only if moving it out, with competing implementations permitted, would prevent required functionality (section 5.1) |
| **Benchmark laundering** | The failure of letting a number produced by one party, on one machine, for one workload, stand in for a property of an architecture (section 12.4) |

### 16.2 Cross-references

- [ai_llm/agent_microkernel_guide.md](ai_llm/agent_microkernel_guide.md) - the borrowing guide this file supplies source for. Its section 2.8 is the concession that an agent has neither protection hardware nor an MMU; its section 8.3 is the inverted failure mode discussed in 11.3.
- [distributed_systems_engineering_guide.md](distributed_systems_engineering_guide.md) - the agreement, replication and failure-detection vocabulary that the 2009 design imports into the kernel, and the reason that import is expensive.
- [low_latency_cpp_development_guide.md](low_latency_cpp_development_guide.md) and [low_latency_java_programming_guide.md](low_latency_java_programming_guide.md) - the operator's view of jitter, affinity and tail latency that section 13.2 uses when it asks what the tail is actually made of.
- [zero_downtime_system_design_guide.md](zero_downtime_system_design_guide.md) - the change-window and patching discipline that makes the product's fleet cost concrete.
- [kafka_virtualization_guide.md](kafka_virtualization_guide.md) - an adjacent comparison of isolation mechanisms, useful for the same reason section 7.1 separates the three answers.
- [capacity_sizing_guide.md](capacity_sizing_guide.md) - the discipline that the fragmentation cost in section 10 turns into a recurring planning problem.
- [architecture_decision_record_guide.md](architecture_decision_record_guide.md) - the format section 13.5 imitates, and the right place to record a conditional yes.
- [deterministic_engineering_guide.md](deterministic_engineering_guide.md) - the argument for structural guarantees over tuned configurations, which is the strongest case for the split-kernel configuration.
- [pci_dss_kubernetes_guide.md](pci_dss_kubernetes_guide.md) - the assessment-scope question that section 13.2 raises about a second kernel in scope.
- [../banking/ai_risk_register_guide.md](../banking/ai_risk_register_guide.md) - the risk-register structure for the AI platform threat model in section 13.4.

### 16.3 How this guide was produced

Sources were fetched with page extraction on 2026-12-02: the SOSP 2009 paper as a PDF from sigops.org, the Microsoft Research publication record, the Barrelfish site, the ACM Digital Library full text of Liedtke 1995, the seL4 verification page, the Linux kernel documentation for this_cpu operations, RCU and NUMA memory policy, the vendor's About, How It Works, Technology and FAQ pages, the GitHub repository page, and dated press coverage from Phoronix, It's FOSS and PC Perspective. No shell command was piped into an interpreter, and no source was read through a summarising intermediary; quotations were taken from the retrieved text. The repository measurement in section 1.2 was run over `*.md` in `/home/ubuntu/research` on the same date, with the patterns printed so that it can be reproduced. Quotations are reproduced in ASCII, with the Greek mu written as "microkernel" and the umlaut in one author's name transliterated, because this file admits only three non-ASCII characters and they are the audit marks.

### 16.4 Closing

The argument reduces to three substitutions, and each is checkable. The multikernel substitutes a distributed system for a shared-memory kernel, and pays in messages and agreement for a hardware trend it forecast correctly. Linux substitutes selective replication for architectural replication, and pays in engineering discipline for a deployment record it earned. Multikernel Linux substitutes partition for replication, and pays in fragmentation and operational surface for an isolation guarantee that is real but narrower than the marketing implies - the vendor's own trust model says a compromised kernel could affect other kernels on the node.

None of the three is refuted by the others, and the guide's conclusion is not a ranking. It is that the question "what should be shared between cores" has at least three defensible answers, that each answer has a bill attached, and that the bills are paid by different people in different currencies. A reader who finishes this file able to name which bill their organisation can afford - and which workload justifies paying it - has got what the file has to give. A reader who finishes it thinking one architecture is simply faster has been failed by the file, and should re-read section 12.4.

The multikernel and Linux are two answers to the same question - what should be shared between cores - and the disagreement is about which shared thing you can afford to give up, not about which is faster.
