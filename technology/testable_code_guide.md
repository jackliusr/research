# Testable Code: Designing for Observability and Control

> **Author:** Jack Liu Shurui, Solution Architect  
> **Reviewed:** 2026-12-21  
> **Repository:** https://github.com/jackliusr/research

---

## Table of Contents

1. [Overview: The Gap, The Boundary, The Thesis](#1-overview-the-gap-the-boundary-the-thesis)
2. [What Testability Is](#2-what-testability-is)
3. [The Four Dependencies: Time, Randomness, I/O, State](#3-the-four-dependencies-time-randomness-io-state)
4. [Seams: The Enabling Point Where Behaviour Can Be Replaced](#4-seams-the-enabling-point-where-behaviour-can-be-replaced)
5. [Dependency Inversion in Practice](#5-dependency-inversion-in-practice)
6. [Pure Functions and the Functional Core](#6-pure-functions-and-the-functional-core)
7. [Test Doubles with Precision](#7-test-doubles-with-precision)
8. [Tests as Specification](#8-tests-as-specification)
9. [Test Data: Builders, Mothers and Fixtures](#9-test-data-builders-mothers-and-fixtures)
10. [What the Measures Actually Tell You](#10-what-the-measures-actually-tell-you)
11. [Flaky Tests and the Structural Fix](#11-flaky-tests-and-the-structural-fix)
12. [Testing Code You Did Not Write](#12-testing-code-you-did-not-write)
13. [The Case Against Testability](#13-the-case-against-testability)
14. [A Cymbal Bank Worked Example: Accrual Across Month-End and Cut-Off](#14-a-cymbal-bank-worked-example-accrual-across-month-end-and-cut-off)
15. [Claims Audit](#15-claims-audit)
16. [What Could Not Be Verified](#16-what-could-not-be-verified)
17. [Glossary, Cross-References and The Close](#17-glossary-cross-references-and-the-close)

---

## 1. Overview: The Gap, The Boundary, The Thesis

### 1.1 The Gap in This Repository

This repository has five substantial testing-adjacent guides and none of them addresses the question a developer actually hits: *why can I not write a test for this class?* The existing coverage is thorough on **how tests are run, scheduled, isolated and simulated**, and silent on **how code is shaped so that a test can see it at all**.

| Existing guide | What it owns | Why it does not answer the question |
|---|---|---|
| [test_orchestration_guide.md](test_orchestration_guide.md) (545 lines) | Scheduling, parallelism, environment provisioning, reporting, retries, tool comparison, CI examples | Orchestration assumes a test exists and asks *what runs when*. It cannot make an unobservable decision observable |
| [deterministic_simulation_testing_guide.md](deterministic_simulation_testing_guide.md) (1076 lines) | Running real systems under a simulated, seeded environment; time, network, disk and faults supplied by the simulator | DST *presupposes* the seams this guide is about. A simulator cannot inject a clock into a class that calls the machine clock directly |
| [deterministic_engineering_guide.md](deterministic_engineering_guide.md) | Determinism as a discipline: sources of nondeterminism, containment classes, replay, reproducible builds | Determinism is a property of a whole run; testability is a property of a single unit's boundary. Related, not the same |
| [chaos_engineering_guide.md](chaos_engineering_guide.md) | Deliberately injecting failure into running production-like systems | Applies to the system that is already integrated; says nothing about unit boundaries |
| [bash_script_testing_automation.md](bash_script_testing_automation.md), [shell_testing_frameworks_comparison_guide.md](shell_testing_frameworks_comparison_guide.md) | Shell-script test harnesses and their comparison | Language-specific; the design questions are the same but the answers are not the subject |

Two topics in this guide have **no owner anywhere in the repository**: property-based testing as a technique, and mutation testing as a measurement. They appear here only to the depth the testability argument needs — enough to explain what each one measures that the other does not, not as a treatment of either. Where that depth is insufficient, §10 says so.

### 1.2 The Boundary, Stated Explicitly

This guide owns **design for testability**: the structural decisions that make a unit *observable* and *controllable*. It deliberately does not re-derive:

- **CI tooling, pipelines, test-runner comparisons, sharding, scheduling** → [test_orchestration_guide.md](test_orchestration_guide.md).
- **Deterministic simulation testing** → [deterministic_simulation_testing_guide.md](deterministic_simulation_testing_guide.md).
- **Shell-script testing** → [bash_script_testing_automation.md](bash_script_testing_automation.md) and [shell_testing_frameworks_comparison_guide.md](shell_testing_frameworks_comparison_guide.md).
- **Chaos experiments** → [chaos_engineering_guide.md](chaos_engineering_guide.md).
- **Determinism as an engineering discipline** → [deterministic_engineering_guide.md](deterministic_engineering_guide.md).

### 1.3 The Thesis

**Testability is a property of the code, not of the test suite.**

Code is testable when its decisions can be observed without its surroundings — when the answer to *"what does this do"* does not require a database, a clock, a network and a running application to be present. A test suite written against code that is not shaped this way is not a test suite; it is a set of integration scenarios wearing unit-test clothes, and its shape is dictated by the code, not chosen.

Testability is mostly the result of **four decisions made at design time**:

1. Where **time** comes from.
2. Where **randomness** comes from.
3. Where **I/O** is called.
4. Where **state** is kept.

Almost every "hard to test" complaint traces to one of those four. §3 works through each.

**Second claim, and it is the one that makes this guide unpopular in some rooms: the test double is a symptom, not a goal.** A design that needs fewer doubles is a better design. A test suite full of mocks is a map of the code's coupling — read it and you are reading the architecture's dependency graph, drawn by whoever was forced to mock their way out of it. This guide teaches doubles precisely (§7), shows how to survive without them (§4, §6), and prints the argument against its own thesis at full volume (§13), because the objections are good ones.

### 1.4 How to Read This Guide

§2 is the definition; if you disagree with it, read §13 first. §§3–6 are the design half, §§7–9 the test-writing half, §10 the measures (every number in it is sourced or absent), §11 flaky tests treated as a design finding, §12 legacy code you cannot refactor today, §13 the case against, §14 one worked banking example, §15 the audit of every claim above.

---

## 2. What Testability Is

### 2.1 A Working Definition

> **A unit is testable when a test harness can (a) put it into a specific state, (b) drive one decision through it, and (c) observe the outcome — using only the unit's own boundary, without reproducing its environment.**

The definition is deliberately operational rather than aesthetic. It does not say "decoupled", "SOLID", "clean" or "modular", because each of those words is a claim about a design ideal while testability is a claim about what a harness can physically do. Code can be ugly and testable. Code can be beautifully layered and untestable — a service layer that reads `LocalDate.now()` internally and calls a repository for its calendar rules is a textbook layered architecture and a wall to a test.

### 2.2 The Two Halves: Observability and Controllability

Every testability problem is one of two kinds, and the two are fixed by different moves.

| Half | The question it answers | What is missing when it fails | The design fix |
|---|---|---|---|
| **Observability** | Can I see the result of this decision? | The outcome is a side effect — a row written, a message sent, a field set — and no return value, no accessible state, no recorded call exists to assert on | Return the decision instead of performing it; or accept a collaborator that can record it; or add a test-specific accessor |
| **Controllability** | Can I force this decision down the path I want? | The input is ambient — the clock, the network, a global, a random draw, a config file read at startup — so the test cannot choose it | Make the input a parameter; inject the source |

The asymmetry matters. **Controllability is a design property; observability can often be added.** A test-specific accessor, a spy, a package-private field — all of these are retrofits, and the legacy-code techniques in §12 exist precisely to add observability to code that was never designed for it. Controllability cannot be retrofitted as cheaply: if the date is read inside a private method from the system clock, no accessor will let a test choose it, and the fix is a seam (§4), not a hook.

This is why observability failures usually look like an inconvenience ("I had to make a field package-private") and controllability failures usually look like a redesign ("I had to pass a clock into eleven constructors").

### 2.3 "Has Tests" Is Not "Is Testable"

The two properties are orthogonal, and conflating them hides the expensive half.

| | **Is testable** | **Is not testable** |
|---|---|---|
| **Has tests** | Fast, deterministic, one reason to fail per test. The suite describes the design | Tests exist, but they are slow, order-dependent, environment-bound, and fail for three reasons at once. The suite describes the *environment* |
| **Has no tests** | Recoverable: §12's techniques work, because the seams exist to attach to. This is a scheduling problem | The expensive cell. Every test costs a fixture, a container and a database seed; most teams stop writing them |

The bottom-left cell is the one worth internalizing: **untested testable code is a good position**. Code that was designed with seams can be covered later cheaply. Code without seams cannot be covered cheaply later no matter how much time is allocated, because the missing thing is not time — it is a place to stand.

### 2.4 Why Coverage Does Not Measure It

Coverage measures **what was executed**, not **what was decided**, and it is computed by the same code it is measuring. A line covered by a test that asserts nothing counts identically to a line covered by a test with a precise assertion. This is not a matter of opinion, and it is not a claim about correlation — it is a statement about what the instrument is wired to. §10 gives the sourced evidence on the correlation, including a study that measured it; here the narrower point stands:

- Coverage is a **lower bound on untestedness**: if a line is uncovered, it is definitely untested. That is a valid and useful signal.
- Coverage is **not an upper bound on testedness**: covered, asserted, and correct are three different things, and coverage sees only the first.
- Coverage is **blind to the shape of the code**. A 100%-covered class that reads the clock internally will still be covered at 100% by a test that passes today and fails next month.

A suite can therefore be at high coverage and structurally fragile — passing because the date happens to be right. The fragility is the testability problem, and it is invisible to the coverage tool.

### 2.5 A Testability Checklist

Five questions, answerable in about a minute by reading a class. If more than two fail, the unit will be expensive to test and the fix is in the design, not the test. (1) Where does the date or time come from — a static call inside the method body? (2) Where do non-deterministic values come from — `random()`, `uuid()`, an unseeded sequence? (3) Where is I/O called — directly in the method under decision? (4) Where is mutable state kept — static fields, singletons, registries, caches the unit writes to? (5) What does the method return — `void`, or a value that is not the decision being made?

Question 5 is the one people forget to ask: a `void` method that "does the work" asserts that its outcome is not checkable, and often it is not. Returning the decision is the cheapest high-leverage change in a legacy system — no dependency broken, nothing injected, and the code is observable immediately.

---
## 3. The Four Dependencies: Time, Randomness, I/O, State

These four are the whole of the design half of this guide. Each one is an *ambient input*: a value the code reads from outside its own parameters, which therefore cannot be varied by a caller. Each hides a decision, and the decision is what a test needs to drive.

The pattern is identical in all four cases: **an ambient read inside a method body converts a parameter into a hidden input.** The fix is identical too: move the read to the boundary and pass the value in. What differs is only the vocabulary of the injected form, so the four are treated separately below.

### 3.1 Time: The Canonical Case

Time is the canonical case because every rule in the code is either temporal or not, and the temporal ones are precisely the ones whose correctness is *about dates*. A date rule tested only against today's date is tested against one sample of an enormous input space, and the sample changes every day.

**What the decision looks like.** "Should this transaction accrue today?" "Is the account past maturity?" "Does this window include 29 February?" "Is this payment late?" Every one of these is a comparison against a date or instant. When the comparison value is `LocalDate.now()` inside the method, the decision is real, it is business logic, and it is un-drivable.

**What the injected form looks like.** A clock abstraction in the standard library (Java's `java.time.Clock`, with `Clock.fixed(...)` for a pinned instant), an injected `now` parameter in languages without one (Python, Go, C#) — most ecosystems supply a suitable abstraction and most supply a test implementation.

| Shape | Example | Testability consequence |
|---|---|---|
| Static call in body | `LocalDate.now()` | Untestable. Needs a seam or an override |
| Clock injected, defaulted at wiring | `AccrualEngine(Clock clock)` | Test supplies `Clock.fixed(instant, zone)`; production supplies `Clock.systemDefaultZone()` |
| Time as a plain parameter | `accrue(period, asOfDate)` | Best case: the function is pure and there is nothing to inject |
| Machine time faked globally | Setting the process clock | Works once, fails under parallelism, leaks between tests. §11 |

Prefer a **plain date parameter** to an injected clock wherever the decision is "as of which date". A clock is a *source* of dates; a date is a *value*. Passing the value makes the function pure and removes the dependency entirely — which is the better outcome and, per the thesis, fewer dependencies is the goal. Inject the clock only where the unit genuinely must ask "what time is it now" — a cut-off evaluation, a timeout check, a "today's run" entry point — and then read it once at that entry point and pass the resulting date inward.

**Zones and daylight saving are part of the same decision.** A clock that returns an instant in UTC and a business rule evaluated in a local zone are two different questions. Injecting an *instant* is still not enough if the unit calls `systemDefaultZone()` to convert it; the zone is a second ambient input. Either take the zone as a parameter or fix it at the same seam as the clock.

### 3.2 Randomness

Same shape, different vocabulary. The ambient read is a naive call inside the body: `random()`, `Random.nextInt()`, `UUID.randomUUID()`, `System.currentTimeMillis()` used as a salt, a sequence number from a static counter.

**The split that matters** is between randomness that *must* be unpredictable and randomness that only *appears* to need to be:

- **Must be unpredictable in production** — tokens, session identifiers, cryptographic nonces, jitter. Inject a source (`Supplier<UUID>`, a seeded `Random`, a `RandomSource`) and seed the test implementation with a fixed value. For cryptographic material, do not seed: instead test the *property* (length, alphabet, uniqueness across N draws) and test the unpredictable generator once in a separate test with the real source. Determinism in a test never means "weaken the production generator".
- **Only looks random** — the case identifier on a statement, an idempotency key derived from a timestamp, a trace id. These usually want a *generator* or a monotonic sequence handed in, and the test wants to assert the id is stable across a re-run. An ambient `UUID.randomUUID()` makes idempotency unassertable, because the same logical operation produces a different id each time and the dedupe store cannot be tested for remembering it.

**Sourcing note.** The generators named above (`java.util.Random`, `UUID.randomUUID`) are language-library facilities, not claims about research. The seeded-generator pattern as a testing primitive has a documented origin: QuickCheck (Claessen & Hughes, ICFP 2000) made random generation with a reproducible seed a first-class testing tool. §10.3 covers what that buys. Checked 2026-12-21.

### 3.3 I/O

I/O is where testability is usually *claimed* to be solved by mocking, and it is the one where the ordering of operations matters most.

The distinction is between **the decision** and **the transport**:

- The **decision** is "is this limit breached", "what rate applies", "which fees are chargeable". It is arithmetic and comparison over data. It does not need a network.
- The **transport** is loading that data from a database, calling a service, writing a file. It needs the world.

A unit that does both is untestable for its decision, because the decision is only reachable *through* the transport. The design move is to cut the two apart: the transport stays in an adapter at the edge, and the decision takes its data as parameters. That is not a new idea — it is Cockburn's stated intent for the hexagonal pattern (§5.3), which was written in 2005 expressly so that "the application can be developed and tested in isolation from its eventual run-time devices and databases".

Three practical rules:

1. **Do not call I/O from inside a decision.** Pass in the data. If the decision needs ten fields, pass the ten fields or a value object — not a repository.
2. **Do not call I/O from a constructor.** A constructor that connects to a database makes the object impossible to construct in a test and impossible to construct with a stub. Do the loading at the boundary and hand the loaded value in.
3. **Do not hide I/O behind a getter.** A lazy getter that fetches on first access is the same problem with worse timing: the call happens inside a method the test thought was pure, and it happens on an unpredictable line. Feathers' book devotes a technique to exactly this case (Extract and Override Getter, §12.3).

**Where the I/O boundary belongs:** at the smallest set of places from which a *transaction* can be framed. One repository call that returns a value object is one seam. Six repository calls scattered through one method are six opportunities for a test to be lying.

### 3.4 Global and Static State

The fourth is the one that breaks suites rather than single tests, because it is shared.

**What it hides.** A static field, a singleton, a service locator, a mutable registry, a process-wide cache, a locale or default-timezone setting, an environment variable read at function scope. The decision reads it and, just as often, *writes* it. The write is the dangerous part: the test that runs before yours changes the value, and your test's outcome depends on test ordering — a condition that is invisible in the code under test and invisible in the test.

**The four failure modes of global state in tests:** a **carried-over write** (a test passes alone, fails in the suite — make state per-instance or reset per test, though the real fix is removal); **parallel interference** (tests interact only under concurrency — ownership per test, no shared mutable fixture, Meszaros' *Shared Fixture* pattern, §9.4); a **hidden dependency** (a unit's output changes when an unrelated test ran — inject the state, and the unit stops reading globally); and **initialization order** (a class initializes differently on first versus subsequent use — make initialization explicit, idempotent and injectable).

**The injected form** is a mutable holder passed in — a `Supplier`, an in-memory store, a state object created per test — and the goal is to make the *lifetime* of the state explicit: created by the test, destroyed by the test, owned by nobody else.

**A static cannot be tested from the inside.** This is the hard structural point: if a unit reads a static, no test can vary it, and if a test *writes* the static to control the unit, the test has become the environment and the suite has become order-dependent. The Extract-and-Override family (§12.3) exists to make a static substitutable from test code; it is a cost paid to recover controllability, not a repair of the design.

### 3.5 Two Cases That Are Not Quite Either of the Four

**The ID generator.** A sequence number, a statement reference, a transaction identifier. Its source is neither time nor randomness but **state with a uniqueness requirement** — a counter, a database sequence, a UUID. It is the shared, mutable, uniqueness-constrained case, and it has one extra twist: **tests must not assert on the value, only on the shape**. Asserting "the reference is `STMT-2026-000001`" couples the test to the generator's state and makes the suite order-dependent. Assert instead that the reference is present, unique within the run, and identical on a re-run of the same logical operation. Inject a generator so the *identity* is stable across the re-run — which is the property an idempotency test needs and the reason the ambient `randomUUID()` in §3.2 is a testability problem and not a style preference.

**Configuration read at construction time.** A class that does `this.rate = Config.getRate()` or `this.limit = System.getenv("LIMIT")` in its constructor, or reads its settings from a file it opens lazily, has an input that is fixed before any test can influence it. The consequence is specific: **the object cannot be constructed in two different configurations in the same test run**, so the "threshold just below the limit" test and the "threshold just above" test cannot both exist. It is also the source of the most annoying flake class: a test that passes on the developer's machine (`.env` present) and fails in CI (`.env` absent).

The fix is not "pass the config file path as a parameter" — that just moves the read. The fix is **non-optional constructor parameters for every value the logic reads**: if a rate is an input to a decision, the rate is a parameter of the object that makes the decision. Configuration parsing belongs in a boundary that *produces* those parameters, and that boundary is the thing that reads the file, and it is tested once, separately.

This is also where the honest cost is highest, and §13.2 prints it: a class with nine construction parameters is not a class anyone enjoys reading. That cost is real. The guide's answer is not "always inject everything" — it is "every *decision* input is explicit; transport and wiring are not your concern here". The judgement is about which of the nine are decisions.

---

## 4. Seams: The Enabling Point Where Behaviour Can Be Replaced

### 4.1 The Definition, Verified

The term comes from Michael Feathers, *Working Effectively with Legacy Code* (Prentice Hall, 2004), chapter 4, "The Seam Model". The definition, read from the publisher's own excerpt of that chapter on 2026-12-21:

> "A seam is a place where you can alter behavior in your program without editing in that place."
>
> — Feathers, *Working Effectively with Legacy Code*, ch. 4 (InformIT excerpt, dated 2005-01-21)

The same chapter supplies the companion term. Fowler's bliki entry "Legacy Seam" (dated 2024-01-04, read 2026-12-21) quotes it and attributes both terms to Feathers:

> "Each seam comes with an **enabling point**: a place where you can make the decision to use one behavior or another."

The book's index places seams at pages 30–33 and enabling points at page 36 (verified against the publisher's table-of-contents PDF, read 2026-12-21).

**Why the distinction matters.** The seam is the *location*; the enabling point is the *authority to choose*. A subclass that overrides a method is a seam; the test that constructs the subclass is the enabling point. This pair is the precise instrument for the question "can I test this?" — the question is never "is there a seam somewhere", it is "is there a seam whose enabling point I can reach from test code".

A call to a static function has neither: no seam in the body, and no place from which a test can choose. A constructor that takes an interface has both: the seam is the call through the interface, and the enabling point is the constructor's argument at the call site.

### 4.2 The Kinds of Seam

Feathers' chapter names three kinds, with the enabling point for each. The classification matters because the cost of reaching each is radically different.

| Kind | Mechanism | Enabling point | Typical language | Verdict |
|---|---|---|---|---|
| **Preprocessor seam** | `#define`, `#include`, conditional compilation | The macro definition present at compile time | C, C++, older toolchains | Test code changes the *build*, not the *call*. Cheap to add, expensive to read for the next maintainer |
| **Link seam** | Two implementations of the same symbol; the linker or class loader picks one | The classpath, link line, import resolution | Java (classpath), C/C++, dynamic loaders | Invisible in the source: the choice between test and production lives in a build script, so no reader of the code can see which one is active |
| **Object seam** | A polymorphic call whose target is decided by the object reference | Wherever the reference is passed in or constructed — constructor argument, parameter, factory | All OO languages | The one to design for: explicit, local, readable, no build participation |

Feathers' own verdict on the three, read from the same chapter on 2026-12-21: "In general, _object seams_ are the best choice in object-oriented languages. _Preprocessing seams_ and _link seams_ can be useful at times but they are not as explicit as _object seams_. In addition, tests that depend upon them can be hard to maintain. I like to reserve _preprocessing seams_ and _link seams_ for cases where dependencies are pervasive and there are no better alternatives."

### 4.3 How to Find a Seam in Existing Code

Four searches, in order. Each is mechanical, and each answers a different question.

1. **Find the ambient reads.** Search for the clock, randomness, and static accessors: `now(`, `currentTimeMillis`, `random`, `UUID`, `getenv`, `Config.`, `static` mutable fields. Each hit is a hidden input and therefore a likely place where a seam is missing.
2. **Find the constructors that take collaborators.** A class whose constructor takes interfaces already has seams. Ask whether the *collaborators being passed* are the ones that need varying. If the constructor takes a `Repository` but the logic calls `Clock.systemUTC()` on line 40, the seam exists one parameter away from where it is needed.
3. **Find the calls that reach the world.** Search for the I/O entry points — the HTTP client, the JDBC handle, the file open, the message send. If the call is inside the method that makes the decision, the decision is trapped. If the call is in an adapter that implements an interface the decision sees, the seam is the interface.
4. **Find the enabling point you can reach.** For each candidate seam, ask: from a test, what one line would I write to choose a different behaviour? Feathers' index note that seams are at pp. 30–33 and enabling points at p. 36 is not a coincidence in a book about tactics — a seam you cannot enable from a test does not solve the problem. If the only enabling point is a static setter that must be called before the class loads, the seam exists and is not usable.

Three smells in the answers: every collaborator is a concrete class (no object seams at all); the seam is reachable only by a test that sets a static (the enabling point is global, so tests will interfere); the method returns `void` and the outcome is a write (§2.2's observability failure).

### 4.4 What a Seam Is Not

A **test hook** (`@VisibleForTesting` setter) is not a seam: an enabling point with no alternate behaviour behind it, costing a production member permanently — sometimes the right pragmatic choice (§12), never a design. A **mock** is not a seam either; a mock (§7) *uses* a seam, and the seam is the interface plus the enabling point. And a **dependency injection framework** does not "give you seams": the container is machinery for wiring, and the boundary is the interface.

---
## 5. Dependency Inversion in Practice

### 5.1 Injection Is a Consequence, Not a Goal

The sequence of reasoning in this guide runs in one direction, and reversing it causes most of the ceremony people complain about in §13.2:

1. The unit makes a decision that depends on something outside itself.
2. For a test to drive that decision, the something must be replaceable at a boundary.
3. A boundary that a test can reach is an **object seam with a reachable enabling point** (§4).
4. The enabling point is almost always a parameter — which means the collaborator arrives from outside.
5. Arriving from outside is what "dependency injection" *means*. It is a consequence of steps 1–4, not a technique applied for its own sake.

Read the other way round — "apply dependency injection to improve testability" — and you get classes with four interfaces, none of which a test ever varies, because nobody asked which decisions were hidden. The testability question is never "is this injected?" but "which inputs are environment and which are parameters?" A class can be fully injected and still untestable (it injects a repository, then reads the clock inline), and a function can be fully testable with no injection at all (it takes three values and returns one).

### 5.2 Three Ways to Supply a Collaborator

| Style | How it works | Testability | Cost |
|---|---|---|---|
| **Constructor injection** | Collaborators are constructor parameters, fixed for the object's life | Best: the object cannot exist in a half-configured state; a test constructs exactly the configuration it tests | The largest signature; painful when a class accumulates ten collaborators — a symptom of too many responsibilities, not of injection |
| **Field/setter injection** | Collaborators are assigned after construction, by a setter or by the framework | Weaker: the object can be constructed without them; a test can forget to set one and get a null at runtime mid-decision | Mutable wiring; the object is temporarily invalid, which is a state nothing should be in |
| **Framework container** | The container resolves and injects by type or name | Testability depends entirely on whether the container can be driven from a unit test — in many setups it cannot, and the test becomes a container-boot test | Fastest to wire at scale; the slowest to test if the container is only bootable as a whole |

**The judgement, not a verdict.** Constructor injection is not universally right. It is right when the object's collaborators are its identity. Setter or field injection is defensible when a collaborator is genuinely optional or when an existing framework owns construction. A container is the correct answer in a large application with hundreds of wired components, where manual wiring is a maintenance burden and booting the container in a test is a cost the team has accepted and measured. What is *not* defensible is choosing a container and then discovering that no unit can be constructed without it — that is a testability decision made by accident.

The trade-off to write down at design time: **constructor injection makes the seam visible and the enabling point local; a container makes both invisible and reachable only through configuration.** Visible is better for a unit you intend to unit-test. Invisible is better for the ninety components you are never going to unit-test and only need to wire.

### 5.3 Ports and Adapters, as It Applies to Testability

The pattern's origin is verified: Alistair Cockburn, *Hexagonal Architecture (Ports & Adapters)*, HaT Technical Report 2005.02, dated 2005-09-04, v0.9 — read at Cockburn's own site on 2026-12-21. The alternative name in the paper is "Hexagonal Architecture".

The **stated intent** is worth reading in the author's words, because it is a testability argument and not an architecture-fashion one:

> "Allow an application to equally be driven by users, programs, automated test or batch scripts, and to be developed and tested in isolation from its eventual run-time devices and databases."

And the opening line of the paper is an even more direct statement of this guide's thesis, written in 2005:

> "Create your application to work without either a UI or a database so you can run automated regression-tests against the application, work when the database becomes unavailable, and link applications together without any user involvement."

The paper is explicit that its two motivating problems — business logic entangled with the UI, and logic entangled with the database — are "caused by the same error in design and programming: the entanglement between the business logic and the interaction with external entities." It also names, as an adapter on the database port, "an adapter to a 'mock' database, one that sits in memory" — the pattern was designed with an in-memory substitute in mind from the start (§7.5).

**The shape, stripped of the hexagon drawing:**

- The application core makes decisions. It talks to the outside only through **ports** — interfaces whose protocol is defined by *the purpose of the conversation*, not by the technology on the other side (the paper's words: "The protocol for a port is given by the purpose of the conversation between the two devices").
- **Adapters** convert between the port's interface and a specific technology: HTTP, SQL, a file, a queue, a test harness.
- **Nothing about the port mentions the adapter.** A port named `InterestCalendarPort` with a method `isBusinessDay(LocalDate)` is the shape. A port named `OracleInterestCalendarDao` with `selectHolidayFlagFromCalTable` is not a port; it is a leak wearing an interface.

**Why this is testability and not architecture decoration:** a port that describes a conversation can be implemented by an in-memory double in one paragraph, and the core can be exercised without any of the adapters. That is exactly the property §1.3 calls "its decisions can be observed without its surroundings". The pattern's contribution to *this* guide is the discipline that the interface describes the *conversation's purpose* — which is the property that makes the substitute cheap to write and hard to get wrong.

**What this guide does not claim.** The pattern is not mandatory, not the only way to get seams, and not evidence that a hexagon of directories improves a codebase. A single interface at a single boundary is the same idea at a smaller scale, and §13 argues that a codebase can be over-ported.

### 5.4 A Test for Whether the Boundary Is Real

One question, applied to an interface: **could a competent developer who has never seen the production adapter write a correct in-memory implementation from the interface alone?** If yes, the port describes a conversation and the seam is real. If no — if the interface returns a framework type, or its method names recite SQL, or its contract depends on the transaction semantics of a specific database — the substitute will be wrong in ways only integration tests will find, and the boundary is decorative.

Three leaks that pass for ports: a **technology type in the signature** (the double must reproduce the framework's type, not the domain's); **technology semantics in the contract** ("returns rows locked with SELECT FOR UPDATE" — no in-memory substitute can honour it, so the test proves nothing about production); and **one method per query** (`findByAccountAndDate`, `findByAccountAndDateAndStatus`), which makes the interface a query log rather than a conversation — the most expensive of the three, because a fake that throws `UnsupportedOperationException` on the sixth method is a fake that has told you the design is a database wrapper.

---

## 6. Pure Functions and the Functional Core

### 6.1 The Attribution, Verified

The pattern name is **"Functional Core, Imperative Shell"**, from Gary Bernhardt's screencast of the same name on Destroy All Software, published **2012-07-12** (verified on the publisher's own page, read 2026-12-21). The screencast's own description states the structure and one of its consequences directly:

> "This functional core is surrounded by a shell of imperative code: it manipulates stdin, stdout, the database, and the network, all based on values produced by the functional core."
>
> "This design has many nice side effects. For example, testing the functional pieces is very easy, and it often naturally allows isolated testing with no test doubles."

That last sentence is the thesis of this guide stated in 2012 by someone else: **isolated testing with no test doubles**. The pattern is therefore not a coding style preference; it is the most direct route to the second claim in §1.3.

### 6.2 What a Pure Function Buys a Test

A pure function's output is determined by its arguments, and it changes nothing outside itself. Four consequences follow, and each removes a specific test cost.

| Property | What it removes from the test |
|---|---|
| **Deterministic in its arguments** | No clock, no seed, no environment. The test's input *is* the input |
| **No side effects** | No fixture to set up, no teardown, no state to reset, no ordering constraint |
| **No collaborators** | No doubles. The "fewer doubles is better" claim in §1.3 becomes achievable rather than aspirational |
| **The whole result is the return value** | One assertion target; the outcome is observable by construction (§2.2) |

A pure function also composes: a decision built out of pure functions is tested by testing the parts and the composition separately, and a failure localises. And it is repeatable under parallel execution because it holds no state — which is the structural answer to a large class of the flakes in §11.

**The practical test:** if a function can be moved to a static method or a module-level function with no arguments other than its inputs and no calls out, it is pure and needs no harness. That is the shape to aim for in anything that computes a number, a rate, a date adjustment, a fee, a limit, an eligibility decision.

### 6.3 The Imperative Shell

The shell does the four things §3 lists: it reads the clock, calls the network and the database, and holds the state. It is small, it is not unit-tested in the strict sense, and it is thin enough to be covered by a handful of integration tests. Bernhardt's own summary of the benefit is that "it also leads to an imperative shell with few conditionals, making reasoning about the program's state over time much easier" (same source).

The shell's job, precisely:

1. **Gather** inputs: read the clock once, load the data, read the configuration.
2. **Call the core** with those values.
3. **Act** on the returned value: write, send, log, post.
4. **Repeat** — the shell is a loop or a request handler; the core is called per step.

The discipline that makes this work is that **the core never calls the shell**. The dependency arrow points inward only. If a core function needs a value, the shell passes it; if the core needs to know whether an operation succeeded, the result *is* the return value and the shell decides what to do about it. The moment the core calls a repository, the core is a shell and the pattern has been abandoned.

### 6.4 Where the Pattern Is a Poor Fit

This guide does not sell the pattern as universal. Four places where it costs more than it returns:

| Situation | Why the pure core does not fit | What to do instead |
|---|---|---|
| **The decision *is* the I/O** | A retry policy, a pagination loop, a streaming transform whose correctness is in the sequence of calls | Test the interaction through a seam with a recording double; the "decision" is the call sequence |
| **Performance-bound code that mutates in place** | Array-in, array-out copies at hot-path scale change the latency profile | Keep the mutable kernel, extract the decision into predicate functions that are pure, test those |
| **Stateful protocols** — connection handshakes, session state machines, cursor management | The core's output depends on the previous step's internal state, not just its arguments | Model the state explicitly as a value passed in and returned (a state value plus an event to a new state value), which is pure again |
| **Code that is already a thin adapter** | A controller whose entire body is argument parsing and a call | There is no core to extract; test it once end-to-end and do not unit-test the translation |

The pattern's failure mode is the same one §13 describes for abstraction in general: a team extracts a "core" that contains no decisions, and a shell that contains all of them, because the authors mistook *moving code* for *separating concerns*. The test for whether the split is real is whether the core can be tested with zero doubles. If the core still needs a mock, the I/O did not move.

**A second honest limitation:** pure functions make *decisions* cheap to test and *integration* no easier at all. A system of perfect pure cores with broken wiring between them passes every unit test; the shell has to be tested too, less often and less precisely.

---

## 7. Test Doubles with Precision

### 7.1 The Taxonomy, Verified

The five-way taxonomy is Gerard Meszaros', from *xUnit Test Patterns: Refactoring Test Code* (Addison-Wesley, 2007). Verified on 2026-12-21 against the author's own pattern catalogue at xunitpatterns.com, where the "Test Double" chapter lists these variations (page generated 2011-02-09; pattern pages last modified 2003–2007): **Test Stub, Test Spy, Mock Object, Fake Object, Dummy Object**. The book's own page references in the site's text are p. 522 for Test Double and p. 728 for Dummy Object.

Meszaros' definition of the parent term: a Test Double "doesn't have to behave exactly like the real DOC; it merely has to provide the same API as the real one so that the SUT thinks it is the real one" — where DOC is Meszaros' term for *depended-on component* and SUT for *system under test*.

| Double | Meszaros' definition (site, read 2026-12-21) | What the test asserts | Verification style |
|---|---|---|---|
| **Dummy** | "We pass an object that has no implementation as an argument of a method called on the SUT" | Nothing — the object exists to satisfy a signature | Neither |
| **Stub** | "We replace a real object with a test-specific object that feeds the desired indirect inputs into the SUT" | The SUT's state after being fed those inputs | State |
| **Spy** | "Use a Test Double to capture the indirect output calls made to another component by the SUT for later verification by the test" | The recorded calls, asserted after the fact | Interaction, but asserted post-hoc |
| **Mock** | "Replace an object the SUT depends on with a test-specific object that verifies it is being used correctly by the SUT" | Whether the expected calls happened, enforced during the run | Interaction, asserted by the double itself |
| **Fake** | "Replace a component that the SUT depends on with a much lighter-weight implementation" | Behaviour, via a working-but-simpler implementation | State |

### 7.2 The Difference That Matters: State vs Interaction

The taxonomy is five names for a two-way split, and the split is the one that changes what your tests will tell you.

- **State verification** asks: *after the call, does the world look right?* The double's own call log is irrelevant. You assert on the SUT's output or the double's resulting state.
- **Interaction verification** asks: *during the call, were the right messages sent?* The state may be exactly right and the test still fails, because the collaboration was wrong.

**State verification tells you what the code did. Interaction verification tells you how it did it** — which is the reason §7.6 treats interaction assertions as the fragile choice. Meszaros' own site warns about this in the Test Double chapter: excessive use of test doubles "can result in Fragile Tests as a result of Overspecified Software" (his linked patterns, read 2026-12-21).

**The pragmatic rule** this guide recommends, not as dogma: assert on **state** wherever a state exists to assert on; use **interaction** verification only when the interaction *is* the requirement — that is, when the only correct observable outcome is that a message was sent. Sending a payment instruction is the second category; computing an accrued amount is the first. §14's worked example is in the first category throughout, which is why its tests need almost no doubles.

### 7.3 The Two Schools

The distinction was drawn by Martin Fowler in "Mocks Aren't Stubs". The article's publication history, read from the page on 2026-12-21: **first published 08 July 2004; significant revision 02 January 2007**, where the revision split "state-based versus interaction-based testing" into two separate axes — "state versus behavior verification" and "classic versus mockist TDD" — and aligned the vocabulary with Meszaros' book.

Fowler's own terms are **classical** and **mockist**. The geographic pair **"Chicago school" / "London school"** is in wide community use for roughly the same split; this guide could not verify a first-party origin for the geographic naming and records it as unverified in §15 and §16. Where the two are used here, they mean Fowler's classicist and mockist styles.

| | **Classical (Chicago)** | **Mockist (London)** |
|---|---|---|
| **Unit of test** | A behaviour, often several real objects collaborating | One object, with its collaborators replaced |
| **Doubles used for** | Only the awkward boundaries — time, external services, the database | All collaborators of the object under test |
| **What it assumes** | Real collaborators are cheap enough to construct and trustworthy enough to include; the test should exercise the whole behaviour | The object's *interaction* with its collaborators is part of the specification; the collaborators' own tests cover their behaviour |
| **Strength** | Less coupling to implementation; tests survive refactoring of the collaboration | Precise failure localisation; design pressure outward-in; catches "wrong message sent" defects |
| **Weakness** | A failure may be in a collaborator the test did not intend to test; harder to drive new design from the outside | Tests break when the collaboration changes even if behaviour is identical; suites full of doubles encode the call graph |
| **Meszaros' caveat, applied** | Fewer overspecified tests | Higher risk of Fragile Tests from Overspecified Software |

**Fowler does not declare a general winner, and neither does this guide.** He states his own position and its limits in one paragraph, read from the page on 2026-12-21: "although I'm still a convinced classicist, I'd rather present both arguments as fairly as I can so you can make your own mind up." His stated purpose for the article is "to point out these differences and to lay out the trade-offs between them". The choice is a statement about what you believe the specification of a unit *is*: its outcomes (classical) or its collaborations (mockist). Both are coherent. What is not coherent is using mockist-style interaction assertions throughout and then complaining that every refactor breaks the suite — that is the trade-off, not a surprise.

### 7.4 When a Fake Beats a Mock

A fake is a working, simpler implementation — an in-memory map where production has a table, an in-memory queue where production has a broker. Four situations where the fake is the better choice:

1. **The real thing has state the test needs to see.** A fake that accumulates rows lets the test assert "one row was written, with this value". A mock would have to be told to expect `insert(...)` and can only check the call, not the accumulated row.
2. **The test needs to call the collaborator back later.** Reading back what was written — a round trip through the same fake — is trivially supported by a fake and awkward in a mock (you must program the return value of the read you are about to assert against).
3. **Many tests share the same substitute.** A fake is written once and reused; a mock's expectations are per-test and per-call. Fowler's article makes this point as part of mockist/classical fixture setup: mockists set up expectations during setup, classicists create state.
4. **The interaction is not the requirement.** If the requirement is "the accrual is 31.00", the test should assert 31.00 — the fake makes the assertion possible without specifying the call sequence.

### 7.5 When a Hand-Written Fake Is Worse Than the Real In-Memory Implementation

The trap: a hand-written fake that reimplements the production logic *badly*, so the test passes against the fake and fails against reality. Signs the fake has gone wrong:

| Symptom | What it means |
|---|---|
| The fake has conditionals that mirror the SUT | You are testing the fake's copy of the logic. Move the logic to the core and the fake to a store |
| The fake throws on methods the production adapter implements | The interface is a query log (§5.4), and the fake is telling you |
| Tests pass and production fails on the same case | The fake's semantics differ from the adapter's — often on ordering, nullability, or transaction visibility |
| The fake is longer than the adapter | The substitution costs more than the thing it replaces |

**Meszaros' warning, which is the one to keep:** because a test double tests the SUT "in a different configuration from that which will be used in production", you "really should have at least one test that verifies it works without a Test Double" (Test Double chapter, read 2026-12-21). That is the governing rule for every double in this section: **one test at the real boundary, somewhere, for every fake the suite depends on.** Without it, the fake is an unverified assumption about the production adapter, and the suite is a set of green lights wired to a parallel universe.

There is also a legitimate case for *using a real implementation* instead of an in-memory one: Cockburn's own paper names "an adapter to a 'mock' database, one that sits in memory" as a first-class adapter for the database port, and for many SQL-affine designs the honest in-memory substitute is an embedded database rather than a hand-written map. The trade-off is speed and simplicity versus fidelity: a hand-written fake is fast and faithful to the port's contract only if the contract is behavioural; an embedded database is slower and faithful to the *SQL* the adapter uses, which is the part the port is supposed to be hiding.

### 7.6 What Not to Mock

Five things this guide does not mock: **values** (the domain objects the decision operates on — they have no behaviour to stub, and a "mock order" is a fixture with extra steps; construct it or use a builder, §9.1); **the type you are testing** (mocking the SUT means the test verifies the mock, and if you cannot construct the SUT, fix the constructor, §3.5); **strings, numbers and collections** (no boundary to cross; pass a literal); **a static you control** (you are papering over a design problem and hiding it in the test; inject it, §3.4); and **the interface you just created for the test** (if the only production implementation is the test one, the seam has no production consumer — ask what conversation the interface describes, §5.4).

---
## 8. Tests as Specification

### 8.1 What a Test Is For

A test is a statement in a language that costs money to write: *given these conditions, this decision produces this outcome, and nothing else needs to be true for that to hold.* Everything in this section is a consequence of that sentence, and the operative clause is the last one — **"nothing else needs to be true"**. A test that requires the environment to cooperate is not specifying the code; it is specifying the environment.

The property to aim for is that a reader who has never seen the code under test can read the test and tell you what the code promises. That is achievable without a style guide and impossible without isolation.

### 8.2 Naming

| Pattern | Example | Why it works |
|---|---|---|
| Behaviour in domain terms | `accrual_spans_month_end_without_resetting` | Names the rule, not the method |
| Condition and outcome in the name | `valueDate_rolls_past_weekend_to_monday` | A failure report reads as a sentence |
| `should`-form, or a plain assertion | `charges_no_fee_below_threshold` | Both fine; pick one and stay with it |
| Avoid | `testAccrue1`, `testCalculate_2`, `testTheBugFromTuesday` | Nothing to read; the number encodes nothing; the ticket number is not a specification |

The name matters more than it looks because **a failing name is the whole failure report** under a build that only says "test failed". `testAccrue3` in a red build produces a debugging session; `cutoff_at_1700_rolls_to_next_business_day` produces a fix. This is also why renaming matters when a test starts covering a narrower rule than it used to: the test names in §12's characterization process get revisited as understanding of the code grows, which is Feathers' own experience of the practice ("I end up revisiting the names of my tests often as I build up understanding of the code I'm exercising", 2016-08-08, read 2026-12-21).

### 8.3 Arrange–Act–Assert

The four-phase structure (Meszaros' *Four-Phase Test*: fixture setup, exercise, verify, teardown — referenced throughout the xunitpatterns catalogue) collapses in practice to three visible blocks, which is the point: the reader should be able to find them by eye.

```
// arrange — the conditions
Account account = Account.withBalance("10000.00").on(2026-03-01);
// act — exactly one call
Accrual accrual = engine.accrueFor(account, Period.of(2026-03-01, 2026-04-01));
// assert — the decision
assertEquals(new BigDecimal("31.00"), accrual.amount());
```

Two rules that do the work:

- **One call in the act block.** Two calls in the act block means you are testing a sequence and you no longer know which call produced the outcome. Sequences belong in their own test, where the second call is the act and the first is arrange.
- **No assertions in the arrange block.** An assertion during setup is a test failing for a reason it did not intend to test; if setup is wrong, that is a fixture bug, not a code defect. (A check that setup succeeded — a guard — is acceptable in a helper, and the guard must fail loudly with a setup message, not an assertion about the SUT.)

### 8.4 One Reason to Fail

**A test that can fail for two different reasons tells you nothing when it fails.** This is the most profitable rule in the section, and the one most often broken by the tests that look most thorough.

| Bad test | Two reasons it can fail | The fix |
|---|---|---|
| One method with 12 assertions over 12 fields | Any of 12 fields | Split into one behaviour per test, or assert on a single value object |
| Setup via the code under test | Setup broke, or the decision is wrong | Build the fixture directly, not via the SUT |
| Test asserts both the value *and* the call sequence | Behaviour changed, or collaboration changed | Assert one; the other is a different test |
| Test asserts "no exception" | Any exception anywhere in the code path | Assert the returned value |
| Test asserts a list equals a hard-coded list of 30 rows | Any row | Assert the property that matters, or the rows you care about |

The reason this rule keeps paying is diagnostic. A suite where every failure localises to a single rule can be run without a debugger; a suite where every failure is "something in this 80-line test" can only be debugged by re-execution.

**Where the rule is violated for a legitimate reason.** An integration test that asserts a whole document is *supposed* to fail for many reasons — that is what it is for. The rule applies to the tests that are supposed to localise, and the honest way to apply it is to say which tests those are. A test named `end_to_end_posting_matches_golden_file` is not failing the rule; it is a different kind of test with a different contract.

### 8.5 No Shared Mutable Fixtures

A shared fixture is state that two tests both touch: a static instance, a class-level field initialized once, a database row created in `@BeforeAll`, a temp directory reused across tests. It is the single most productive source of order-dependent failures.

| Approach | Isolation | Cost | Use when |
|---|---|---|---|
| **Fresh fixture per test** | Total | Construction cost per test; acceptable for values and in-memory objects | Default for unit tests |
| **Immutable shared fixture** | Total, because nothing can write to it | None worth mentioning | A constant input table — the correct form of "shared" |
| **Read-only DB seed per test transaction, rolled back** | High | Requires transaction control in the harness; fails if the SUT commits | Integration tests |
| **Mutable shared fixture, reset in setup** | Depends on the reset being complete | The reset is the bug source; a missed field leaks between tests | Only when construction is genuinely expensive |

The distinction that resolves most arguments: **sharing an immutable value is free; sharing a mutable object is a defect waiting for a scheduling change.** §11.3 shows what it looks like when the schedule changes.

### 8.6 Determinism as a Test Property

A test must produce the same verdict from the same code and the same inputs, on every run, in any order, under any parallelism. This is not a nice-to-have; it is what makes the verdict information. Five sources of a non-deterministic test, each with the structural fix (the flake analysis is §11):

| Source | Structural fix |
|---|---|
| Time read inside | Inject it (§3.1) |
| Randomness | Inject a seed or fixed source (§3.2) |
| Network | Replace at the seam; one real-boundary test elsewhere (§7.5) |
| Order dependence | Own your state (§8.5) |
| Concurrency in the test itself | Test the serialisable unit, or use a deterministic scheduler; do not use sleeps (§11.2) |

### 8.7 The Two-Reason Failure as a Design Signal

There is a diagnostic use for §8.4: **when you cannot write a test with one reason to fail, that is a fact about the code, not about the test.** A method that writes three tables and sends two messages has one reason for each of five effects; any test of it fails for whichever of the five broke, and no test-side care will localise the failure. The fix is in the code — return the decisions, move the effects to a shell (§6.3). The test suite is a *reader* of the design: when the suite needs surgery to be readable, the design is what needs the surgery.

---

## 9. Test Data: Builders, Mothers and Fixtures

Test data is where test suites quietly acquire coupling to production schemas. Four patterns, in ascending order of coupling risk.

### 9.1 Builders and Factory Functions

A **builder** constructs a valid instance with sensible defaults and lets a test override exactly the fields it cares about:

```
Account account = anAccount().withBalance("10000.00").withRate("0.0365").build();
```

A **factory function** is the same idea without the fluent chain — a module-level function with default arguments returning a value. Its advantage over a builder is that it is plain code: no class hierarchy, no reflection, no magic, and it reads the same in any language with default parameters. For most test suites the factory function is the better default; the builder earns its extra machinery when a test needs to specify many fields across a chain.

**The property that makes builders work** is *irrelevance by default*: the test names the three fields it cares about, and the remaining thirty are filled with valid values the test never mentions. A test written this way survives a schema change — a new required field gets a default in the builder, and no test changes. This is the opposite of a constructor call listing all thirty fields, which is why builders exist.

**The trap** is a builder whose defaults are *arbitrary*: a negative balance, a rate of zero, a date in the past. Every test then has an implicit dependency on a default nobody reads. Defaults should be the boring, plausible, valid case, and the builder should be tested like production code, because a wrong default makes an entire suite wrong in the same direction.

### 9.2 Object Mothers

An **object mother** is a factory that returns *named, familiar* example objects — "John, hired last week", "Heather, ten years' service" — rather than parameterised ones.

Attribution, verified: Martin Fowler's bliki entry "Object Mother", dated **2006-10-24**, read 2026-12-21. Fowler states the origin explicitly:

> "Object Mother is just a catchy name for such a factory. The name was coined on a Thoughtworks project at the turn of the century and it's catchy enough to have stuck."

He attributes no individual, and points to a paper by **Peter Schuh and Stephanie Punke** written "for XP Universe" for the fuller treatment (read on Fowler's page; the paper itself was not read — see §16). So the honest attribution is: *name coined on a Thoughtworks project, documented in a contemporaneous XP Universe paper by Schuh and Punke, popularised by Fowler's bliki entry.*

**Fowler's own criticism, and it is the same one this guide makes about fixtures:** "there's a heavy coupling in that many tests will depend on the exact data in the mothers. As a result it's tricky should you want to change that standard data for any reason." That is the trade: object mothers give a team a shared vocabulary ("take Heather and make her go off sick two months ago") at the cost of a hidden dependency between tests that mention Heather and the one definition of Heather. It is a reasonable trade for a small set of well-known fixture objects, and an unreasonable one for a large one.

### 9.3 Fixture Files: A Coupling to the Schema

A fixture file — a JSON document, a CSV, a database dump — loaded as the test's world is convenient and is the riskiest form of test data in this list, for one structural reason: **the file encodes the production representation of data, and therefore the test is coupled to the schema rather than to the domain.**

| Consequence | Example |
|---|---|
| A column rename breaks tests unrelated to the change | `account_balance` → `balance` fails 40 tests, none of which are about balances |
| The file becomes a de facto specification nobody reviews | Adding a column is a schema change; adding it to the fixture is a test change with no review |
| The file is loaded *via* the code under test | The fixture becomes a test of the parser, accidental and unasserted |
| The file diverges from the contract | An unrelated field's type changes; tests still pass because nothing asserted it; production breaks |

Three rules that keep a fixture file honest:

1. **Loading the fixture must not go through the unit under test.** Load it with plain code, into a value object, and pass the value in. If the loader is the code under test, every test now asserts on the loader (§8.4).
2. **Assert on the fields the test is about, not the whole document.** A whole-document assertion turns every future field into a failure (§8.4's 30-row problem).
3. **Keep the fixture file derivable.** If the fixture is generated from a builder, the schema coupling lives in one place. If it is hand-maintained, it will agree with production by luck.

For the migration perspective on this coupling — a fixture file is a snapshot of one side of a schema conversation — see [schema_evolution_data_drift_guide.md](schema_evolution_data_drift_guide.md), and for the data-side discipline generally, [data/data_pipeline_guide.md](data/data_pipeline_guide.md).

### 9.4 Meszaros' Vocabulary for What Actually Goes Wrong

Four of Meszaros' pattern names are worth knowing because they are the vocabulary for arguing about test data in review (names read from the xunitpatterns catalogue, 2026-12-21): **Shared Fixture** (state reused across tests, §8.5), **Obscure Test** (intent hidden by its setup — the 30-field constructor in §9.1), **Fragile Test** (breaks on a change that does not alter behaviour — interaction assertions, §7.2), and **Overspecified Software** (production code shaped to satisfy tests' expectations of how it works — mockism's cost, §7.3).

Meszaros' own site links **Shared Fixture** and describes the payoff of removing it in a sidebar about replacing a database with in-memory hash tables behind a persistence interface, where the project's tests ran "50 times faster" (read 2026-12-21). That figure is the pattern author's own reported case study, not a benchmark.

---

## 10. What the Measures Actually Tell You

### 10.1 Coverage and Its Limits

Coverage computes, mechanically, which statements, branches or conditions were executed by the suite. Three limits follow from that definition and none of them depends on research:

1. **Coverage cannot see assertions.** A line executed by a test with no assertion is counted the same as a line executed by a test with twelve.
2. **Coverage cannot see correctness.** Code can be fully covered and wrong.
3. **Coverage cannot see testability.** A class reading the system clock is covered at 100% by a test that passes today; the coverage report is identical to the one for the same class with an injected date.

The **empirical** question — does coverage correlate with a suite's ability to detect faults? — was studied, and the guide cites the study rather than asserting an answer. Inozemtseva and Holmes, "Coverage is not strongly correlated with test suite effectiveness", *Proceedings of the 36th International Conference on Software Engineering* (ICSE 2014), pp. 435–445, DOI `10.1145/2568225.2568271`; publication date 31 May 2014. Their reported finding, as read from the paper's abstract-level summary and the paper's opening sections on 2026-12-21: **a low to moderate correlation between coverage and effectiveness when the number of tests in the suite is controlled for, and stronger forms of coverage do not provide greater insight into effectiveness.** The practical reading — that coverage identifies under-tested areas but does not establish that a suite is effective — is the conclusion drawn in the secondary summary of the paper by Adrian Colyer's *The Morning Paper* (2014-10-21, read 2026-12-21).

**What this guide takes from it, and what it refuses to take.** Taken: coverage is a **useful lower bound on untestedness** and a **poor target** — chasing a percentage produces tests for code that is easy to execute, which is rarely the code that contains decisions. Refused: any specific number as a goal. This guide states no coverage threshold, because no source cited here establishes one, and a threshold is a policy choice made by a team in its own context — not a finding.

**Named limitation of the evidence.** The study's effectiveness measure was itself computed with mutation analysis, so the paper establishes that coverage is a poor proxy for *that* measure; it does not establish that mutation score is the right measure of correctness. Both are proxies. The audit in §15 records this.

### 10.2 Mutation Testing: What It Measures That Coverage Does Not

Mutation testing seeds small artificial faults into the code — flip a comparison, negate a condition, replace a constant — and runs the suite. If the suite fails, the mutant is **killed**; if the suite passes, the mutant **lived**. The mutation score is the proportion killed.

Verified at source: PIT (pitest.org, read 2026-12-21), the Java mutation-testing tool, describes the mechanism in its own words — "Faults (or mutations) are automatically seeded into your code, then your tests are run. If your tests fail then the mutation is killed, if your tests pass then the mutation lived", and "The quality of your tests can be gauged from the percentage of mutations killed." Its own statement of *why* it exists is the clearest short answer to the coverage question in §10.1:

> "Traditional test coverage (i.e line, statement, branch, etc.) measures only which code is **executed** by your tests. It does **not** check that your tests are actually able to **detect faults** in the executed code. It is therefore only able to identify code that is definitely **not tested**."

The academic survey of the technique is Yue Jia and Mark Harman, "An Analysis and Survey of the Development of Mutation Testing", *IEEE Transactions on Software Engineering* 37(5):649–678, 2011 (volume, issue, pages and year verified via the journal's citation record and the DOI `10.1109/TSE.2010.62`, read 2026-12-21; the DOI's online-first date is 2010, the issue year 2011 — cited here as 2011).

**What mutation testing tells you that coverage cannot: whether your assertions are strong enough to detect a change in the behaviour you executed.** That is a genuinely different question, and it is the one that closes the "covered but not asserted" gap in §10.1.

**What it does not tell you.** It does not tell you the code is correct — a suite can kill every mutant of a wrong specification and still be wrong, because mutations test the suite against the *existing* code, not against the requirement. It does not tell you the design is testable — a 100%-mutation-covered class that reads the clock internally is still untestable, for all the reasons in §3. It is expensive: seeding a mutant per statement and running the suite per mutant is a cost multiplier the tool can reduce but not remove, and PIT's own claim that it can "analyse in minutes what would take earlier systems days" is a vendor claim about its own performance, flagged as such in §15. And its own score is a proxy: as noted in §10.1, a study that uses mutation score as its effectiveness measure is measuring the relationship between two proxies.

This guide states **no mutation-score threshold**. A team that adopts mutation testing is choosing a feedback signal and paying for it per run; the right threshold depends on the suite's runtime budget, which is a local fact.

### 10.3 Property-Based Testing, and When It Replaces Example Tests

An example test asserts one input produces one output. A **property** is a statement about *all* inputs — "the accrued amount is never negative", "round-tripping an account through serialize and deserialize yields an equal account", "the sum of accrual over a period equals the sum over its split sub-periods" — and a property-based tool generates inputs and looks for a counterexample.

Verified origin: Koen Claessen and John Hughes, "QuickCheck: a lightweight tool for random testing of Haskell programs", *ICFP '00 — Proceedings of the fifth ACM SIGPLAN international conference on functional programming*, pp. 268–279, published 1 September 2000, DOI `10.1145/351240.351266` (verified via ACM Digital Library and the Chalmers research record, read 2026-12-21). The paper describes the tool as formulating properties of programs as code and checking them against randomly generated inputs, and reports the failure mode of "Arguments exhausted after 64 tests" when a precondition filters too much — i.e. that the generator's distribution is part of the specification.

**When a property is better than an example:**

| Situation | Why the property wins |
|---|---|
| The input space is large, structured, or has invisible edges | You cannot enumerate it; the generator can sample it |
| A conservation or invariant rule exists | "Debits equal credits", "no negative balance without overdraft" — one property covers thousands of examples |
| The same rule is implemented twice (legacy and replacement, or fast path and slow path) | Equivalence property: same input, same output — §12.5 |
| The example is easy but the edge is hard | 29 February, month-end, leap year, zero balance, maximum limit |

**When an example is better:**

| Situation | Why the property is worse |
|---|---|
| The requirement *is* a specific number | "Accrual for March on S$10,000 at 3.65% ACT/365 is 31.00" is a specification, not an invariant. A property that says "accrual is a linear function of principal" is true and does not tell you it is 31.00 |
| The rule is a disclosed-to-customer calculation | The exact figure is the promise; pin it |
| Generators do not exist for the input domain cheaply | Writing a generator for a valid business calendar is a project; the example takes ten minutes |
| The failure needs a human to read a document | A counterexample that is a 40-line JSON object is not obviously a simpler story than a named example |

**The working combination** — and this is the only recommendation this guide makes about PBT: **use property-based tests for the invariants and edge cases, and keep example tests for the specific figures you are contractually owed.** The property finds the case you would never have thought to write; the example pins the number your specification states. Neither replaces the other, and the framing that they compete is a mistake. This section states what PBT *is* because testability (§2) is what makes it *applicable*: a property over a pure function is cheap to write; a property over a unit that reads the clock and the database is not, because the generator has to generate the world as well as the input.

**Ownership note.** Property-based testing has no other owner in this repository. This subsection is deliberately shallow — enough to explain the trade against example tests. A full treatment (generators, shrinking, distribution, stateful properties) is out of scope for a guide about testability.

---
## 11. Flaky Tests and the Structural Fix

A flaky test produces different verdicts from identical code and identical inputs. Treat it as a **finding**, not a nuisance: the flake is telling you that something the test depends on is outside the test's control, and that something is one of the four dependencies in §3 or the parallelism in §8.5. This section names the causes and the *structural* fix — the change to the code or the harness — because the non-structural fix (retry) is a decision recorded in §11.7.

### 11.1 The Five Usual Causes

| Cause | How it presents | What it is actually telling you | Structural fix |
|---|---|---|---|
| **Sleep** — `Thread.sleep`, fixed waits, "wait 2 seconds" | Passes alone, fails under load; sometimes slow, sometimes fast | The test is racing a real operation and hoping | Wait on a condition, not a duration; or make the operation synchronous via a seam |
| **Ordering / shared state** | Fails in the suite, passes alone; fails in a different order | Something is shared and mutable (§8.5) | Own the state per test; remove static writes; randomise order in CI to find them earlier |
| **Clock** | Fails at month-end, on 29 February, at midnight, in a different timezone | The unit reads the clock (§3.1) | Inject the date or clock |
| **Network / external service** | Fails intermittently in CI, rarely locally; times out under load | The test depends on a service it does not own | Replace at the seam for the decision; keep one real-boundary test that is allowed to be slow and is not in the fast suite |
| **Concurrency** | Fails at low rate, unreproducibly; passes when run alone | The code has a race, or the test does | Fix the race in the code — the test found a real defect. If the race is the design, use the deterministic tooling (§11.6) |

Three causes are usually something else, and worth separating: **test pollution via the environment** (an environment variable, temp file, database row or system property left by a previous run — ordering, §8.5, with a longer memory than one process); **timeouts that are assertions in disguise** (an operation genuinely slow enough to hit the default timeout intermittently — fix with the seam that makes it not slow, or a deliberately raised timeout with the cost accepted); and **a port, socket or container that is not ready** (infrastructure readiness mistaken for test flakiness — assert on readiness, not on the test having waited long enough).

### 11.2 Why Sleep Is Never the Fix

`sleep(2000)` assumes the operation takes less than two seconds, always, on every machine. That assumption is false on a loaded CI runner and true on a developer's laptop, which is exactly the flake it produces. Two moves replace it:

- **Condition-based waiting:** poll a predicate with a bound — "wait until the queue is empty or 5 seconds elapse" — and fail with the state you observed, not with "timeout".
- **Remove the asynchrony from the test:** a seam that makes the operation synchronous in test configuration (a synchronous executor, a direct call instead of a queue). If the code is asynchronous by design, the test belongs against a deterministic scheduler (§11.6) or the asynchrony is tested once and not everywhere.

### 11.3 Ordering Is a Design Finding

When a test passes alone and fails in the suite, some earlier test changed something. Three resolutions, in ascending order of quality: **reset in setup** (cheap, and it fails the day someone adds shared state and forgets the reset); **remove the sharing** — per-test fixture, statics to instance fields, singleton to parameter, the permanent §3.4 fix; and **make the ordering visible** by running the suite in random order in CI so order-dependent tests fail on the *pull request that introduced them*. The third is detection rather than repair: it converts a silent class of defect into a loud one, which is the most a test runner can do.

### 11.4 Clock Flakes Are Calendar Bugs You Have Not Found Yet

A test that fails on the first of the month, or on 29 February, or in a timezone four hours earlier, is not "flaky" in any interesting sense. It is a correct test of a date rule that the code computed against the real clock. The flake is the code's bug surfacing on one day of the year.

This is the strongest single argument for §3.1: **the way to find these is to run the test with the clock injected and set to the boundary.** A suite that can only be run at today's date cannot find the 29 February defect except by luck, once every four years, in production.

### 11.5 Network Flakes and the One Real Test Rule

A test that calls a real external service is a test of that service. It will fail when the service fails, when the network fails, when a certificate expires, and when the vendor changes a field. The fix is §7.5's rule: replace the dependency at the seam for every test of the *decision*, and keep **one** test that runs against the real boundary, in a suite that is allowed to be slow and to be suspected first when it fails.

The failure mode to avoid is the middle path: a fake in some tests and the real service in others, with no test that says which is which. Then a red build cannot tell you whether the code or the vendor is wrong.

### 11.6 Concurrency

A concurrency flake is usually a defect. Before treating it as flakiness, ask whether the code has a race — the test may be the only instrument that will ever see it. If the race is in production, fix it. If the test starts threads to exercise a serialisable unit, test the serialisable unit; the threading is the shell's concern. If correctness genuinely depends on interleaving, use deterministic simulation or a scheduler you control — that is [deterministic_simulation_testing_guide.md](deterministic_simulation_testing_guide.md)'s subject, not this one's. If the flake is in test *plumbing* (parallel workers, shared temp paths, shared ports), make each test own its resources: a unique temp directory, an ephemeral port, a per-test schema.

### 11.7 Retry: The Decision to Keep the Flake

"Retry the test" is not a fix. It is a policy choice with a clear meaning: **we have decided to keep this non-determinism in the suite and pay for it with a lower signal-to-noise ratio.**

The cost is specific and it compounds: a retried suite still passes when the flake fires, so the flake is never fixed and their number grows; retries hide real defects, because a race that fails one run in fifty is retried into green and ships; the suite's failure becomes uninformative, since the first question on a red build becomes "was that a real failure or one of the retries"; and retries cost wall-clock time on every run, paid on the happy path to absorb the unhappy one.

There is a legitimate use: a retry counter used as a **diagnostic** — "this test needed a retry in 8 of the last 100 runs" — is a flake-detection instrument, and it is valuable. A retry counter used as a **silencer** is the policy above. The difference is whether anyone reads the number.

**The rule this guide recommends:** retry to *measure*, quarantine to *contain*, and fix to *resolve*. A quarantined test is a named defect with an owner, removed from the required set and tracked; a retried test is a defect nobody owns.

### 11.8 A Diagnostic Shortlist

Fails only in CI → environment, timezone or network; check the timezone and `.env` first. Fails only under the full suite → ordering and shared state; run the failing test after each earlier test in turn. Fails a few percent of the time everywhere → concurrency, or a real race; suspect the code first. Fails on specific calendar dates → the clock is in the code; inject the date and re-run at the boundary. Times out but passes eventually → sleep-based waiting, or a genuinely slow operation. Fails after a deploy of an unrelated service → coupling to a service the test does not own (§11.5).

## 12. Testing Code You Did Not Write

### 12.1 The Situation

Feathers' book is written for the case where the code is already in production, has no tests, and cannot be restructured before it is tested — because restructuring untested code is the risk you are trying to avoid. His working definition of legacy code is code without tests; the book's whole method exists to resolve the circle: *changing code safely requires tests, and getting tests in place often requires changing code.*

This section is the honest-cost section. Each technique below gets a real result, and each has a cost in design quality that §13 would have you weigh.

### 12.2 Characterization Tests

**What it is.** A test that describes what the code *does*, not what it should do. Verified at source: Michael Feathers, "Characterization Testing", self-published, dated **2016-08-08**, read 2026-12-21. His own statement of the purpose:

> "The purpose of characterization testing is to document your system's actual behavior, not check for the behavior you wish your system had."

**The procedure** (his post, read 2026-12-21): write a test with a placeholder name and a placeholder expectation; run it; read the actual value out of the failure; paste it in; **rename the test to describe the behaviour you just discovered**; repeat. He names the first test `x` on purpose, "because I don't know what the formatText function is going to do" — the expected value is not a guess, it is an observation.

**Why it is safe to do this.** The test is not asserting correctness; it is asserting *identity* — "the behaviour has not changed". That is exactly the property a refactor needs a net for. Feathers notes that characterization tests are how you "build up our knowledge of what the code actually does. This is particularly useful when we want to refactor or rewrite."

**The honest cost, in three parts.** The tests document behaviour nobody asked for, including bugs — Feathers' own example, a function returning an empty string for `"<>"`, "is a trick question. The context determines whether this is or isn't correct behavior"; the test pins it either way and someone must later decide whether it is a defect. One test per discovered case accumulates without a model: characterization tests are examples found by exploration, they do not form a specification, and they will not tell you which rules exist. And the dependency problem is not solved — Feathers is blunt that "the hardest part is breaking dependencies around a piece of code well enough to be able to exercise it in a test harness", so characterization tests come *after* the seams in §12.3.

**Where it is the right answer:** code whose behaviour is unknown, load-bearing, and about to be refactored. The characterization suite is then the refactor's safety net, and it can be deleted or tightened once the behaviour is understood. Where it is the *wrong* answer: new code. Writing characterization tests for code you are about to write is the definition of a test that cannot fail for the right reason.

### 12.3 The Extract-and-Override Family

Feathers' dependency-breaking catalogue (book chapter 25; page numbers from the publisher's index, read 2026-12-21) contains a family of techniques that all do the same thing: **turn an unreplaceable call into a replaceable one, without restructuring the class.**

**Extract and Override Call** (p. 348) extracts the problematic call into a new method and overrides it in a test subclass — for one bad call when the class can be subclassed. **Extract and Override Factory Method** (p. 350) does the same for object construction, when the constructor creates a collaborator you cannot construct in test. **Extract and Override Getter** (p. 352) covers the lazy getter, where a singleton is created on first access. **Extract Implementer** (p. 356) extracts an interface and leaves the production class as one implementation with a test implementation beside it; **Extract Interface** (p. 362) does the same when the substitute is a test double rather than a subclass. **Subclass and Override Method** (p. 401) is the general form behind them all.

**The honest cost.** Every one of these is a *seam created for the test's benefit*, and it leaves a residue:

- The overridden method now exists in production, callable by nobody, there because a test needed a place to stand.
- The test subclass and the production class share a hierarchy that has no domain meaning. The next reader has to work out why `StubbedAccrualEngine` exists.
- Inheritance seams are the most fragile kind: a change to the production method's signature breaks every test subclass, and the test subclass runs the production constructor, which means the constructor's dependencies are now in the test path.

They are, in §13's terms, **the concession the thesis makes.** They are worth it to get tests in place on code that cannot be restructured; they are not worth it as a design.

### 12.4 Sprout Method and Sprout Class

**What they are** (book pages verified: Sprout Method p. 59, Sprout Class p. 63; chapter 6, "I Don't Have Much Time and I Have to Change It"):

- **Sprout Method:** write the new behaviour in a *new method*, and call it from the existing method at the one point where the change is needed. The new method is testable immediately; the old method is not tested.
- **Sprout Class:** when even a new method cannot be got into a test harness — the existing class cannot be constructed at all — write the new behaviour in a *new class* and call it from the old code.

**The trade, stated plainly, is a trade in design coherence:**

| | Benefit | Cost |
|---|---|---|
| **Sprout Method** | You ship the change, and the new code is tested, today | The source method is left "in limbo" — a complicated method with one new call in it and no tests. Feathers: "it leaves the source method in an odd state" |
| **Sprout Class** | Works when the class cannot even be constructed in a harness; isolates the new responsibility | Feathers: "the key disadvantage of Sprout Class is conceptual complexity. When you use Sprout Class, you start to gut the abstractions and do the bulk of the work in other classes" |

Both are explicitly **interim**. The sprout is a place to stand while the old code is brought under test; the sprout either folds back into the class once it is testable, or becomes a legitimate new concept. Feathers' own framing is that "some sprouted classes never fold back into the main concepts in the application. Instead, they become new ones" — which is success, not failure, but only if someone later decides that is what happened.

### 12.5 The Parallel-Run Technique

The fifth technique is not in Feathers and is worth naming because it is the standard answer for a *migration* rather than a maintenance change. Run the old implementation and the new implementation on the same input, and assert they agree — the legacy system is the oracle.

The testability consequence is worth stating explicitly, because it is the reason this technique shows up in this guide: **for an equivalence test to be writable, both implementations must be callable as functions of their inputs.** If the legacy implementation reads the clock, the database and a global configuration, the equivalence test has to reproduce all three, and the test becomes an integration test of both systems. So the parallel run does not avoid §3 — it raises the price of not having done §3, and it makes a pure core (§6) disproportionately valuable in a migration. For the migration-process view, see [legacy_migration_with_coding_agents_guide.md](legacy_migration_with_coding_agents_guide.md) and, for the domain side, [domain_driven_design_guide.md](domain_driven_design_guide.md)'s treatment of an anti-corruption layer.

### 12.6 The Order of Operations

For a legacy unit the techniques pay in this order: read the code and find the decision (§4.3); characterize the behaviour you can already reach, which is cheap and may reveal the decision is not where you thought; break one dependency with the smallest extract-and-override that lets the decision be exercised; write a characterization test through the new seam, so you now have a net; refactor, because the seam you cut for the test is now a seam you can move and the tests follow; and only then consider the design changes §3 and §6 recommend — doing them first is what these techniques exist to avoid.

---

## 13. The Case Against Testability

The argument in this section is the strongest version of the objection, not a straw man, because the objections are serious and this guide's thesis loses to them in identifiable circumstances.

### 13.1 The Core Objection, in an Opponent's Words

David Heinemeier Hansson, "Test-induced design damage" (2014, read 2026-12-21), names the phenomenon and defines it:

> "Such damage is defined as changes to your code that either facilitates a) easier test-first, b) speedy tests, or c) unit tests, but does so by harming the clarity of the code through — usually through needless indirection and conceptual overhead. Code that is warped out of shape solely to accomodate testing objectives."

His argument against the maxim this guide is built on is the one that matters most, because it is a direct denial of the thesis:

> "'Code that's hard to test in isolation is poorly designed', goes a common TDD maxim. ... This is some times true. Some times finding it difficult to test points to a design smell. ... But that's a far ways off from declaring that hard-to-unit-test code is always poorly designed, and always in need of repair. That you cannot have well-designed code that is hard to unit test."

**This is the objection to answer, and the honest answer is partial agreement.** Testability is a *strong* signal of design quality, not a *reliable* one. A function-oriented, transaction-oriented, or framework-native design can be excellent and hard to unit-test, because its correctness lives in the composition rather than in the parts. §13.5 names the domains where this guide concedes the point.

### 13.2 The Abstraction and DI Ceremony

The failure mode, in its concrete form:

| The design move | The ceremony it produces | When it is damage |
|---|---|---|
| Every collaborator behind an interface | 4 interfaces for 4 classes, 1 implementation each | No test ever varies two of them; the interfaces exist for a hypothetical |
| Constructor injection everywhere | Constructors with 8 parameters, 6 of them pass-throughs | The parameters are not decisions (§3.5); they are wiring |
| A container to manage it | Test needs the container to boot, or manual wiring of 30 objects | The container is now the unit of test, and it is not the unit you wanted to test |
| A repository per entity | A repository interface wrapping a repository framework | The port describes rows, not a conversation (§5.4) |
| A hexagon of packages | Package structure not reflected in behaviour | The directories cost navigation on every read and buy nothing |

Hansson's specific illustration is a hexagonal Rails application where "the simple controller is forbidden from talking directly to Active Record, now it has to go through the Repository. And the action itself is hollowed out to extract a Command object, which then has to call back into the controller through the Listener pattern." His verdict: "This is not better." He is careful to add that "the hexagonal design pattern is in itself not to blame" — the fault is in applying it "for the purpose of testing", which he calls "test-driven pattern application".

**This guide's position:** the ceremony is real and it is the single most common way teams ruin a codebase in the name of testability. The discipline that prevents it is the question in §1.3 — *which decision is hidden?* — plus the rule that **a seam must have a test that uses it.** An interface nobody substitutes is a cost with no return, and deleting it improves the code.

### 13.3 The Anemic Design

The second-order damage: designing for testability by *emptying* objects. The classic form is a service class with no state and one method per use case, over a domain model that is a bag of getters and setters.

The mechanism is worth understanding, because it is not obvious:

1. A domain object that *holds its own logic* needs collaborators (a clock, a repository, a rate table) — so it is hard to construct in a test.
2. A service class that holds the logic and takes the domain object as data is easy to test.
3. Therefore the team moves the logic out of the object. The object becomes data.
4. The team has now converted an object-oriented design into a procedural design with an object-shaped data format. The behaviour is testable and the design is anemic.

Fowler's own point in "Mocks Aren't Stubs" is adjacent: mockist testing, he suggests, "may encourage the development team to create more behavior rich objects" — i.e. the *opposite* of the anemic outcome, when used well. Neither style automatically produces or prevents anemia. Testability is not a design objective in itself; it is a *pressure* that pushes toward whatever is cheap to test, and the direction of that pressure depends entirely on what the team thinks a test is (§7.3).

### 13.4 The Test Pyramid Is a Folk Model, and Its Provenance Is Contested

The pyramid is routinely cited as if it were a law of nature. Its provenance, verified at source — Martin Fowler's bliki entry "Test Pyramid", dated **1 May 2012**, read 2026-12-21:

> "Most people know about the the Test Pyramid due to Mike Cohn, when he described it in his 2009 book Succeeding with Agile. In the book he refers to it as the 'Test Automation Pyramid', but in use it's generally referred to as just the 'test pyramid'. He originally drew it in conversation with Lisa Crispin in 2003-4 and described it at a scrum gathering in 2004. Jason Huggins independently came up with the same idea around 2006."

So the origin claim is: **not one invention by one author**. Cohn published it in 2009; he had drawn it in conversation with Crispin in 2003–4 and presented it in 2004; Huggins arrived at it independently around 2006. The earlier record is a conversation and a conference talk, not a paper, which is why the "who invented it" question has no clean answer and why §15 records the singular-attribution claim as **wrong**.

Fowler's own objections to treating it as a prescription are more interesting than the provenance question, and they are his, not this guide's:

- The pyramid "is based on the assumption that broad-stack tests are expensive, slow, and brittle compared to more focused tests, such as unit tests. While this is usually true, there are exceptions. **If my high level tests are fast, reliable, and cheap to modify - then lower-level tests aren't needed.**" (footnote 2 of the bliki entry, read 2026-12-21). That footnote abolishes the shape as a rule.
- A "common problem is that teams conflate the concepts of end-to-end tests, UI tests, and customer facing tests. These are all orthogonal characteristics."
- The failed version has a name on the same page: the **ice-cream cone** (inverted — many broad tests, few unit tests).

Hansson's point against the pyramid is about the pressure it applies rather than its truth: "the testing pyramid prescribes that the unit level is where the focus should be, so people are sucked into that by default", and consequently "I think it's a mistake to try to unit test controllers".

**This guide's position:** the pyramid is a useful *heuristic about cost*, not a target. The cost claim is usually true for a specific codebase and testable in that codebase by measuring it; a team that measures its broad tests to be fast and stable has, by Fowler's own footnote, no pyramid to obey. The pyramid is also a claim about *test investment*, not about *design* — satisfying it says nothing about whether the code is testable, which is why this guide's argument does not depend on it.

### 13.5 The Velocity Cost

Designing for testability costs time before it returns time, and the return is not guaranteed. Stated as an argument and not a finding — no source is cited because no measurement of this trade with general applicability was found, and any number offered would be invented. The **up-front cost** is that seams must be designed, interfaces extracted, wiring written, constructors widened; this happens on day one and the benefit arrives on the day the first defect is caught. **The return is conditional** on someone actually writing the tests: a well-seamed codebase with no tests is a codebase with extra indirection. **The cost lands on readers, permanently** — every seam is a thing to read, navigate past and keep consistent, while the tests are read only when they fail. And **the cost is unevenly distributed**: the developer who wrote the seam pays, the developer who finds the defect three releases later collects. That asymmetry is a classic reason such investments are under-supplied, and it is an organisational problem rather than a technical one.

An honest framing for a design review: *"this seam costs about an hour now and adds one concept per reader forever. Does it have a decision behind it that we expect to change or to test?"* If the answer is no, the hour and the concept are both wasted.

### 13.6 Domains Where a Little Untestable Glue Is the Right Trade

Five places where this guide concedes that untestable-by-design is correct, and pushing for more seams makes the system worse:

| Domain | Why the untestability is the right trade | What to test instead |
|---|---|---|
| **The composition root** — the `main`, the startup class, the configuration wiring | Its entire job is to touch the world. It has no decisions to test; it has wiring to verify by running | One smoke test: it starts, and a health check returns |
| **Thin framework glue** — a controller whose body is argument parsing and a call; an annotation-driven handler | There is no decision in it. Unit-testing it with mocks tests that the framework calls you, which is the framework's job to know | The end-to-end path through it, once |
| **Templating and presentation code** | The correctness is what a human sees; assertion on the rendered structure is brittle in the way §10.1 warns about | A few whole-document assertions; visual or snapshot checks if the tooling is trusted |
| **Throwaway code** — a one-off migration script, a data fix, a spike | The cost of the seam exceeds the life of the code. Designing for future tests of something deleted next week is a category error | Run it against a copy; verify by inspection and by its effect on the data |
| **Performance-critical kernels** | Restructuring for testability can change the memory access pattern that is the point of the code | Extract the invariant-checking predicates (pure); test the kernel against a reference implementation (§12.5) |

The unifying principle: **testability should be spent where decisions live, and the composition root is not where decisions live.** A codebase that has extracted every decision into testable units and left the wiring ugly has made the right trade. A codebase that has made the wiring testable and left the decisions ambient has made the wrong one, and will discover it the first time a rate changes.

### 13.7 What Survives the Criticism

Concessions made, the residual claim is narrower than the opening thesis and better for it. **The four dependencies still hold**: whatever the domain, a decision that reads the clock, randomness, I/O or global state from inside its own body cannot be observed independently of them — a fact about the code, not a design preference. **The double count still holds**: whatever the school, a suite that needs many doubles depends on many collaborators, and that dependency is real whether you like it or not. **The cost objection is real and is answered by priority, not denial**: spend seams where decisions change, accept glue elsewhere, which is §13.6's table. And **quality is a signal, not an oracle**: hard-to-test code often indicates a design problem and does not always do so; when it does not, the reason will be one of §13.6's five domains, and if it is not, the design problem is probably still there.

---
## 14. A Cymbal Bank Worked Example: Accrual Across Month-End and Cut-Off

### 14.1 The Scenario

Cymbal Bank runs a nightly interest accrual for savings accounts. The accrual amount depends on three things that are not in the account record: a **value date** (derived from when the instruction arrived and a **cut-off** time), a **business-day calendar** (weekends plus a holiday table), and a **rate** that is a product parameter. The domain mechanics — ACT/365 Fixed, "first day counts, last day does not", the `(account, value date, period)` key that makes a re-run idempotent — are owned by [interest_calculation_engine_guide.md](../banking/interest_calculation_engine_guide.md) §5 and §8.3; the posting side is [posting_engine_core_banking_guide.md](../banking/posting_engine_core_banking_guide.md). This section is about only one thing: what the code looks like before and after the four dependencies are moved.

All figures below are for a principal of **S$10,000.00** at **3.65% p.a., ACT/365 Fixed**. The daily accrual therefore is S$10,000.00 × 0.0365 ÷ 365 = **S$1.00 exactly**, which makes every assertion in this section checkable on a calculator. That is a deliberately clean rate. The holiday date used (2026-04-03) is **illustrative input for a fictional bank, not a claim about any jurisdiction's holiday schedule**.

### 14.2 Before: The Decision Is Buried in Its Surroundings

```
class AccrualEngine {                                      // BEFORE
  private final BigDecimal rate = Config.getRate("SAVINGS_STD");    // config, read at construction
  private final AccountRepository repo = new JdbcAccountRepository();
  private final CalendarDao calendarDao = new CalendarDao();        // SQL, behind a lazy getter

  Accrual accrueMonthly(String acctId) {
    Account a = repo.load(acctId);                                  // I/O
    LocalDate asOf = LocalDate.now();                               // clock
    LocalDate from = asOf.withDayOfMonth(1).minusMonths(1), to = asOf.withDayOfMonth(1);
    while (!calendarDao.isBusinessDay(to)) to = to.plusDays(1);     // one query per roll
    long days = ChronoUnit.DAYS.between(from, to);
    return new Accrual(acctId, from, to, a.principal().multiply(rate)
        .multiply(BigDecimal.valueOf(days)).divide(BigDecimal.valueOf(365), 2, RoundingMode.HALF_UP));
  }
}
```

Four dependencies in fifteen lines: the rate comes from a static read at construction (§3.5), the account from a repository (§3.3), the value date from the machine clock (§3.1), and the business-day rule from a SQL query inside a loop (§3.3 and §3.4 if the DAO caches).

**What a test can do with this.** Nothing that matters. To test March's accrual it must run in April; it must have a database with an account; it must have a calendar table with the right rows; it must run against the *rate the configuration file happens to contain*; and it must be run at most once per day, because a second run in the same month has nothing new to say. To test the 17:00 cut-off it must run at 16:59:59 — which is not a test, it is a cron job. The three cases that matter most — month-end, holiday roll, cut-off boundary — are exactly the three that cannot be reached.

### 14.3 After: A Pure Core and a Thin Shell

```
// CORE — no clock, no database, no config, no doubles
final class AccrualMath {
  private static final BigDecimal ACT_365 = BigDecimal.valueOf(365);

  /** Rounded once, at posting. 'days' is a half-open count: first day in, last day out. */
  static BigDecimal amount(BigDecimal principal, BigDecimal annualRate, long days) {
    return principal.multiply(annualRate).multiply(BigDecimal.valueOf(days))
                    .divide(ACT_365, 2, RoundingMode.HALF_UP);
  }

  /** Cut-off first, then roll forward — repeated, so holiday + weekend chains. */
  static LocalDate valueDate(LocalDateTime received, LocalTime cutOff, BusinessCalendar cal) {
    LocalDate d = received.toLocalDate();
    if (!received.toLocalTime().isBefore(cutOff)) d = d.plusDays(1);
    return cal.nextBusinessDayOnOrAfter(d);
  }
}

// SHELL — the only code that touches the world
final class AccrualShell {
  private final AccountRepository repo;   private final BusinessCalendar cal;
  private final Clock clock;              private final BigDecimal rate;   // a parameter

  Accrual run(String acctId) {
    LocalDate asOf = AccrualMath.valueDate(LocalDateTime.now(clock), CUT_OFF_1700, cal);
    AccrualPeriod p = AccrualPeriod.closedMonthBefore(asOf);         // [Mar 1, Apr 1) for Apr 1
    BigDecimal amt = AccrualMath.amount(repo.load(acctId).principal(), rate,
                                        ChronoUnit.DAYS.between(p.from(), p.to()));
    return ledger.postOnce(acctId, p, amt);                          // idempotent on the key
  }
}
```

The shell is the composition root writ small: it reads the clock once, asks the core for the date decision, loads the account, asks the core for the amount, and posts once. The core is four pure functions — no seam is required to test them because there is nothing to substitute.

### 14.4 What the Test Can Assert Now

```
// no database, no clock, no container, no mocks
@Test void march_accrual_is_31_00_across_month_end() {
  var cal  = BusinessCalendar.of(FIXED_WEEKENDS, holidayOn(2026, 4, 3));   // illustrative data
  var asOf = AccrualMath.valueDate(LocalDateTime.of(2026, 4, 1, 9, 0), CUT_OFF_1700, cal);
  var p    = AccrualPeriod.closedMonthBefore(asOf);            // [2026-03-01, 2026-04-01)
  assertEquals(31, ChronoUnit.DAYS.between(p.from(), p.to()));
  assertEquals(new BigDecimal("31.00"), AccrualMath.amount(
      new BigDecimal("10000.00"), new BigDecimal("0.0365"), 31));
}
```

| What the test now asserts | Why it was unreachable before | The arithmetic |
|---|---|---|
| **Month-end does not reset accrual**: March is 31 days → **31.00** | Only reachable in April, with the real clock | 10,000 × 0.0365 × 31 ÷ 365 = 1.00 × 31 = **31.00** |
| **Short month**: February is 28 days → **28.00** | Reachable only in March | 1.00 × 28 = **28.00** |
| **Weekend roll**: instruction at 2026-03-28 10:00 (Saturday) → value date **2026-03-30** (Monday) | Required the wall clock to be a Saturday | `valueDate` is pure; two days skipped |
| **Cut-off boundary**: 2026-04-01 16:59:59 → as of **2026-04-01**; 2026-04-01 17:00:00 → as of **2026-04-02** | Needed the test to execute at a specific second | One comparison, one injected time |
| **Holiday roll chains**: 2026-04-02 17:00:00 → 2026-04-03 (holiday) → **2026-04-06** (Monday) | Needed production to be on that date *and* the calendar table seeded | Holiday + weekend in one call; catches a single-`if` implementation that does not loop |
| **Rounding happens once**: 2.5% over 31 days → **21.23** | The rate was a constant; no second rate existed | 10,000 × 0.025 × 31 ÷ 365 = 21.232876… → **21.23**. Rounding per day gives 0.68 × 31 = **21.08** — a 0.15 difference the old code could not be asked about |
| **Idempotent re-run**: two runs of the same value date → **one** posting of 31.00 | Needed the scheduler, a real ledger and a real duplicate key | In-memory ledger keyed by `(account, value date, period)`; the second `postOnce` returns the first record |

The first four rows are the point of the exercise: **the same logic, unchanged in what it computes, becomes answerable.** The arithmetic did not change between §14.2 and §14.3 — 10,000 × 0.0365 × 31 ÷ 365 was 31.00 before as well. What changed is that anyone can now ask.

### 14.5 The Cost of the Change

Three honest costs, in the spirit of §13. **Two classes instead of one**, plus a `BusinessCalendar` abstraction with a production adapter over the holiday table and an in-memory form for tests — real indirection, justified by a decision (the roll rule) that was previously unanswerable. **The shell still needs a test**: `run()` reads `LocalDateTime.now(clock)` and calls `ledger.postOnce`, so the idempotency claim is only as good as the ledger's key; that needs one integration test against a real ledger, per §7.5's rule. And **the rate is now a constructor parameter** — someone must resolve `"SAVINGS_STD"` into a `BigDecimal` and wire it, which is code with no tests worth writing. §3.5 called this the highest-cost injection; it is accepted here because the rate *is* a decision input and its value is the entire amount.

For the surrounding pipeline — where the cut-off sits, what the EOD scheduler does with a run that has no accounts — see [core_banking_processes_guide.md](../banking/core_banking_processes_guide.md) §7 and [interest_engines_core_banking_guide.md](../banking/interest_engines_core_banking_guide.md). For the same batch discipline in a concrete open-source engine, [fineract_interest_background_jobs_guide.md](../banking/fineract_interest_background_jobs_guide.md).

---

## 15. Claims Audit

Every factual claim in this guide, with status, source and the date the source was read. **All checks were performed on 2026-12-21** unless the source carries its own date, which is stated.

Status key: **VERIFIED** = read at the primary source named. **(self-reported)** = verified as a claim the source makes about itself or its own results, not independently measured. **UNVERIFIED** = could not be confirmed at a primary source, or confirmed only through a secondary citation. **WRONG** = a claim in wide circulation that the source contradicts. **ARGUMENT** = this guide's reasoning, offered as reasoning and not as a finding.

| # | Claim | Status | Source (quality) and date checked |
|---|---|---|---|
| 1 | "A seam is a place where you can alter behavior in your program without editing in that place" | VERIFIED | Feathers, *Working Effectively with Legacy Code*, ch. 4; publisher's excerpt at InformIT, article dated 2005-01-21. Book index places seams at pp. 30–33 |
| 2 | "Every seam has an enabling point, a place where you can make the decision to use one behavior or another" | VERIFIED | Quoted in Fowler, "Legacy Seam" bliki, 2024-01-04, with attribution to Feathers; book index places enabling points at p. 36 |
| 3 | Seams come in preprocessing, link and object kinds; Feathers judges object seams "the best choice in object-oriented languages" | VERIFIED | Feathers ch. 4, "Seam Types", InformIT excerpt (2005-01-21), quoted directly |
| 4 | Legacy-code techniques: Sprout Method (p. 59), Sprout Class (p. 63), Extract and Override Call (p. 348), … Factory Method (p. 350), … Getter (p. 352), Extract Implementer (p. 356), Extract Interface (p. 362) | VERIFIED | Publisher's table-of-contents and index PDFs for ISBN 9780131177055 (primary, publisher) |
| 5 | "The purpose of characterization testing is to document your system's actual behavior, not check for the behavior you wish your system had" | VERIFIED | Feathers, "Characterization Testing", michaelfeathers.silvrback.com, dated 2016-08-08 |
| 6 | Feathers' working definition of "legacy code" (code without tests) | UNVERIFIED | Widely quoted from the book's preface; the preface was not read at source in this pass, so it is paraphrased in §12.1 rather than quoted |
| 7 | Cockburn originated Ports & Adapters / Hexagonal Architecture in 2005, with the stated aim of testing "in isolation from its eventual run-time devices and databases" | VERIFIED | Cockburn, "Hexagonal Architecture (Ports & Adapters)", HaT Technical Report 2005.02, dated 2005-09-04 (v0.9), alistair.cockburn.us — intent, motivation and the in-memory database adapter all read directly |
| 8 | "Functional Core, Imperative Shell" is Gary Bernhardt's, published 2012-07-12, and claims isolated testing with no test doubles | VERIFIED | destroyallsoftware.com screencast page, publication date 2012-07-12 |
| 9 | The five test doubles are dummy, stub, spy, mock, fake; excessive doubles produce Fragile Tests via Overspecified Software, and at least one test should run without a double | VERIFIED | Meszaros, xunitpatterns.com "Test Double" chapter, variations list and warnings, read directly; site copyright 2003–2008, page generated 2011-02-09. Book: *xUnit Test Patterns*, Addison-Wesley, 2007 (publisher/retailer records) |
| 10 | Meszaros' "Shared Fixture" removal made one project's tests run "50 times faster" | VERIFIED (self-reported) | Same chapter's sidebar description; the pattern author's own project result, not a benchmark |
| 11 | "Mocks Aren't Stubs": first published 2004-07-08, substantially revised 2007-01-02; splits state-vs-behaviour verification from classic-vs-mockist TDD | VERIFIED | martinfowler.com article, publication history read from the page |
| 12 | Fowler declines to declare a winner: "although I'm still a convinced classicist, I'd rather present both arguments as fairly as I can so you can make your own mind up"; the article's purpose is "to point out these differences and to lay out the trade-offs" | VERIFIED | Same article, closing sections, read directly |
| 13 | "London school" / "Chicago school" as the geographic names for mockist / classicist TDD | UNVERIFIED | Community usage is pervasive (Stack Exchange, blogs, conference talks); no first-party origin for the geographic naming was found. §7.3 uses Fowler's terms and records the geographic pair as unverified |
| 14 | "Object Mother": name "coined on a Thoughtworks project at the turn of the century"; Fowler flags heavy test coupling to the mothers' data | VERIFIED | Fowler, "Object Mother" bliki, 2006-10-24 |
| 15 | Peter Schuh and Stephanie Punke wrote an XP Universe paper on object mothers | UNVERIFIED (as to the paper) | Fowler's bliki links it; the paper itself was not retrieved or read |
| 16 | The test pyramid originates with Mike Cohn's *Succeeding with Agile* (2009), drawn with Lisa Crispin in 2003–4, presented 2004; Jason Huggins arrived at it independently around 2006 | VERIFIED | Fowler, "Test Pyramid" bliki, 1 May 2012, etymology paragraph |
| 17 | The test pyramid is a single-author invention with a single point of origin | **WRONG** | Contradicted by row 16: conversation origin, conference presentation, and an independent arrival are all recorded |
| 18 | The pyramid assumes broad-stack tests are expensive, slow and brittle; "If my high level tests are fast, reliable, and cheap to modify - then lower-level tests aren't needed" | VERIFIED | Fowler, "Test Pyramid" bliki, footnote 2, quoted directly |
| 19 | Coverage correlates only weakly-to-moderately with suite effectiveness once suite size is controlled for; stronger coverage criteria do not give more insight | VERIFIED (abstract level) | Inozemtseva & Holmes, ICSE 2014, pp. 435–445, DOI 10.1145/2568225.2568271, published 2014-05-31. Abstract-level summary and opening sections read; the full study was not read (§16) |
| 20 | Coverage "identifies under-tested areas but does not establish that a suite is effective" | VERIFIED (as a summary of row 19) | Adrian Colyer, *The Morning Paper*, 2014-10-21 — a secondary summary of row 19, labelled as such |
| 21 | Mutation testing seeds faults, reports killed/lived mutants, and the killed proportion gauges test quality | VERIFIED | pitest.org, read directly |
| 22 | Line/statement/branch coverage "measures only which code is executed" and does not check whether tests can "detect faults" | VERIFIED | pitest.org, read directly |
| 23 | PIT "can analyse in minutes what would take earlier systems days" | VERIFIED (self-reported) | pitest.org — vendor's claim about its own performance |
| 24 | The academic survey of mutation testing is Jia & Harman, *IEEE TSE* 37(5):649–678 | VERIFIED (record level) | Journal citation record and DOI 10.1109/TSE.2010.62; issue year 2011, online-first 2010. Full text not read |
| 25 | QuickCheck: properties checked against randomly generated inputs; 268–279 in ICFP '00; published 2000-09-01 | VERIFIED | ACM Digital Library record, DOI 10.1145/351240.351266, plus the authors' PDF at Chalmers/Tufts |
| 26 | "Test-induced design damage" is Hansson's term, defined as changes that ease testing "by harming the clarity of the code"; he concedes the hexagonal pattern "is in itself not to blame" and objects to its application "for the purpose of testing" | VERIFIED | dhh.dk/2014/test-induced-design-damage.html, 2014, quoted directly |
| 27 | Any numeric threshold for coverage, mutation score or flake rate | **NOT STATED** | No threshold appears anywhere in this guide; no source cited here establishes one, and inventing one would misrepresent a local policy decision as a finding |
| 28 | Any correlation between testability and defect rates, or between design-for-testability and delivery speed | **NOT STATED** | No source establishing such a relationship with general applicability was found. §13.5 states the velocity cost as an argument, explicitly without a finding |
| 29 | Property-based testing replaces example tests | **WRONG** as a general claim | This guide argues the opposite in §10.3: properties find edges, examples pin disclosed figures. Stated as an argument, with no empirical source claimed |
| 30 | The Cymbal Bank example, its S$10,000 / 3.65% / ACT/365 parameters, its 2026-04-03 holiday and every figure in §14 | ARGUMENT (fictional) | The bank and the holiday are fictional. The arithmetic was recomputed: 10,000 × 0.0365 ÷ 365 = 1.000000; × 31 = 31.000000; × 28 = 28.000000; 10,000 × 0.025 × 31 ÷ 365 = 21.232876; 0.684931 × 31 rounded per day = 0.68 × 31 = 21.08 |
| 31 | `java.time.Clock`, `Clock.fixed`, `ChronoUnit.DAYS`, `RoundingMode.HALF_UP` exist and behave as used in §14 | UNVERIFIED | Used as illustrative pseudo-Java and not individually checked against vendor documentation in this pass |

---

## 16. What Could Not Be Verified

Listed explicitly so that no reader mistakes silence for confirmation. None of these is asserted as fact anywhere in this guide.

1. **The origin of the geographic names for the two TDD schools.** "London school" and "Chicago school" are used everywhere for the mockist/classical split (§7.3) and no first-party origin for the naming was located. Fowler's article uses *classicist* and *mockist*, and this guide uses his terms wherever precision matters. Anyone citing a specific origin for "Chicago school" should check it themselves.
2. **The Schuh and Punke XP Universe paper on object mothers.** Fowler's bliki links it as the fuller treatment; the paper was not retrieved. The attribution in §9.2 is therefore: name coined on a Thoughtworks project (Fowler's statement), documented by Schuh and Punke (Fowler's citation of them, unread).

3. **The full text of Inozemtseva and Holmes (ICSE 2014).** Only the abstract-level finding and the opening sections were read, plus a secondary summary. The paper's specific experimental figures — number of programs, number of generated suites — are deliberately not quoted here, because the numbers encountered in search snippets were inconsistent and a snippet is not a source. The finding as stated in §10.1 is the finding the authors state in their abstract.
4. **The full text of Jia and Harman (2011).** The citation (volume, issue, pages, year) was verified from the journal record; the survey's contents were not read, so nothing in §10.2 is attributed to it beyond the fact of the survey's existence and subject.

5. **Feathers' exact words defining legacy code.** The preface was not read at source; §12.1 therefore paraphrases rather than quotes. Every *other* Feathers claim in this guide is quoted from a page read directly, as recorded in §15.
6. **Whether mutation testing reduces escaped defects in practice.** The technique and its mechanics are verified at the tool's own source; no study of its effect on delivered defect rates was read. §10.2 therefore states what mutation score measures and explicitly denies that it establishes correctness. This is also why the marketing-grade claims on the tool's page about customer results are not repeated here.

7. **The cost of designing for testability in time or money.** No measurement with general applicability was found, and §13.5 says so in the text. It is possible such measurements exist in the literature on technical debt; none was read for this guide, and no figure is offered.
8. **Language and library API details.** The Java signatures used in §14 (`Clock.fixed`, `ChronoUnit.DAYS`, `RoundingMode.HALF_UP`, `BusinessCalendar.nextBusinessDayOnOrAfter`, `AccrualPeriod.closedMonthBefore`) are illustrative pseudo-code. `AccrualPeriod`, `BusinessCalendar`, `ledger.postOnce` and `holidayOn` are fictional. Nothing in this guide should be read as documentation for these APIs.

9. **The specificity of the "no thresholds" position.** §10 states no coverage or mutation-score threshold. That is a deliberate refusal rather than a finding: a team with a measured suite runtime and a known cost of a defect can and should set one. §15 row 27 records the refusal so it is not read as an empirical claim that thresholds are useless.
10. **Whether the four-dependency taxonomy is exhaustive.** The four (time, randomness, I/O, state) cover every "hard to test" case this guide's author could classify, but the classification is an argument (§1.3), not a surveyed result. Candidates for a fifth — concurrency, locale, and network topology — are treated in this guide as instances of state, configuration and I/O respectively; another author could classify them differently, and the design advice would not change.

11. **The claim that a codebase can be "over-ported".** §5.3 warns that an interface nobody substitutes is a cost with no return, and §13.2 gives a specific illustration from Hansson. Whether a given codebase is over-ported is a judgement a reader must make with the code in front of them; no measurement of "excess seams" exists that this guide could cite.

---

## 17. Glossary, Cross-References and The Close

### 17.1 Glossary

| Term | Definition |
|---|---|
| **Characterization test** | A test that pins the code's actual current behaviour rather than a desired behaviour. Feathers: it documents "your system's actual behavior, not check for the behavior you wish your system had" (§12.2) |
| **Classical / mockist** | Fowler's pair for the two TDD styles: testing behaviour through real collaborators (classical) versus testing one object with its collaborators replaced and their interactions asserted (mockist). Often called Chicago and London respectively — that naming's origin is unverified (§7.3) |
| **Controllability** | The property that a test can choose the inputs to a decision. Failed by ambient reads: clock, randomness, environment, global state (§2.2) |
| **Cut-off** | The time of day after which an instruction takes the next business day's value date. A bank-specific instance of the "what time is it" decision (§14) |
| **DOC** | Meszaros' *depended-on component*: the thing the system under test depends on, and the thing a test double replaces |
| **Dummy** | A test double passed only to satisfy a signature; never used. Meszaros notes it "isn't really a Test Double per se" but an alternative to a literal value (§7.1) |
| **Enabling point** | Feathers' term for the place where the choice between one behaviour and another is made. The seam is the location; the enabling point is the authority to choose (§4.1) |
| **Fake** | A working but much lighter implementation — an in-memory store for a database, an in-memory queue for a broker (§7.1, §7.4) |
| **Functional core, imperative shell** | Bernhardt's pattern: decisions in pure functions, the world in a thin imperative shell that gathers inputs, calls the core and performs effects (§6) |
| **Imperative shell** | The boundary code that reads the clock, calls the network and database, and holds state. Deliberately not unit-tested; covered by a few integration tests (§6.3) |
| **Mock** | A test double that verifies during the run that it was used as expected — interaction verification enforced by the double itself (§7.1) |
| **Observability** | The property that a test can see the outcome of a decision — via a return value, an accessible state, or a recorded call (§2.2) |
| **Object Mother** | A factory returning named, familiar example objects ("John, hired last week"). Name coined on a Thoughtworks project; documented by Schuh and Punke; popularised by Fowler (§9.2) |
| **Port** | In Ports & Adapters, the interface between the application and the outside, whose protocol is defined by "the purpose of the conversation", not by the technology behind it (§5.3) |
| **Ports and Adapters (Hexagonal Architecture)** | Cockburn's 2005 pattern: an application driven equally by users, programs, tests or scripts, developed and tested in isolation from its run-time devices and databases (§5.3) |
| **Property-based testing** | Testing a statement that must hold for all inputs, with a tool generating inputs and searching for a counterexample. QuickCheck, 2000 (§10.3) |
| **Seam** | Feathers' term: "a place where you can alter behavior in your program without editing in that place" (§4.1) |
| **Shared fixture** | State reused across multiple tests; the most productive source of order-dependent failure (§8.5, §9.4) |
| **Spy** | A test double that records the calls made to it for the test to assert on afterwards — a stub with recording capability (§7.1) |
| **Sprout method / sprout class** | Feathers' techniques for adding new behaviour beside legacy code: a new method called from the old one, or a new class when the old class cannot be constructed at all (§12.4) |
| **SUT** | Meszaros' *system under test*: the thing being tested, as distinct from its DOCs |
| **Test double** | Meszaros' collective term for a test-specific substitute that provides the same API as the real DOC so the SUT believes it is the real one (§7.1) |
| **Test-induced design damage** | Hansson's term for changes to code that ease test-first, speed, or unit testing "by harming the clarity of the code through — usually through needless indirection and conceptual overhead" (§13.1) |
| **Value date** | The date from which an accrual, posting or balance effect is effective. Derived from the instruction's timestamp, the cut-off and the business-day calendar (§14) |

### 17.2 Cross-References and Further Reading

**Inside this repository, by ownership:**

- **Orchestration, CI, runners, retries, environments:** [test_orchestration_guide.md](test_orchestration_guide.md) — 545 lines; owns everything about *what runs when*. This guide's §11.7 stops at the policy question and defers the mechanics.
- **Deterministic simulation:** [deterministic_simulation_testing_guide.md](deterministic_simulation_testing_guide.md) — 1076 lines; owns simulators, seeds, fault models. §11.6 defers concurrency testing to it.
- **Determinism as a discipline:** [deterministic_engineering_guide.md](deterministic_engineering_guide.md) — owns the taxonomy of nondeterminism sources, containment classes, replay, reproducible builds.
- **Chaos experiments, shell scripts:** [chaos_engineering_guide.md](chaos_engineering_guide.md), [bash_script_testing_automation.md](bash_script_testing_automation.md), [shell_testing_frameworks_comparison_guide.md](shell_testing_frameworks_comparison_guide.md).
- **Banking mechanics used in §14:** [interest_calculation_engine_guide.md](../banking/interest_calculation_engine_guide.md) (§5 accrual keys and idempotency, §8.3 the pure calculation layer, §10 day-count conventions), [interest_engines_core_banking_guide.md](../banking/interest_engines_core_banking_guide.md), [posting_engine_core_banking_guide.md](../banking/posting_engine_core_banking_guide.md), [core_banking_processes_guide.md](../banking/core_banking_processes_guide.md) §7 (cut-off in the EOD pipeline), [fineract_interest_background_jobs_guide.md](../banking/fineract_interest_background_jobs_guide.md).
- **Domain and migration context:** [domain_driven_design_guide.md](domain_driven_design_guide.md) (anti-corruption layer, the anemic model argument), [legacy_migration_with_coding_agents_guide.md](legacy_migration_with_coding_agents_guide.md) (parallel runs at scale), [schema_evolution_data_drift_guide.md](schema_evolution_data_drift_guide.md) (why a fixture file is a schema coupling).
- **Harnesses and adjoining layers:** [mock_server_guide.md](mock_server_guide.md) (stubs at the service boundary), [data/data_pipeline_guide.md](data/data_pipeline_guide.md), [ai_llm/agent_harness_engineering_guide.md](ai_llm/agent_harness_engineering_guide.md), [ai_llm/agents_work_fall_apart_guide.md](ai_llm/agents_work_fall_apart_guide.md), [readme.md](../readme.md).

**Primary sources referenced (all read 2026-12-21):**

- **Seams and legacy code:** Feathers, *Working Effectively with Legacy Code* (Prentice Hall, 2004) — ch. 4 excerpt at InformIT, 2005-01-21: [part 1](https://www.informit.com/articles/article.aspx?p=359417), [Seams](https://www.informit.com/articles/article.aspx?p=359417&seqNum=2), [Seam Types](https://www.informit.com/articles/article.aspx?p=359417&seqNum=3) · Feathers, ["Characterization Testing"](https://michaelfeathers.silvrback.com/characterization-testing), 2016-08-08 · Fowler, ["Legacy Seam"](https://martinfowler.com/bliki/LegacySeam.html), 2024-01-04
- **Architecture:** Cockburn, ["Hexagonal Architecture (Ports & Adapters)"](https://alistair.cockburn.us/hexagonal-architecture/), HaT Technical Report 2005.02, 2005-09-04
- **Testing style:** Bernhardt, ["Functional Core, Imperative Shell"](https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell), 2012-07-12 · Fowler, ["Mocks Aren't Stubs"](https://martinfowler.com/articles/mocksArentStubs.html), 2004-07-08 / rev. 2007-01-02 · Meszaros, [xUnit Patterns](http://xunitpatterns.com/Test%20Double.html), *xUnit Test Patterns* (Addison-Wesley, 2007)
- **Test data and origin claims:** Fowler, ["Object Mother"](https://martinfowler.com/bliki/ObjectMother.html), 2006-10-24 · Fowler, ["Test Pyramid"](https://martinfowler.com/bliki/TestPyramid.html), 2012-05-01
- **Measurement:** Inozemtseva & Holmes, ["Coverage is not strongly correlated with test suite effectiveness"](https://dl.acm.org/doi/10.1145/2568225.2568271), ICSE 2014 · Jia & Harman, ["An Analysis and Survey of the Development of Mutation Testing"](https://doi.org/10.1109/TSE.2010.62), IEEE TSE 37(5), 2011 · [PIT mutation testing](https://pitest.org/)
- **Properties:** Claessen & Hughes, ["QuickCheck"](https://dl.acm.org/doi/10.1145/351240.351266), ICFP 2000
- **The case against:** Hansson, ["Test-induced design damage"](https://dhh.dk/2014/test-induced-design-damage.html), 2014

### 17.3 The Close

The thesis of this guide is narrow enough to be checkable. **Testability is a property of the code.** A decision that reads the clock, the network, a random source or a global from inside its own body cannot be observed without them, and no amount of test-suite craft changes that; only the code can change. The four dependencies in §3 are not a style guide, they are the four places where a decision is hidden, and the fix in each case is the same move — take the read out of the body and let the value arrive as a parameter.

The second claim is the one that costs the most to act on. **The doubles are a symptom.** A suite with twelve mocks in it is telling you the unit has twelve collaborators, and the answer to "how do I test this" is very often "why does it talk to twelve things". §7 teaches doubles precisely because a guide that refused to would be useless; §6 and §14 show the outcome the guide actually wants, which is a test with no doubles at all, asserting a number on a calculator.

What the case against (§13) genuinely wins is the last word of any honest version of this argument: **testability is a signal, not an oracle.** Hard-to-test code usually has something wrong with it, and sometimes the thing that is "wrong" is that the code is a composition root, a thin framework adapter, a presentation template, or code with a week to live. Hansson's definition of test-induced design damage — indirection that buys testability by costing clarity — names the failure mode this guide has spent seventeen sections warning against, and the warning is not braced against its own recommendation: the same question that justifies a seam is the question that should delete one. *Which decision is hidden, and what is it worth to see it?*

So the discipline is short. Answer four questions before writing the class: where does time come from, where does randomness come from, where is I/O called, and where is state kept. Return decisions rather than performing them, because a returned value is observable and a database write is not. Spend seams where the decisions live, and leave the glue alone. And when the doer of the work is a shell that reads the clock once and calls four pure functions, you have reached the position Bernhardt described in 2012 and this guide has been walking toward since §1: isolated testing, with no test doubles.

The claim that started it all is also the claim that ends it, and it is deliberately a modest one: **a testable unit is one whose decisions can be observed without its surroundings — and that is a thing you build, not a thing you measure.**

---

*Jack Liu Shurui, Solution Architect — 2026-12-21*
