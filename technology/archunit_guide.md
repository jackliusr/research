# ArchUnit: Architecture Rules as Executable Tests in Java

> **Author:** Jack Liu Shurui, Solution Architect  
> **Reviewed:** 2027-01-02  
> **Repository:** https://github.com/jackliusr/research

---
**Table of Contents**

1. [Overview: The Thesis, the Boundary, the Gap](#1-overview-the-thesis-the-boundary-the-gap)
2. [What ArchUnit Is, and What It Is Not](#2-what-archunit-is-and-what-it-is-not)
3. [The Vocabulary This Guide Uses](#3-the-vocabulary-this-guide-uses)
4. [The Rule Model: "classes that X should Y"](#4-the-rule-model-classes-that-x-should-y)
5. [Installation and the Module Map](#5-installation-and-the-module-map)
6. [Importing Bytecode: Locations, Options, and What the Import Costs](#6-importing-bytecode-locations-options-and-what-the-import-costs)
7. [The Core API: Domain Objects, Accesses, Missing Classes, Patterns](#7-the-core-api-domain-objects-accesses-missing-classes-patterns)
8. [The Lang API: Predicates, Conditions, Custom Concepts](#8-the-lang-api-predicates-conditions-custom-concepts)
9. [The Library API: Layers, Onion, Slices and Cycles](#9-the-library-api-layers-onion-slices-and-cycles)
10. [Modularization: ArchModules, Spring Modulith, jMolecules, JPMS](#10-modularization-archmodules-spring-modulith-jmolecules-jpms)
11. [PlantUML Diagrams as Rules, and the Metrics API](#11-plantuml-diagrams-as-rules-and-the-metrics-api)
12. [Freezing: the Ratchet and Its Arithmetic](#12-freezing-the-ratchet-and-its-arithmetic)
13. [JUnit Support: Engine, Cache, Filtering, Grouping](#13-junit-support-engine-cache-filtering-grouping)
14. [Advanced Configuration: the Properties That Change the Answer](#14-advanced-configuration-the-properties-that-change-the-answer)
15. [The Limits of the Bytecode Model, and the Neighbouring Tools](#15-the-limits-of-the-bytecode-model-and-the-neighbouring-tools)
16. [The Case Against, at Full Strength, and a Cymbal Bank Adoption Plan](#16-the-case-against-at-full-strength-and-a-cymbal-bank-adoption-plan)
17. [The Claims Audit, What Could Not Be Verified, Glossary and The Close](#17-the-claims-audit-what-could-not-be-verified-glossary-and-the-close)

---

**Verification note for this pass.** Every version number, date, class name, method name and property default below was checked on **2027-01-02 (UTC)**. The primary source is the complete single-page ArchUnit user guide as served by archunit.org on that date (1,686 lines, chapters 1-10), read in full; release and repository facts come from the GitHub releases page and repository page for `TNG/ArchUnit`; the module and file inventory comes from the repository tree of `main` (2,686 file paths, fetched 2027-01-02). Where the guide quotes, it quotes the source. Where a number is invented to make an argument visible, the text says **illustrative** and shows the arithmetic. Section 17 is the audit of every claim here, including three claims that were checked and found false or unsupported and are therefore not used.

One caveat found at source and worth fixing in the reader's head immediately: **archunit.org's own News block still lists 1.5.0 (4 Aug 2026) as the newest release.** GitHub releases and Maven Central both say 1.5.1, published 25 Sep 2026. If you check the website to confirm a version, you will get the previous one.

## 1. Overview: The Thesis, the Boundary, the Gap

### 1.1 The thesis, stated so that it can be attacked

**In a Java codebase, the architecture rules that matter are exactly the ones `javac` cannot check, and the only durable form for such a rule is an assertion that fails a build. A rule that is not executable is a comment: it survives review, and it dies in the third sprint.**

ArchUnit is the most widely used Java implementation of that idea. It imports compiled classes into a Java object graph and lets you write assertions over that graph in almost-English:

```java
classes().that().resideInAPackage("..service..")
    .should().onlyBeAccessed().byAnyPackage("..controller..", "..service..");
```

The thesis has a sting in the tail that Section 16 makes the case against at full strength: an ArchUnit rule can only assert what the bytecode records, and only in the form ArchUnit inferred it. An ArchUnit rule therefore proves a property of an **inferred static graph**, not of the architecture and not of the program. Those two statements — "the only durable rule is a failing assertion" and "the assertion only sees an inference" — are both true, and a guide that prints only the first is sales copy.

### 1.2 The boundary: what this guide answers, and what it refuses to answer

- It answers: what ArchUnit 1.5.1 actually ships, module by module; which rules are expressible and how; what a violation looks like; how frozen violations and empty-match rules behave under pressure; and where the model lies.
- It refuses to answer: which architecture you should have. ArchUnit enforces a decision; it does not make one. If the decision is not written down, the rule encodes whoever wrote it last. Treat the rule file as a decision record — see [architecture_decision_record_guide.md](architecture_decision_record_guide.md), which already mentions in one line that a rule tool "such as ArchUnit can help validate" a decision.
- It refuses to quote performance numbers. The user guide contains **no** timing or throughput numbers for import or rule evaluation; nothing in this guide about import cost is anything other than illustrative arithmetic, and is labelled as such.

### 1.3 The gap in this repository, measured

Measured on 2027-01-02 across 747 `.md` files in this repository, before this guide existed:

- `ArchUnit` (case-insensitive) appeared in exactly **2** files: [architecture_decision_record_guide.md](architecture_decision_record_guide.md), line 225, as a parenthetical ("such as ArchUnit can help validate this"); and [apache_eventmesh_guide.md](apache_eventmesh_guide.md), twice, as evidence about a third-party project's internal boundary enforcement.
- `fitness function` appeared in **3** files. `Spring Modulith` appeared in **0** files.

So the repository discusses architecture enforcement twice, cites it as evidence once, and explains it zero times. That is the gap this guide closes.

## 2. What ArchUnit Is, and What It Is Not

### 2.1 The one-sentence description, from the source

- Repository description (GitHub, 2027-01-02): *"A Java architecture test library, to specify and assert architecture rules in plain Java."*
- User guide, §1: *"a free, simple and extensible library for checking the architecture of your Java code. That is, ArchUnit can check dependencies between packages and classes, layers and slices, check for cyclic dependencies and more. It does so by analyzing given Java bytecode, importing all classes into a Java code structure. ArchUnit's main focus is to automatically test architecture and coding rules, using any plain Java unit testing framework."*

Two things in that sentence carry the whole design: **bytecode** is the input, and **any test framework** is the runner. Both are load-bearing and both have consequences that Section 15 develops.

### 2.2 It is a fitness function — and which kind

The framing that fits ArchUnit is the architectural fitness function. The definition, as quoted by InfoQ on 14 April 2025 and attributed there to Ford, Parsons, Kua and Sadalage:

> "An architectural fitness function is any mechanism that provides an objective integrity assessment of some architecture characteristic or combination of architecture characteristics."

Be careful with the sourcing: that quotation reached this guide through InfoQ's article (fetched 2027-01-02); the O'Reilly product page for the book could not be fetched in this pass, so the book's printing, edition and page reference are **not** verified here and are not printed. The definition itself is redundant across sources and is safe to use as a definition.

This guide's own classification (not the book's, which was not read at source): an ArchUnit rule is an **automated, static, test-triggered** fitness function. Automated — a JUnit run decides pass or fail; static — it reads bytecode, so nothing has to be running and no database is needed; test-triggered — it fires when the suite runs, not when code compiles (the JPMS comparison in §10.5 is the honest version of that limitation).

### 2.3 What it reads, and what it therefore cannot see

ArchUnit reads **class files** (plus jars), through `ClassFileImporter`, modelled as `Location` values that are `file:` or `jar:` URIs. It does not read source, and it does not observe a running JVM. Consequences stated flatly:

- Reflection, string-based dispatch, dependency-injection wiring, expression languages, generated-at-runtime proxies and configuration files are all outside the model. A call made through an interface looks like a dependency on the interface; the implementation chosen at runtime is invisible.
- Anything the compiler erases or lowers (generics' type arguments beyond the signature, lambda bodies, bridge methods) reaches ArchUnit only in the shape the class file kept.
- A dependency the importer fails to infer is simply **not there** — and whether it is inferred is a library decision that changes between releases (Section 15.4 gives three release notes proving exactly that).

### 2.4 What is not in the box

Verified against the repository tree (2,686 paths on `main`, 2027-01-02) and the user guide:

- **There is no `JavaNamingConventions` class**, and none of its rule-bearing cousins; no class with that name exists anywhere in the tree. Teams that want naming conventions write them as `haveSimpleNameStartingWith(..)` / `haveSimpleNameEndingWith(..)` / `haveNameMatching(..)` rules, as in §4.2. Naming is one of the few areas where a linter is the better instrument.
- **There is no `@FreezeRules` annotation.** Freezing is done by wrapping the rule: `FreezingArchRule.freeze(rule)`. Any code review that expects an annotation will not find one.
- **Not a linter or formatter**, and **not a substitute for a module system**. It does not parse source, so formatting and unused imports are out of reach — and the guide says the module-system part itself, in a boxed note quoted in full in §10.5.
- **Not a runtime architecture checker**, and not a metrics dashboard with thresholds: it will not tell you what calls what in production, and §11.3 shows it computes the metrics while supplying no gate values.

### 2.5 Version, date and currency, all verified on 2027-01-02

- **Latest release: ArchUnit 1.5.1, published 25 September 2026.** GitHub releases: entry "ArchUnit 1.5.1", *released this 25 Sep 07:27*, marked **Latest**. Cross-checked at Maven Central: `maven-metadata` `lastUpdated 20260925070754`, and the `archunit/1.5.1/` directory listing dated 2026-09-25 07:03.
- Prior releases: **1.5.0** (4 Aug 2026), **1.4.2** (18 Apr 2026), **1.4.1** (7 May 2025).
- **The website lags:** archunit.org's News block still shows 1.5.0 (4 Aug 2026) as newest. Use GitHub releases, or the Maven metadata, to resolve a version question.
- Repository, 2027-01-02: **4.0k stars, 362 forks, 2,831 commits, 49 watching**. Latest commit on `main` at fetch time: **29 Dec 2026**, "add areAbstract/areStatic/areFinal to the classes fluent API" — i.e. the fluent API is still growing between minor releases.
- Licence: **Apache License 2.0**. The README licence section also records that the project redistributes **ASM** (BSD) and **Google Guava** (Apache 2.0). If your organisation's licence review is mechanical about transitive shaded code, that is the trivial answer.

## 3. The Vocabulary This Guide Uses

### 3.1 The three layers

The user guide divides ArchUnit into layers (§5) and the division is the mental model:

- **Core** — *"the basic infrastructure, i.e. how to import byte code into Java objects"*. `ClassFileImporter`, `JavaClasses`, `JavaClass`, `Location`, `ImportOption`.
- **Lang** — *"the rule syntax to specify architecture rules in a succinct way"*. `ArchRuleDefinition` and the fluent `classes()...should()...` chain.
- **Library** — *"more complex predefined rules, like a layered architecture with several layers"*. `Architectures`, `SlicesRuleDefinition`, `ModuleRuleDefinition`, `GeneralCodingRules`, `FreezingArchRule`, the PlantUML rules, the metrics.

Library builds on Lang, Lang builds on Core. When a rule is hard to express in Lang, §8.3's extension points are in Core, not Lang — that is why custom predicates feel different from everything else.

### 3.2 The shape of every rule

> *classes that `${PREDICATE}` should `${CONDITION}`*

Everything in the Lang API is a way of filling in two blanks: a filter over imported objects, and an assertion applied to each survivor. When a rule fails, the error message is largely the sentence reassembled from the two blanks, which is why ArchUnit failures are readable without a stack trace (§4.4).

### 3.3 Domain vocabulary

- `JavaClasses` — a collection of `JavaClass`. Obtained from `new ClassFileImporter().importPackages("com.mycompany.myapp")`.
- `JavaClass` — one imported class file. `classes.get(Object.class)` retrieves one; `clazz.getSimpleName()` returns `"Object"`.
- `JavaMember` — either `JavaField`, `JavaMethod`, `JavaConstructor`, or `JavaStaticInitializer`.
- **Code unit** — anything that can access other code: a method, a constructor (including a class initializer), or a static initializer.
- **Access** — the graph edge. At the lowest level it runs from a code unit to a field (`JavaFieldAccess`), a method (`JavaMethodCall`) or a constructor (`JavaConstructorCall`).
- `fromSelf` / `toSelf` — the guide's convention to disambiguate direction, e.g. `javaClass.getAccessesFromSelf()`, `javaField.getAccessesToSelf()`.
- `FieldAccessTarget` — what a `JavaFieldAccess` actually points at. Not a `JavaField`: the bytecode records the declaring class, while the field may be declared in a superclass. This distinction is the root of the "zero or many targets" behaviour in §7.2.
- **Stub** — a `JavaClass` synthesised for a class that was referenced but not imported and not found on the classpath: it has the FQN and the member called, and lacks superclasses, annotations and everything else bytecode would have supplied.
- **Location** — *"principally an URI"*; a `file:` URI or a `jar:` URI.
- **Slice** — a group of classes formed by capturing a package segment, used to assert acyclicity or independence between groups.
- **Module** — an `ArchModule`: a named unit over packages or over an annotation, with declared dependencies and declared exposed packages.
- **Violation store** — where `FreezingArchRule` writes the known violations; by default *"a simple `ViolationStore` based on plain text files"*.
- **Ratchet** — the freezing behaviour that stored violations are *automatically reduced* when they are fixed, so the recorded debt can only go down.
- **Empty should** — the case where the filter selects nothing and the assertion therefore proves nothing. ArchUnit fails such a rule by default (§14.4).

### 3.4 Package identifiers: the five elements

Every place that takes a package pattern — `resideInAPackage(..)`, `resideInAnyPackage(..)`, `slices().matching(..)`, `modules().definedByPackages(..)`, PlantUML stereotypes — delegates to `com.tngtech.archunit.core.domain.PackageMatcher`. Its syntax is AspectJ type patterns extended with capturing groups:

- `*` — matches one package segment: any non-empty sequence of characters not containing a dot.
- `..` — matches any number of segments, including zero.
- `(*)` — like `*`, and **captures** the matched segment for later use (slice identifiers).
- `(**)` — like `..`, and captures the matched segments.
- `[a|b]` — alternation; allowed only inside `[...]` or `(...)`.

Two traps the guide calls out explicitly: **`(..)` is not a valid capturing group** — use `(**)`; and `()` and `[]` cannot be nested in each other. Groups are 1-based, in the order the capturing groups appear, retrievable via `PackageMatcher.Result#getGroup(int)`.

And the trap that costs the most time: **the pattern is matched against the package name, not the fully qualified class name.** For `com.myapp.service.SomeService`, the string tested is `com.myapp.service`. So `..SomeService` matches nothing; use `haveSimpleName("SomeService")` or `haveNameMatching(".*SomeService")`.

### 3.5 The worked example, in three lines

Five classes in `com.myapp.controller`, `com.myapp.service`, `com.myapp.service.impl`, `com.myapp.persistence.dao`, `com.myapp.persistence.dao.jpa`. The guide's table, restated: `com.myapp.service` matches only itself; `com.myapp.*` matches `controller` and `service` (one more segment); `com.myapp..` matches **all five**: `..service` matches `com.myapp.service` only, while `..service..` matches it **and** `.impl`; and `com.myapp.(*)..` matches all five with group 1 = the first sub-package (`controller`, `service`, `service`, `persistence`, `persistence`) — the typical `slices().matching(..)` shape. Read that once and the `..service..` versus `..service` distinction stops being folklore: the trailing `..` turns a leaf match into a subtree match.

## 4. The Rule Model: "classes that X should Y"

### 4.1 The entry points

`com.tngtech.archunit.lang.syntax.ArchRuleDefinition` is the only entry point to the Lang syntax. Its static methods: `classes()`/`noClasses()`, `methods()`/`noMethods()`, `members()`/`noMembers()`, `fields()`/`noFields()`, `codeUnits()`/`noCodeUnits()`, `constructors()`/`noConstructors()`, and `priority(Priority.LOW)`. The `no*` variants invert the assertion: `noClasses().that().resideInAPackage("..service..").should().accessClassesThat().resideInAPackage("..controller..")` is the readable form of "services must not reach controllers".

### 4.2 The grammar of a rule

- `.that(predicate)` — filter; `.that()` opens the fluent predicate chain.
- `.should(condition)` — assertion; `.should()` opens the fluent condition chain.
- `.or()` — disjoins two predicates (the guide joins `resideInAPackage("..service..")` and `resideInAPackage("..persistence..")`).
- `.orShould()` — disjoins two conditions (`accessClassesThat().resideInAPackage("..controller..")` or `accessClassesThat().resideInAPackage("..ui..")`).
- `.and()` — conjoins predicates (used in §4.5's member example).
- `.because("...")` — appends a reason to the rule text (*"it is good practice to document the reason for this rule"*); `.as("...")` — replaces the generated description entirely, when joined predicates no longer read as a sentence.
- `.allowEmptyShould(true)` — per-rule override of the empty-match failure (§14.4).
- `rule.check(importedClasses)` — evaluate. Returns nothing; failure is an `AssertionError`.

### 4.3 The verified predicate and condition inventory

From the guide's own examples (§4.1-§4.5), listed because a list of names is what a reader checks.

Predicates used on classes: `resideInAPackage(..)`, `resideInAnyPackage(..)`, `haveNameMatching(..)`, `haveSimpleName(..)`, `haveSimpleNameStartingWith(..)`, `haveSimpleNameEndingWith(..)`, `implement(..)`, `areAssignableTo(..)`, `areAnnotatedWith(..)`, `arePublic()`, `areDeclaredInClassesThat()`.

Conditions used on classes: `onlyBeAccessed().byAnyPackage(..)`, `accessClassesThat()`, `dependOnClassesThat()`, `onlyHaveDependentClassesThat()`, `beAnnotatedWith(..)`.

Prose-only in the guide, not confirmed as an exact spelling: `onlyHaveDependenciesInAnyPackage(..)` appears **only** inside the PlantUML prose (the user guide's §8.5, reproduced in §11.1 here); `onlyDependOnClassesThat` and `onlyAccessClassesThat` appear in no example. This guide does not use them — an invented method name costs the reader a compile cycle.

```java
// user guide §4.4/§4.5 combined: anything assignable to EntityManager may only be
// depended on by @Transactional code in ..persistence..
classes().that().areAssignableTo(EntityManager.class)
    .should().onlyHaveDependentClassesThat().resideInAnyPackage("..persistence..");
```

### 4.4 What a violation looks like

A failed rule throws `AssertionError`. The guide's sample message, verbatim (§7.1), line breaks as printed:

```
java.lang.AssertionError: Architecture Violation [Priority: MEDIUM] -
Rule 'no classes that reside in a package '..service..'
should access classes that reside in a package '..controller..'' was violated (1 times):
Method <some.pkg.service.SomeService.callController()>
calls method <some.pkg.controller.SomeController.execute()>
in (SomeService.java:14)
```

Three properties carry the ergonomics: **the rule text is in the failure** (the sentence you wrote is the sentence CI prints); **the violation is a fact** — origin member, target member, file, line — which makes it actionable by someone who has never seen the rule file; and **all violations are reported**, not just the first. On a legacy codebase that is also why the first run is frightening, and why §12 exists.

**Priority.** *"Most entrypoints in `ArchRuleDefinition` create `ArchRule`s that evaluate to `EvaluationResult`s with `Priority.MEDIUM`"*; `ArchRuleDefinition.priority(Priority.LOW)` produces another priority and the message reads `Architecture Violation [Priority: LOW]`. It is the only severity channel in the core library: a rule does not warn, it fails, and priority is a label for downstream tooling to sort on.

### 4.5 Member rules

```java
ArchRule rule = ArchRuleDefinition.methods()
    .that().arePublic()
    .and().areDeclaredInClassesThat().resideInAPackage("..controller..")
    .should().beAnnotatedWith(Secured.class);
```

A member predicate (`arePublic`), then `areDeclaredInClassesThat()` to climb to the declaring class, then a member condition. The four `no*` negations mean the same grammar applies to fields, constructors and code units.

### 4.6 The hole in the rule model that no tool closes

A rule's filter is a **string pattern evaluated at test time**. No compiler resolves it, no IDE warns:

- Rename the package and the rule silently matches a different set, or nothing. ArchUnit's answer to "nothing" is the empty-should failure (§14.4) — a good default that turns the loudest case into a red build.
- The quiet case is unaddressed: a rule matching **too many** classes is non-empty, passes, and now claims more than it was written to claim. `classes().that().resideInAPackage("..service..").should().beAnnotatedWith(Service.class)` reads identically whether it selects 40 classes or 400, and neither `allowEmptyShould` nor a reviewer can see the difference, because the pattern did not change. Mitigations are crude and work — assert the selection size in a companion test, or pin the meaning with `(*)` capturing groups so slices are enumerable — but neither is in the library. §16.3 argues this is the deepest structural weakness of the approach.

## 5. Installation and the Module Map

### 5.1 Maven and Gradle, at 1.5.1

The JUnit 5/6 artifacts follow the JUnit Jupiter pattern: one artifact with the compile-time API, another with the `TestEngine`, and a convenience artifact that pulls both with the right scope.

```groovy
// build.gradle — JUnit 6
dependencies {
    testImplementation 'com.tngtech.archunit:archunit-junit6:1.5.1'
    // JUnit 5 instead: 'com.tngtech.archunit:archunit-junit5:1.5.1'
}
```

```xml
<!-- pom.xml — JUnit 4. JUnit 5/6 use the artifacts above; groupId com.tngtech.archunit, scope test -->
<artifactId>archunit-junit4</artifactId>
```

For a framework that is not JUnit at all, take the core artifact (`com.tngtech.archunit:archunit:1.5.1`): §2.3 of the guide says *"ArchUnit works with any test framework that executes Java code"*, because a rule is just a method call that throws.

### 5.2 The module map, and what each module is for

- **`archunit`** — the core: `ClassFileImporter`, the domain objects, the rule-syntax infrastructure.
- **`archunit-junit4`** — JUnit 4 integration, *"in particular the `ArchUnitRunner` to cache imported classes"*.
- **`archunit-junit5-api` / `-engine` / `-engine-api`** and **`archunit-junit6-api` / `-engine` / `-engine-api`** — JUnit 5 and JUnit 6 integrations.
- **`archunit-example`** — *"example architecture rules and sample code that violates these rules"*.

The three-way split is worth internalising: the **`-api`** module is *"the user API to write tests"*; **`-engine`** is *"the runtime engine to run those tests"*; **`-engine-api`** is *"API code for tools that want more detailed control over running ArchUnit JUnit tests, in particular a `FieldSelector` which can be used to instruct the `ArchUnitTestEngine` to run a specific rule field."* That last one is why a build tool or IDE can run **one** architecture rule instead of the whole class.

### 5.3 Where the annotations actually live

Shared JUnit annotations, per the repository tree, sit in `archunit-junit/src/api/java/com/tngtech/archunit/junit/`: `ArchTest`, `AnalyzeClasses`, `ArchIgnore`, `ArchTests`, `CacheMode`, `LocationProvider`, `ArchTag`, `ArchTags`. The JUnit 5 and 6 API modules each contain `AnalyzeClasses`, `ArchTag`, `ArchTags`, `ArchTest`. Two honest observations:

- **`ArchTag` / `ArchTags` exist in the tree and are not described anywhere in the user guide.** The names suggest rule tagging for selective execution, but this guide will not guess at semantics — that is how a build script acquires an annotation that does not exist. The verified, documented filtering mechanism is `junit.testFilter` (§13.4).
- The duplicated set per module means a JUnit 5 and a JUnit 6 project on one classpath collide; in practice you pick one.

### 5.4 Example code, in two places

The tree splits `archunit-example` into `example-plain`, `example-junit4`, `example-junit5` and `example-junit6` — the same rules four times, beside the boilerplate each integration needs. Separately **`TNG/ArchUnit-Examples`** is *"for the last released version"*, and it is where the guide's own links point (`ModulesTest.java` in `example-junit6`; `shopping_example.puml` in `example-plain`). If in-tree and released examples disagree, trust the released one for your version.

### 5.5 Which artifact to choose

- **New project, JUnit 5 or 6** → `archunit-junit6` (or `-junit5`), `@AnalyzeClasses` + `@ArchTest`; the path §3.3 of the guide walks through, and the one that gets the caching (§13).
- **Legacy JUnit 4** → `archunit-junit4` plus `@RunWith(ArchUnitRunner.class)`.
- **Not JUnit, or a build-time CLI check** → `archunit` core, `new ClassFileImporter()`, `rule.check(classes)`; you own the caching.
- **Gradle with custom source sets** → note the 1.5.0 release note *"ImportOption.DoNotIncludeTests / OnlyIncludeTests consider custom Gradle source sets"* (#1660). Before it, `DO_NOT_INCLUDE_TESTS` imported the wrong thing — the worst kind of wrong: plausible and silent. On 1.4.x with custom source sets, this alone justifies the upgrade.
- **A Maven build that wants rules without JUnit** → the guide (§2.4) names one third party: *"There exists a Maven plugin by Société Générale to run ArchUnit rules straight from Maven"* — `github.com/societe-generale/arch-unit-maven-plugin`. This guide has not reviewed its code or release history and claims nothing about maturity; it is listed because the manual lists it. There is no Gradle equivalent in the manual.

## 6. Importing Bytecode: Locations, Options, and What the Import Costs

### 6.1 The ways in

- `new ClassFileImporter().importPackages("com.mycompany.myapp")` — from the classpath, by package. The guide also uses the singular `importPackage(..)`, and `importPackagesOf(..)` for "the packages these classes live in" (the refactor-safe variant, same idea as `@AnalyzeClasses(packagesOf = ..)`, §13.2).
- `new ClassFileImporter().importPath("/some/path")` — from a directory of class files, needing no classpath.
- `new ClassFileImporter().importClasspath()` — the whole classpath.

*"The import process is completely independent of the classpath, so it would be well possible to import any path from the file system."* That is what lets you analyse a jar from a build pipeline or a deployed artifact without a test classpath. The importer *"offers several other methods"*, including locations given as URLs or as JAR files.

### 6.2 Filtering what gets imported

A custom `ImportOption` is one method, `includes(Location)`:

```java
ImportOption ignoreTests = new ImportOption() {
    @Override public boolean includes(Location location) {
        return !location.contains("/test/"); // ignore any URI containing '/test/'
    }
};
JavaClasses classes = new ClassFileImporter().withImportOption(ignoreTests).importClasspath();
```

Two predefined options cover the common cases: `ImportOption.Predefined.DO_NOT_INCLUDE_JARS` and `ImportOption.Predefined.DO_NOT_INCLUDE_TESTS`. Both are opt-in, and **`importClasspath()` with no options imports tests and jars** — the single most common first-run surprise: violations in test fixtures, or thousands from jars. Add the options before you write the second rule, not after.

A `Location` is *"principally an URI"*; the guide's two examples are what your string matches against:

- `file:///home/dev/my/project/target/classes/some/Thing.class`
- `jar:file:///home/dev/.m2/repository/some/things.jar!/some/Thing.class`

So `!location.contains("/test/")` matches a **filesystem path fragment inside a URI** — which works on Maven's `target/test-classes` only if you match what Maven emits. Prefer the predefined options, and test a custom filter against a real directory listing.

### 6.3 The cost, and the honest absence of a number

The guide states the cost qualitatively and **gives no figures**: repeated import *"for bigger projects ... will have a significant performance impact, since the import can take a noticeable amount of time"*. There is no benchmark, no classes-per-second and no memory figure in the 1,686 lines of the user guide. Any blog quoting "10k classes in N seconds" is reporting its own machine.

What the guide does give is the arithmetic of how many times you pay:

- **Without** JUnit support, the number of imports equals the number of test methods that construct an importer. A suite with **40** rule methods each doing `new ClassFileImporter().importClasspath()` performs **40** imports — 40 × the largest single step in the run.
- **With** JUnit support, the count is one import per distinct set of locations per JVM plus reuse inside the test class: **1** for that same suite is the intended behaviour (§13.3). The 40-versus-1 arithmetic is the guide's own reasoning (*"caching of imported classes between test runs"*), not a measured speed-up, and it is the reason to use the JUnit integration even if you dislike annotations.
- The cache is not free of surprise: the by-location cache holds classes through **soft references**, so a full GC can drop them and the next test class re-imports.

### 6.4 The second decision: what to do about classes you did not import

Importing `com.mycompany.myapp` immediately meets references outside it, starting with `java.lang.Object`. Three policies, configured globally, not per rule (§14.2): (1) **resolve from the classpath** (default) — the information is present and the lookup costs performance; (2) **stub** — *"a `JavaClass` that has all the known information, like the fully qualified name or the method called"* but *"might naturally lack some information, like superclasses, annotations or other details"*; (3) **resolve only selected packages** and stub the rest, via `classResolver=...SelectedClassResolverFromClasspath` plus `classResolver.args`.

Stubbing quietly changes verdicts: a rule about annotations or superclasses passes or fails differently depending on whether a referenced class was stubbed. That is not a bug; it is the boundary of the evidence. §15.1 takes it further.

## 7. The Core API: Domain Objects, Accesses, Missing Classes, Patterns

### 7.1 A reflection API with an access graph bolted on

*"Much of ArchUnit's core API resembles the Java Reflection API"* — `JavaMethod`, `JavaField`, `getName()`, `getMethods()`, `getRawType()`, `getRawParameterTypes()`. What reflection lacks and ArchUnit adds:

- the edges: `JavaMethodCall`, `JavaConstructorCall`, `JavaFieldAccess` — and **code units**, *"anything that can access other code"*: method, constructor (including class initializer), static initializer;
- `javaClass.getAccessesFromSelf()` (what this class reaches) and `javaField.getAccessesToSelf()` (who reaches this field).

*"ArchUnit imports the whole graph of classes and their relationship to each other."* The guide is explicit about the mechanics: checking accesses **from** a class is *"pretty isolated (the bytecode offers all this information)"*, while checking accesses **to** a class *"requires the whole graph to be built first."*

### 7.2 The access target: why a call can resolve to zero or to two

This is the most important detail in the Core API, and it decides whether you trust an output.

The bytecode records an access from `ClassAccessing.accessField()` to `ClassBeingAccessed.accessedField` — but if no such field is declared there because it is inherited, the recorded target still names the declaring class. Hence **a `JavaFieldAccess` targets a `FieldAccessTarget`, not a `JavaField`**; in the guide's words, *"ArchUnit models the situation, as it is found within the bytecode, and an access target is not an actual member within another class."*

Two consequences, both stated by the guide:

- **A target can resolve to zero members.** If the superclass was not imported, *"ArchUnit would have no way of knowing where the actual targeted field resides"* — resolution returns nothing. Not an error; a silent gap.
- **A method call can resolve to more than one method.** In the guide's diamond, `C.targetMethod()` resolves to both `A.targetMethod()` and `B.targetMethod()`, and `A.targetMethod.getCallsToSelf()` and `B.targetMethod.getCallsToSelf()` return the same call. *"While this situation will always be resolved in a specified way for a real program, ArchUnit cannot do the same."*

So an ArchUnit violation is a statement about **candidate resolutions in an imported graph** — a superset of what the JVM would do, and, when classes are missing, a subset of the real dependencies. Rules that pass on an incomplete import are the failure mode to design against.

### 7.3 `reflect()`, annotations, and the classpath

`javaClass.reflect()` gives the reflection `Class<?>`, `javaMethod.reflect()` the reflection `Method` — and *"this will throw an `Exception`, if the respective classes are missing on the classpath (e.g. because they were just imported from some file path)"*. Annotations behave the same way: without them on the classpath you must go untyped —

```java
JavaAnnotation<?> annotation = javaClass.getAnnotationOfType("some.pkg.CustomAnnotation");
Object value = annotation.get("value"); // untyped, since it might not be on the classpath
```

— and with them on the classpath you get `javaClass.getAnnotationOfType(CustomAnnotation.class)` back as a typed `CustomAnnotation`. Then the sentence that makes all of this a footnote:

> *"ArchUnit's own rule APIs ... never rely on the classpath though."*

Rules written as `classes()...should()...` therefore do not change verdicts depending on whether classes came from a directory or a jar. **Only your own code can break that**, and it breaks it the moment a custom predicate calls `reflect()` or reads a typed annotation. Expect it to work on a laptop and throw in a pipeline that imports from a class directory (§15.3).

Every imported class knows its URI, and `javaClass.getSource()` exposes it; MD5 sums sit behind `enableMd5InClassSources=true` (default off, *"since this has a performance impact"*), after which `javaClass.getSource().get().getMd5sum()` works — useful when a rule result differs between two machines and you need to prove the bytecode differed (§14.3).

## 8. The Lang API: Predicates, Conditions, Custom Concepts

### 8.1 The two extension types

> *classes that `${PREDICATE}` should `${CONDITION}`*

The API exposes exactly those two concepts:

- **`DescribedPredicate<T>`** — abstract; the constructor takes the predicate's *description* (the words that end up in the rule text); method `boolean test(T)`.
- **`ArchCondition<T>`** — `void check(T item, ConditionEvents events)`, adding failures with `SimpleConditionEvent.violated(item, message)`.

The description is not decoration: *"if the rule fails, the error message will be built from the supplied descriptions"*. Write it in the grammar of the built-ins (`"have a field annotated with @Payload"`), or your CI messages will read like a bug report about a bug report. The canonical pair, compressed to its shape:

```java
DescribedPredicate<JavaClass> haveAFieldAnnotatedWithPayload =
    new DescribedPredicate<JavaClass>("have a field annotated with @Payload") {
        @Override public boolean test(JavaClass input) { return /* iterate fields */; }
    };

ArchCondition<JavaClass> onlyBeAccessedBySecuredMethods =
    new ArchCondition<JavaClass>("only be accessed by @Secured methods") {
        @Override public void check(JavaClass item, ConditionEvents events) {
            for (JavaMethodCall call : item.getMethodCallsToSelf()) {
                if (!call.getOrigin().isAnnotatedWith(Secured.class)) {
                    events.add(SimpleConditionEvent.violated(call,
                        String.format("Method %s is not @Secured", call.getOrigin().getFullName())));
                }
            }
        }
    };

classes().that(haveAFieldAnnotatedWithPayload).should(onlyBeAccessedBySecuredMethods);
```

That yields the sentence `classes that have a field annotated with @Payload should only be accessed by @Secured methods`. Note the `item` passed to `violated(...)` is the **call**, not the class — which is why the violation reports a call site.

### 8.2 Predefined predicates, and the type-system tax

Convention: predicates live in an inner class `Predicates` on the type they target — `JavaClass.Predicates.simpleName(String)`, `assignableTo(Class)`, `type(Class)`, and `HasName.Predicates.name(String)` (the naming property is an interface, so one predicate serves `JavaClass` and `JavaMethod`).

Joining is `.and(other)` / `.or(other)`, and the join is where the Java type system bites:

```java
// Does not compile: type(..) targets a subtype of HasName
HasName.Predicates.name("").and(JavaClass.Predicates.type(Serializable.class));

// Compiles: name(..) targets a supertype of JavaClass
JavaClass.Predicates.type(Serializable.class).and(HasName.Predicates.name(""));

// Compiles: forSubtype() lets the compiler see it as a predicate for JavaClass
DescribedPredicate<JavaClass> name = HasName.Predicates.name("").forSubtype();
```

ArchUnit's own comment, quoted because a manual that admits this is rarer than one that hides it: *"This behavior is somewhat tedious, but unfortunately it is a shortcoming of the Java type system that cannot be circumvented in a satisfying way."* Practical rule: put the more specific predicate first, or wrap with `forSubtype()`.

### 8.3 Predefined conditions

Conditions live in `ArchConditions` (not inside `Predicates` classes, because *"`ArchCondition` is a less generic concept"*): `ArchConditions.callMethod(Object.class, "equals", Object.class)`, `callMethod(Object.class, "hashCode")`, and `callEquals.or(callHashCode)`. `or(..)` mirrors `orShould()`; the fluent form is for readability, the condition form for composition.

### 8.4 Custom concepts: transformers

When the thing you want a rule about is not a class: *"any rule definition is based on a `ClassesTransformer` that defines how `JavaClasses` are to be transformed to the desired rule input."* For ordinary `classes()` rules that is the identity; for anything else you supply it, e.g. a transformer whose `doTransform(JavaClasses)` walks `classes.getDefaultPackage().traversePackageTree(..)` and returns packages, then:

```java
all(packages).that(containACoreClass()).should(...);

// the shape for a domain concept
ClassesTransformer<BusinessModule> businessModules = ...;      // classes -> business modules
DescribedPredicate<BusinessModule> dealWithOrders = ...;        // filter
ArchCondition<BusinessModule> beIndependentOfPayment = ...;     // assertion
all(businessModules).that(dealWithOrders).should(beIndependentOfPayment);
```

This is the escape hatch that makes ArchUnit extensible to almost any concept — and the point at which you are writing your own analysis. The transformer decides what a "module" is, so its definition is as authoritative as the rule and as unmaintained if nobody reads it.

Practice for the rule file: one rule per `@ArchTest` field with a sentence-shaped name (`junit.displayName.replaceUnderscoresBySpaces` renders it, §13.4); `.because(..)` on the non-obvious ones, since the reason prints on failure and is the only moment anyone reads it; no mega-rule with `orShould()` across domains, because it fails as one opaque assertion and mixes unrelated violations. The **description strings** are the specification under review — review them as prose.

## 9. The Library API: Layers, Onion, Slices and Cycles

### 9.1 The entry point, and the narrow promise

`com.tngtech.archunit.library.Architectures` — *"At the moment this only provides a convenient check for a layered architecture and onion architecture"*, and it *"might be extended"*. As of 1.5.1 there is no pipes-and-filters rule and no "business logic versus technical infrastructure" rule in the shipped library.

### 9.2 Layered architecture

```java
layeredArchitecture()
    .consideringAllDependencies()
    .layer("Controller").definedBy("..controller..")
    .layer("Service").definedBy("..service..")
    .layer("Persistence").definedBy("..persistence..")

    .whereLayer("Controller").mayNotBeAccessedByAnyLayer()
    .whereLayer("Service").mayOnlyBeAccessedByLayers("Controller")
    .whereLayer("Persistence").mayOnlyBeAccessedByLayers("Service");
```

Four things to notice: layers are **named strings**; each is `definedBy` a **package identifier** (§3.4) and therefore captures a subtree; `.consideringAllDependencies()` is a visible setting you can change; and constraints are attached per layer, so **a layer named but not constrained enforces nothing** — a silent hole, and a common one.

### 9.3 Onion architecture

```java
onionArchitecture()
    .domainModels("com.myapp.domain.model..")
    .domainServices("com.myapp.domain.service..")
    .applicationServices("com.myapp.application..")
    .adapter("cli", "com.myapp.adapter.cli..")
    .adapter("persistence", "com.myapp.adapter.persistence..");
```

Semantics per the guide (§8.1.2), which attributes them to Jeffry Palermo's Onion Architecture post (`jeffreypalermo.com/2008/07/the-onion-architecture-part-1/`):

- `domainModels` hold the entities; `domainServices` hold services that use them.
- `applicationServices` hold services and configuration for use cases; they may use the domain, but **there must be no dependency from the domain to the application**.
- `adapter` packages hold external-system and infrastructure logic; **no adapter may depend on another adapter**; adapters may use domain and application; **neither domain nor application may depend on any adapter**.

The guide restates onion as *"also known as 'Hexagonal Architecture' or 'Ports and Adapters'"*. That is the guide's conflation (the terms name different lineages), and it matters practically: `onionArchitecture()` gives you domain/application/adapter separation and nothing about *ports* as interfaces owned by the core. If your decision record says "hexagonal" in the strict sense, you will add rules — §10.4's jMolecules verification is the alternative.

### 9.4 Slices: acyclicity and independence by package pattern

`com.tngtech.archunit.library.dependencies.SlicesRuleDefinition`; the mechanism is the capturing group — `(*)` / `(**)` in `matching(..)` become **slice identifiers**.

```java
// sort classes by the first package after 'myapp', then check for cycles
SlicesRuleDefinition.slices().matching("..myapp.(*)..").should().beFreeOfCycles()

// check all subpackages of 'myapp' for cycles
SlicesRuleDefinition.slices().matching("..myapp.(**)").should().beFreeOfCycles()

// sort by the packages between 'myapp' and 'service', then assert independence
SlicesRuleDefinition.slices().matching("..myapp.(**).service..").should().notDependOnEachOther()
```

Two rules only: cycles, and mutual independence. A shorthand `slices().matching("com.myapp.(*)..").should().beFreeOfCycles()` also appears in the guide's §4.7 list of typical checks. Where the package structure is inconsistent — the legacy case — slices can be assigned by hand:

```java
SliceAssignment legacyPackageStructure = new SliceAssignment() {
    @Override public SliceIdentifier getIdentifierOf(JavaClass javaClass) {
        if (javaClass.getPackageName().startsWith("com.oldapp")) return SliceIdentifier.of("Legacy");
        if (javaClass.getName().contains(".esb."))               return SliceIdentifier.of("ESB");
        return SliceIdentifier.ignore();   // matches nothing -> ignored
    }
    @Override public String getDescription() { return "legacy package structure"; }
};
```

Then `SlicesRuleDefinition.slices().assignedFrom(legacyPackageStructure).should().beFreeOfCycles()`. `getDescription()` *"will be part of the rule description if the test fails"*. The value of `assignedFrom` is that the slice definition becomes **code you can review and version** instead of a wildcard in a string — the fix for the silence described in §4.6.

### 9.5 Cycle detection configuration, and what it does not change

Two properties: `cycles.maxNumberToDetect` — *"This will limit the maximum number of cycles to detect and thus required CPU and heap"*, default **100**; and `cycles.maxNumberOfDependenciesPerEdge` — *"This will limit the maximum number of dependencies to report per cycle edge"*, default **20**. The guide's own comment on the second is the important one: *"Note that ArchUnit will regardless always analyze all dependencies to detect cycles, so this purely affects how many dependencies will be printed in the report."* So `maxNumberOfDependenciesPerEdge` is a **reporting** control; reducing it neither speeds up the check nor finds fewer cycles. `maxNumberToDetect` does bound the work, and therefore bounds what you know: a codebase with 140 cycles and the default 100 reports 100 and stops.

### 9.6 The cycle algorithm is an exported library

`com.tngtech.archunit.library.cycle_detection.CycleDetector` works on a generic `NODE` and a `Set<EDGE>` where `EDGE implements Edge<NODE>`, *"to allow custom edge types that can then transport additional meta-information"*: `CycleDetector.detectCycles(nodes, edges)` returns `Cycles<Edge<MyNode>>`. Consequence worth knowing: if your organisation already has a graph — jars, services, topics — ArchUnit's cycle detector will find cycles in it with no Java class involved. You bring the graph and the `Edge` implementation; you get one tested cycle enumerator instead of three.

### 9.7 General coding rules, dependency rules, proxy rules

Three small rule sets in `com.tngtech.archunit.library`, documented as lists of examples rather than a member-by-member API:

- **`GeneralCodingRules`** — no `System.out` / `System.err` (use logging); no generic exceptions (use specific ones); no `java.util.logging` (use Log4j, Logback or SLF4J); no JodaTime (use `java.time`); **no field injection** (use constructor injection).
- **`DependencyRules`** — e.g. *"classes do not depend on classes from upper packages"*.
- **`ProxyRules`** — e.g. *"methods that matches a predicate are not called directly from within the same class"*.

The field-injection rule is the most commonly adopted library rule in Spring codebases, and the cheapest proof that an architecture test can hold a convention no compiler checks. The 1.5.1 release note *"include `java.lang.IO` in `ACCESS_STANDARD_STREAMS`"* (issue #1687) shows these sets are maintained against new JDK APIs.

## 10. Modularization: ArchModules, Spring Modulith, jMolecules, JPMS

### 10.1 Modules as first-class objects

`ArchModule` is a step beyond slices: a named unit carrying declared dependencies and declared **exposed packages**. Entry point `ModuleRuleDefinition`:

```java
ModuleRuleDefinition.modules().definedByPackages("..example.(*)..").should().beFreeOfCycles();
```

`definedByPackages(..)` has the same semantics as `slices().matching(..)`, and the cycle-detection properties of §9.5 are shared. What modules add is *allowed dependencies* and *exposed packages* per module — which a cycle check cannot express.

### 10.2 Annotation-driven modules

```java
// com/myapp/example/module_one/package-info.java
@AppModule(
  name = "Module One",
  allowedDependencies = {"Module Two", "Module Three"},
  exposedPackages = {"..module_one.api.."}
)
package com.myapp.example.module_one;
```

```java
modules()
  .definedByAnnotation(AppModule.class)
  .should().respectTheirAllowedDependenciesDeclaredIn("allowedDependencies",
      consideringOnlyDependenciesInAnyPackage("..example.."))
  .andShould().onlyDependOnEachOtherThroughPackagesDeclaredIn("exposedPackages")
```

Two assertions catching different mistakes:

- **`respectTheirAllowedDependenciesDeclaredIn(..)`** — allowed dependencies are read from the annotation and compared with actual module dependencies; *"Any dependency not listed is reported as violation."* The `consideringOnlyDependenciesInAnyPackage(..)` scope matters: without it, dependencies on Spring and the JDK would be evaluated against a list of module names that can never contain them. Scope the universe, then assert within it.
- **`onlyDependOnEachOtherThroughPackagesDeclaredIn("exposedPackages")`** — *"Any dependency where the target class's package doesn't match any declared package identifier is reported as violation."* This is the encapsulation half: a module may only be reached through the packages it publishes. It catches the everyday offence — another team reaching into `..module_one.internal..` because it was convenient.

The guide says *"the `modules()` API can be adjusted in many ways"* and defers to its examples (`ModulesTest.java`, `TNG/ArchUnit-Examples`, `example-junit6`). `@AppModule` in that sample is **the application's own annotation**, not one shipped by ArchUnit; the rule reads whatever marker you define.

### 10.3 The modularization core API

`ArchModules.defineByPackages("..example.(*)..").modularize(javaClasses)` gives an `ArchModules<?>`; `modules.getByIdentifier("core")` gives an `ArchModule<?>`, and `coreModule.getModuleDependenciesFromSelf()` returns `Set<? extends ModuleDependency<?>>`. You can therefore compute a module dependency table and print it, or feed it to something else that gates deployment. The library stops before the output format; that is your side.

### 10.4 Spring Modulith: the same checks, from the framework side

If the codebase is Spring Boot there is a second implementation of the same idea, and it is not built by the ArchUnit project. Verified 2027-01-02 at `docs.spring.io/spring-modulith/reference/verification.html`:

```java
ApplicationModules.of(Application.class).verify();
```

Three documented checks, carried out by Spring Modulith's own `ApplicationModules` verification: (1) **no cycles** at the application-module level, dependencies must form a DAG; (2) **efferent module access via API packages only** — references to types in module-internal packages are rejected, open modules excepted; (3) **optionally**, only explicitly allowed module dependencies via `@ApplicationModule(allowedDependencies = ...)`. `detectViolations()` returns violations for filtering; `throwIfPresent()` throws. `VerificationOptions` can add or replace verifications — the docs' example is adding `JMoleculesArchitectureRules.ensureHexagonal(VerificationDepth.STRICT)`.

Two points of discipline, because this is easy to overstate:

- **Do not claim Spring Modulith delegates its core verification to ArchUnit.** The documentation does not say that; it describes the verification as Spring Modulith's own and says separately that Spring Modulith *"optionally integrates with the jMolecules ArchUnit library"* for DDD and architecture rules. This guide has not established which library does the cycle detection underneath, and therefore claims nothing.
- **The overlap is real, so a bank need not run both unexamined.** Checks 1-3 cover the ground of §10.2 for a Spring Boot codebase, and Spring Modulith knows the framework's conventions (open modules, event-based dependencies) that an ArchUnit rule cannot infer from bytecode. Where Spring Modulith is already in the build, ArchUnit's marginal value is the *other* rules — layering, coding rules, custom predicates.

### 10.5 jMolecules, and the JPMS position quoted in full

**jMolecules** (`github.com/xmolecules/jmolecules`, 2027-01-02): *"Libraries to help developers express architectural abstractions in Java code"*, Apache-2.0; modules in the tree include `jmolecules-ddd`, `jmolecules-architecture`, `jmolecules-events`, `jstereotype`, `kmolecules-ddd`; README shows `org.jmolecules:jmolecules-ddd:1.9.0`. The idea is annotations and interfaces (`@AggregateRoot`, `@ValueObject`, `@Service`) that make a DDD building block a typed thing rather than a naming convention. The ArchUnit integration lives in a **separate repository**, `github.com/xmolecules/jmolecules-integrations/tree/main/jmolecules-archunit`, the path the Spring Modulith docs name. This guide did not read that module's contents, so it is described only as *the ArchUnit extension published under `jmolecules-integrations`*; check its README for the exact rule set.

**The JPMS position**, quoted entire from the guide's §8.3 note, because it is the project's own statement of where it stops:

> *"ArchUnit doesn't strive to be a 'competition' for module systems like the Java Platform Module System. Such systems have advantages like checks at compile time versus test time as ArchUnit does. So, if another module system works well in your environment, there is no need to switch over. But ArchUnit can bring JPMS-like features to older code bases, e.g. Java 8 projects, or environments where the JPMS is for some reason no option. It also can accompany a module system by adding additional rules e.g. on the API of a module."*

ArchUnit is a **test-time** module system. A violation that merges into `main` has already been written, compiled and committed; the check tells you afterwards. On a bank's Java estate that is the difference between a policy and a fence.

### 10.6 Choosing, in one place

- **Java 8-21, no JPMS, no Spring Boot** → `ModuleRuleDefinition` + your own `@AppModule` is the closest thing to a module system without one; it requires package-naming discipline that survives refactoring — exactly what a legacy codebase lacks.
- **Spring Boot 3.x with Spring Modulith** → `ApplicationModules.verify()` for cycles and API-only access; ArchUnit for layers, coding rules and anything Spring Modulith does not express; the jMolecules integration only if you already use jMolecules annotations.
- **JPMS already adopted** → keep it; use ArchUnit for what the module system does not check (layers *within* a module, coding rules, API discipline beyond `exports`).

## 11. PlantUML Diagrams as Rules, and the Metrics API

### 11.1 A diagram that fails the build

`com.tngtech.archunit.library.plantuml` derives rules from PlantUML **component** diagrams:

```java
URL myDiagram = getClass().getResource("my-diagram.puml");
classes().should(adhereToPlantUmlDiagram(myDiagram, consideringAllDependencies()));
```

```plantuml
@startuml
[Some Source] <<..some.source..>>
[Some Target] <<..some.target..>> as target
[Some Source] --> target
@enduml
```

Components are declared in `[Bracket]` notation, each carries **stereotypes** that are package identifiers (§3.4), and arrows are dependencies. Applied as a rule, *"a class `some.target.Target` accessing `some.source.Source` would be reported as a violation."* Three configurations decide what happens to dependencies the diagram does not mention:

- Three configurations: `consideringAllDependencies()` — *"all dependencies possible (including java.lang, java.util, ...)"*; `consideringOnlyDependenciesInDiagram()` — *"any unknown dependency will be ignored"*; `consideringOnlyDependenciesInAnyPackage("..some.package..")` — *"control the set of dependencies to consider"*.

Plus `adhereToPlantUmlDiagram(mydiagram).ignoreDependencies(predicate)`. The choice is not cosmetic: under `consideringAllDependencies()` a component that uses SLF4J, or `java.util.Optional`, is a violation unless an arrow says so. Most teams that try this feature and hate it chose that mode on a diagram drawn to show only business dependencies; `consideringOnlyDependenciesInAnyPackage("..com.myapp..")` is usually the intent.

### 11.2 Eight rules a diagram must obey

The guide lists these as hard requirements: (1) components in bracket notation `[Some Component]`; (2) **at least one stereotype, each unique and a valid package identifier** (`<<..example..>>`); (3) an optional alias, alphanumeric and unquoted; (4) an optional colour (`#OrangeRed`); (5) dependencies using arrows **only of dashes** (`-->`); (6) left-to-right `-->` or right-to-left `<--`; (7) any number of dashes (`->`, `----->`); (8) optional direction hints (`-up->`) or colour directives (`-[#green]->`).

Rule 2 fails first in practice (two components sharing a stereotype is a hard error). Rule 5 rejects the dotted `..>` style PlantUML commonly uses for dependency — so a diagram drawn for human readers usually needs editing before it can be a rule.

### 11.3 The metrics: computed, and lacking thresholds

`com.tngtech.archunit.library.metrics` computes three families over components (`MetricsComponent`, built with `MetricsComponents.fromPackages(..)` or `MetricsComponents.from(..)`).

**Lakos cumulative dependency metrics** — John Lakos, *"Large-Scale C++ Software Design"*. `DependsOn` for a component is the sum of components transitively reachable from it, including itself. Then **CCD** (sum of all `DependsOn` values), **ACD** (`CCD` / number of components), **RACD** (`ACD` / number of components), **NCCD** (`CCD` of the system / `CCD` of a balanced binary tree of the same size). `ArchitectureMetrics.lakosMetrics(components)` → `getCumulativeComponentDependency()`, `getAverageComponentDependency()`, `getRelativeAverageComponentDependency()`, `getNormalizedCumulativeComponentDependency()`. Two interpretive facts the guide supplies: *"in a cycle all elements have the same `DependsOn` value which will lead to an increased CCD"*, and *"for any non-trivial (`n >= 5`) acyclic graph of components the RACD is bound by `0.6`"*.

**Robert C. Martin's component dependency metrics** — *"Clean architecture: a craftsman's guide to software structure and design"*. Components must contain classes and the metrics need a concept of abstract class. **Ce** (efferent, outgoing), **Ca** (afferent, incoming), **I** = `Ce / (Ca + Ce)`, **A** = `num(abstract_classes) / num(all_classes)`, **D** = `|A + I - 1|`. `ArchitectureMetrics.componentDependencyMetrics(components)` → `getEfferentCoupling(pkg)`, `getAfferentCoupling(pkg)`, `getInstability(pkg)`, `getAbstractness(pkg)`, `getNormalizedDistanceFromMainSequence(pkg)`. **One documented deviation**: *"In ArchUnit the Abstractness value is only based on public classes, i.e. classes that are visible from the outside"*, because Ce, Ca and I measure coupling and only externally visible classes affect it.

**Herbert Dowalil's visibility metrics** — *"Modulare Softwarearchitektur: Nachhaltiger Entwurf durch Microservices, Modulithen und SOA 2.0"*, measuring the Information Hiding Principle. **RV** = `num(visible_elements) / num(all_elements)` per component, **ARV** = average of all RV, **GRV** = the same ratio over all components. `ArchitectureMetrics.visibilityMetrics(components)` → `getRelativeVisibility(pkg)`, `getAverageRelativeVisibility()`, `getGlobalRelativeVisibility()`.

### 11.4 The honest verdict on the metrics

- **The library computes; it does not judge.** No threshold, no gate, no assertion in the shipped API, and none printed in the guide — which says only that these metrics *"provide some insights into the complexity of the dependency graph"* and recommends *"dedicated literature that explains these metrics in full detail"*. A metric without a threshold is a chart; a chart nobody reads is a cost. Formulas are not rules either: there is no `ArchRule` built from a metric, so "shorten the distance to the main sequence" is a custom `ArchCondition` (§8.1) — a few lines, and a good exercise, but not out of the box.
- **They are descriptive, not falsifiable.** CCD going 412 → 415 violates nothing. To gate on it you must choose the ceiling, record the decision, and accept that you have created a number people will optimise for.
- **One is a genuine tripwire**: RACD against the guide's `0.6` bound for acyclic `n >= 5` systems. Because a cycle inflates `DependsOn` for every element in it, a jump in CCD/RACD is a cheap smoke detector even when the `slices()` rule is capped at 100 cycles (§9.5).

## 12. Freezing: the Ratchet and Its Arithmetic

### 12.1 The problem the guide names honestly

*"When rules are introduced in grown projects, there are often hundreds or even thousands of violations, way too many to fix immediately. The only way to tackle such extensive violations is to establish an iterative approach, which prevents the code base from further deterioration."* That is the whole governance problem: a rule failing on 137 pre-existing violations gets `@ArchIgnore`d, and then you have neither the rule nor the problem.

### 12.2 The mechanism

```java
ArchRule rule = FreezingArchRule.freeze(classes().should()./*complete ArchRule*/);
```

*"On the first run all violations of that rule will be stored as the current state. On consecutive runs only new violations will be reported."* and *"If violations are fixed, `FreezingArchRule` will automatically reduce the known stored violations to prevent any regression"* — the ratchet. *"By default `FreezingArchRule` will ignore line numbers, i.e. if a violation is just shifted to a different line, it will still count as previously recorded and will not be reported."* The default `ViolationLineMatcher` goes further: it *"ignores line numbers and numbers of anonymous classes or lambda expressions, and counts lines as equivalent when all other details match"*. Without that, every reformat would look like new debt.

### 12.3 Configuration, and the two defaults that decide your governance

```properties
freeze.store.default.path=/some/path/in/a/vcs/repo
freeze.store.default.allowStoreCreation=true
freeze.store.default.allowStoreUpdate=false
```

Those three keys, with the defaults in the guide's own comments: `freeze.store.default.path` is *"a path inside a VCS repo"* in the guide's example; `allowStoreCreation` — *"must be set to true to allow the creation of a new violation store; default is false"*; `allowStoreUpdate` — *"can be set to false to forbid updates of the violations stored for frozen rules; default is true"*.

Read the defaults together: creation is **off** by default, update is **on** by default. The guide's advice follows — *"a CI build should probably never create a new the violation store, but operate on an existing one"* — and the configuration that matches it is asymmetric: `allowStoreCreation=false` in CI (with a developer machine creating it), and an explicitly chosen `allowStoreUpdate`. The default `true` for update is what lets the ratchet shrink; it is also what lets the store grow, or be rewritten, without review. Any of it can be set per JVM: `-Darchunit.freeze.store.default.allowStoreCreation=true`.

### 12.4 Refreezing, and why it is a loaded gun

*"It is also possible to allow all violations to be 'refrozen', i.e. the store will just be updated with the current state, and the reported result will be success. Thus, it is effectively the same behavior as if all rules would never have been frozen."* Property `freeze.refreeze=true`, default `false`. The two legitimate uses — consciously accepting new violations, or a change in the format of violation text — are both cases where a person should click a button and leave a note. A `-Darchunit.freeze.refreeze=true` in a build script turns the ratchet into a ratchet-shaped ornament, and deserves the same review as `--force` on a protected branch.

### 12.5 Extension points

- **`com.tngtech.archunit.library.freeze.ViolationStore`** — replace the text-file store with a database or an API. Programmatically `FreezingArchRule.freeze(rule).persistIn(customViolationStore)`; via properties `freeze.store=fully.qualified.name.of.MyCustomViolationStore`, with `freeze.store.propOne=valueOne` reaching `ViolationStore.initialize(props)` as `propOne=valueOne`.
- **`ViolationLineMatcher`** — `FreezingArchRule.freeze(rule).associateViolationLinesVia(customLineMatcher)` or `freeze.lineMatcher=fully.qualified.name.of.MyCustomLineMatcher`. If you point the store at a database, note the cost you inherit: every rule evaluation now does I/O, and failing to reach the store is a failed build. Not a bad design — a design that needs an operational owner.

### 12.6 The ratchet arithmetic, worked and labelled

**Illustrative.** These numbers are invented for this section, not measured, and the arithmetic is shown so a reader can substitute their own.

Take the §4.4 rule (no `..service..` class accesses `..controller..`), first run on a legacy module: **137** violations. The store is committed. Suppose the team's standing commitment is to remove **9** violations per two-week sprint, sustained for **14** sprints:

- Removed after 14 sprints: 9 × 14 = **126**; remaining: 137 − 126 = **11**; reduction in the recorded set: 126 / 137 = 0.9197, i.e. **92%**.

Two properties matter more than the numbers: **new violations do not enter the store** (the build fails on them, so the count can only move down by construction — the ratchet is a mechanism, not a policy), and **the rate is the only policy** (137 fixed in 14 sprints is a plan; 137 fixed in 14 sprints because that was the available rate is a wish). Put the rate in the decision record beside the rule and the remaining count in the debt register. For store size: 137 lines at an illustrative 180 bytes each is 24,660 bytes ≈ 24 KB — small enough to commit without argument, which is why the guide recommends plain text files *"to add these files to any version control system to continuously track the progress."*

### 12.7 Freezing is not the only instrument

`archunit_ignore_patterns.txt` at the root of the classpath ignores violations **by regex on the violation message** (one per line, `#` for comments):

```
.*some\.pkg\.LegacyService.*
```

Comments are allowed by prefixing the line with a `#` — the guide's own example is `# There are many known violations where LegacyService is involved; we'll ignore them all` above that pattern.

*"Violations with a message matching the pattern will be ignored. If no violations are left, the check will pass."* The difference is decisive: **freezing tracks individual violations and goes down; ignore patterns exclude anything matching a string and never change.** A `.*LegacyService.*` pattern will exclude a *new* violation in `LegacyService` introduced next year, silently — freezing would have failed on it. Use patterns for a class you intend to delete, freezing for debt you intend to repay.

## 13. JUnit Support: Engine, Cache, Filtering, Grouping

### 13.1 The one difference between JUnit 4 and 5/6

*"The only difference is that with JUnit 4 it is necessary to add a specific `Runner` to take care of caching and checking rules, while JUnit 5 & 6 pick up the respective `TestEngine` transparently."*

```java
// @RunWith(ArchUnitRunner.class) // Enable this line for JUnit 4
@AnalyzeClasses(packages = "com.myapp")
public class ArchitectureTest {
    @ArchTest
    public static final ArchRule rule1 = classes().should()...;
}
```

Rules are `public static final ArchRule` fields, **or** static methods taking a single `JavaClasses` argument (the guide's §9.1.1 shows the method form; its §3.4 shows the same in Kotlin).

### 13.2 `@AnalyzeClasses` — every attribute, verified

- `packages = {"com.myapp.subone", "com.myapp.subtwo"}` — packages by name.
- `packagesOf = {SubOneConfiguration.class, SubTwoConfiguration.class}` — the packages those classes reside in, *"to better support refactorings"* (the compiler checks the class reference, not the string).
- `classes = {String.class, Integer.class}` — individual classes; **combines** with `packages` / `packagesOf` — *"all specified classes and packages will be imported for analysis."*
- `locations = MyLocationProvider.class` — a `LocationProvider` with `Set<Location> get(Class<?> testClass)`; *"Can also consider the actual test class, e.g. to read some custom annotation."*
- `importOptions = {DoNotIncludeTests.class, DoNotIncludeJars.class}` — types implementing `ImportOption`.
- `wholeClasspath = true` — *"To import the whole classpath, instead of just the package of the test class."* — and `cacheMode = CacheMode.PER_CLASS`, see below.
- **Default when nothing is given:** *"If no packages or locations are provided, the package of the annotated test class will be imported."* Which is why an architecture test class in `src/test/java/com/myapp` silently analyses `com.myapp` and nothing else.

`@AnalyzeClasses` **can be used as a meta-annotation**:

```java
@Retention(RetentionPolicy.RUNTIME)
@AnalyzeClasses(packagesOf = MyApplicationRoot.class, importOptions = DoNotIncludeTests.class)
public @interface AnalyzeMainClasses {}
```

### 13.3 The cache, and its soft-reference edge

Two caches: **by test class** (the imported classes are reused by every rule field in the class) and **by location** — *"a second test that wants to import classes from the same URLs will reuse the classes previously imported as well"*, and *"this second caching uses soft references, so the classes will be dropped from memory, if the heap runs low."* If the heap does run low, *"this can cause a noticeable delay"*. If you know no other test class will reuse the import, deactivate it:

```java
@AnalyzeClasses(packages = "com.myapp.special", cacheMode = CacheMode.PER_CLASS)
```

Then classes *"will not be cached by location and just be reused within the same test class."* On a small suite, leave it alone; in a memory-constrained container running a shared JVM, `PER_CLASS` buys a predictable memory profile at the cost of repeated imports — and that cost is a multiple of the import, not a constant (§6.3).

### 13.4 Skipping, filtering and display names

- **`@ArchIgnore`** skips a rule. And a warning that surprises JUnit 5 users: *"the annotation `@Disabled` has no effect here. Instead, `@ArchIgnore` should be used."* A rule annotated `@Disabled` **still runs** — the kind of thing you discover when a build fails after someone deliberately disabled a rule.
- **Filtering by name**: `junit.testFilter=my_custom_rule_field` in `archunit.properties` (*"Multiple names can be joined by ','"*), or `-Darchunit.junit.testFilter=my_custom_rule_field`. This is the supported way to run one rule from the command line without `-engine-api`'s `FieldSelector` (§5.2).
- **Display names**: `junit.displayName.replaceUnderscoresBySpaces=true` turns `some_Field_or_Method_rule` into `some Field or Method rule`. The guide declines JUnit 5's `@DisplayNameGeneration` because it *"does not fit well with ArchUnit's rule execution"* and because the feature is offered for JUnit 4 too. Off by default.

### 13.5 Grouping: `ArchTests.in(..)`

```java
public class ServiceRules {
    @ArchTest public static final ArchRule ruleOne = ...;
}

@AnalyzeClasses
public class ArchitectureTest {
    @ArchTest static final ArchTests serviceRules = ArchTests.in(ServiceRules.class);
}
```

*"The runner will include all `@ArchTest` annotated members within `ServiceRules` ... and evaluate them against the classes declared within `@AnalyzeClasses` on `ArchitectureTest`. This also allows an easy reuse of a rule library in different projects or modules."* That is how a bank publishes one `archunit-rules` jar across services. Note the asymmetry: the rules come from the library, the **scope** from each service's own annotation — so slightly different scopes mean different rule sets in practice.

## 14. Advanced Configuration: the Properties That Change the Answer

### 14.1 Where configuration lives, and how it is overridden

`archunit.properties` at **the root of the classpath** — *"e.g. under `src/test/resources`"* — read via *"the context `ClassLoader` from the classpath root, via the standard Java resource loading mechanism."* Exactly one file: ArchUnit *"will use exactly the `archunit.properties` file returned by the context `ClassLoader`"*, so a stray copy earlier on the classpath wins silently. Any property is overridable with `-Darchunit.propertyName=propertyValue`, e.g. `-Darchunit.resolveMissingDependenciesFromClassPath=false`.

### 14.2 Resolution: three policies and an iteration budget

- **Never resolve anything:** `resolveMissingDependenciesFromClassPath=false`.
- **Resolve only selected packages, stub the rest:** `classResolver=com.tngtech.archunit.core.importer.resolvers.SelectedClassResolverFromClasspath` plus `classResolver.args=some.pkg.one,some.pkg.two`.
- **A custom resolver:** implement `...core.importer.resolvers.ClassResolver` and set `classResolver=some.pkg.MyCustomClassResolver`; if it needs arguments, give it a public constructor taking a single `List<String>` and pass `classResolver.args=myArgOne,myArgTwo`.

Then a finer control over seven dependency types, each with a maximum number of resolution **iterations**:

```properties
import.dependencyResolutionProcess.maxIterationsForMemberTypes = 1
import.dependencyResolutionProcess.maxIterationsForAccessesToTypes = 1
import.dependencyResolutionProcess.maxIterationsForSupertypes = -1
import.dependencyResolutionProcess.maxIterationsForPermittedSubclasses = -1
import.dependencyResolutionProcess.maxIterationsForEnclosingTypes = -1
import.dependencyResolutionProcess.maxIterationsForAnnotationTypes = -1
import.dependencyResolutionProcess.maxIterationsForGenericSignatureTypes = -1
```

The seven dependency types, in the guide's words: member types (*"the type of a field of a class, type of a method parameter"*); accesses to types (*"a method calls another method of a different class, or catches an exception of it"*); supertypes; permitted subclasses (*"classes that are permitted to extend or implement a sealed class or interface"*); enclosing types; annotation types (*"including parameters of annotations"*); generic signature types (*"`List` and `String` for `List<String>`"*).

- **Negative (`-1`) means unbounded** — *"will not stop the resolution until all types for the given sort of dependency have been resolved"*.
- **`0` disables automatic resolution** and *"can lead to types being only partially imported or stubbed. For these types the information is likely not complete or even wrong (e.g. an interface might be reported as class if the bytecode was never analyzed, or annotations might be missing)."* Wrong, not merely incomplete.
- **Bigger (or negative) values "can have a massive performance impact"**. The defaults *"include the class graph for all types that are used by members or accesses directly and cut the resolution at that point"*, while *"relevant information for these types is fully imported, no matter how many iterations it takes (e.g. supertypes or generic signatures)"*.

**This is the most consequential block in the file.** Changing it changes what rules can see, and therefore changes verdicts. If a rule suddenly passes after someone set an iteration property to `0` "to make the build faster", the rule is now grading a stub.

### 14.3 MD5 sums

`enableMd5InClassSources=true` — off by default, *"since this has a performance impact"* — makes `javaClass.getSource().get().getMd5sum()` available (§7.3).

### 14.4 The empty-should rule — the most important default in the library

*"By default, ArchUnit will forbid the should-part of rules to be evaluated against an empty set of classes."* The guide's example:

```java
classes().that().resideInAPackage("com.myapp.old").should()...
```

*"Now consider somebody renames the package `old` to `newer`. The rule will now always evaluate successfully without any reported error. However, it actually does not check any classes at all anymore. ... Thus, by default ArchUnit will fail checking the rule in this case."* Per rule: `...allowEmptyShould(true)`. Globally: `archRule.failOnEmptyShould=false`. Turn the global switch off only with a written reason, because it disables the library's only defence against a rule that has become a no-op. And note its limit (§4.6): it detects **zero** matches, which is loud; it cannot detect **wrong** matches, which is silent.

### 14.5 Custom failure formatting

```properties
failureDisplayFormat=some.pkg.MyCustomFailureDisplayFormat
```

Implementing `com.tngtech.archunit.lang.FailureDisplayFormat`, signature as the guide's example shows it: `formatFailure(HasDescription rule, FailureMessages failureMessages, Priority priority)`. The sample shortens fully qualified class names with a regex and re-renders the message. The caveat worth carrying: *"due to the free format how violation texts can be composed, in particular by custom predicates and conditions, there is at the moment no more sophisticated way than plain text parsing."* Test any formatter against every custom condition you own — a new condition can emit a message your regex does not parse, and a failure you cannot read is a failure you will disable.

### 14.6 The properties that change a verdict, in one list

In descending order of how quietly they lie to you:

- `import.dependencyResolutionProcess.maxIterationsFor*` — what the graph contains (§14.2).
- `resolveMissingDependenciesFromClassPath` / `classResolver` — whether missing classes are imported, stubbed or selectively resolved (§14.2).
- `archRule.failOnEmptyShould` — whether a rule that checks nothing fails (§14.4).
- `freeze.store.default.allowStoreCreation` / `allowStoreUpdate` / `freeze.refreeze` — whether the debt record can be created, grown or rewritten (§12.3).
- `cycles.maxNumberToDetect` — whether the cycle report is complete (§9.5); `junit.testFilter` — whether the rule ran at all (§13.4).

Everything else (`junit.displayName.replaceUnderscoresBySpaces`, `enableMd5InClassSources`, `failureDisplayFormat`, `cycles.maxNumberOfDependenciesPerEdge`) changes presentation or cost, not truth. "Does this property change the answer, or how the answer is reported?" is the review question for every change to `archunit.properties`.

## 15. The Limits of the Bytecode Model, and the Neighbouring Tools

### 15.1 What a rule knows about classes it did not import

A stub *"has all the known information, like the fully qualified name or the method called"* and *"might naturally lack some information, like superclasses, annotations or other details that cannot be determined without importing the bytecode of this class."* So a rule over **annotations** (`areAnnotatedWith(..)`, `beAnnotatedWith(..)`) is exposed directly, a rule over **supertypes** (`areAssignableTo(..)`, `implement(..)`) in the same way, and a rule over **member types** to the iteration budget (§14.2). The guide's everyday example: *"if the classes of the JDK are not imported, since then for example any dependency on `Object.class` will be unresolved within the import."*

Rule of thumb that follows: **scope counting rules to packages you actually import** (`resideInAPackage("..myapp..")` on both sides), because anything else is graded against a stub. The PlantUML `consideringOnlyDependenciesInAnyPackage(..)` idiom (§11.1) is the same instinct.

### 15.2 What an access resolves to

Restated from §7.2 as a limit: **zero candidates** when the declaring class was not imported; **two candidates** in the diamond, where *"a check of either `A.targetMethod.getCallsToSelf()` or `B.targetMethod.getCallsToSelf()` would return the same call"*. Neither is an error; both change what a rule reports. A violation naming a class you did not expect is as likely to be a resolution artefact as a real dependency — check the import scope before refactoring code.

### 15.3 Custom rules leave the classpath guarantee behind

*"ArchUnit's own rule APIs ... never rely on the classpath though."* Anything calling `reflect()` or reading a **typed** annotation does rely on it and *"will throw an `Exception`, if the respective classes are missing on the classpath"*. A custom condition that works on the developer's machine (full classpath) and throws in a pipeline (classes imported from a directory) is a well-trodden path: use the untyped form (§7.3) unless you control the classpath.

### 15.4 The graph is a moving target — the release notes prove it

Entries read from the GitHub releases page on 2027-01-02, which are the cleanest evidence that "does ArchUnit see dependency X?" is a question about a **version**, not about a language:

- **1.5.0** (4 Aug 2026): *"Consider dependencies from caught exceptions"* (#1555); Java 27 / class-file major version 71 support (#1618) — a new class-file version is a new importer, not a new rule; exposes `isSealed()` / `getPermittedSubclasses()` (#1677); `ImportOption.DoNotIncludeTests` / `OnlyIncludeTests` consider custom Gradle source sets (#1660), where import scope in such a project was wrong before.
- **1.5.1** (25 Sep 2026): *"Count caught exception types as type dependencies"* (#1725); *"include `java.lang.IO` in `ACCESS_STANDARD_STREAMS`"* (#1687); publishes `archunit-junit-relocation` (#1684).

Consequence: **a dependency that is invisible at one version becomes visible at the next, and the reverse has happened too** (fixing an import scope can *add* classes and *add* violations). An architecture test suite is version-coupled code: upgrade, and re-read your violation counts. The caught-exception pair is the example — a codebase that catches an exception type it never otherwise references gains a dependency on upgrade, and a rule scoped to that package may start failing with no change to the code.

### 15.5 The neighbouring tools, each verified on 2027-01-02

- **ArchUnitNET** — the .NET/C# port. Named on archunit.org's home page: *"There also exists a port for .NET/C#, which you can find here"*, linking to `archunitnet.readthedocs.io`. **Honest limit:** the documentation site did not render when fetched in this pass, so no claim is made about its API, version or feature parity; the name and the porting relationship are what is verified.
- **NetArchTest** (`github.com/BenMorris/NetArchTest`) — *"A fluent API for .Net Standard that can enforce architectural rules in unit tests"*, *"Inspired by the ArchUnit library for Java"*; MIT, ~1.8k stars; last commit on `master` at fetch time **3 July 2023** (286 commits). Shape: `Types.InCurrentDomain().That().ResideInNamespace(..).ShouldNot().HaveDependencyOn(..).GetResult().IsSuccessful`. Same idea, different fluency, different maintenance trajectory.
- **dependency-cruiser** (`github.com/sverweij/dependency-cruiser`) — *"Validate and visualise dependencies. With your rules. JavaScript. TypeScript. CoffeeScript. ES6, CommonJS, AMD."* MIT, ~7.6k stars; it *"runs through the dependencies in any JavaScript, TypeScript, LiveScript or CoffeeScript project and ... validates them against (your own) rules"*, reporting violations in text or graphics. Difference in kind: rules live in a config, not in code.
- **import-linter** (`github.com/import-linter/import-linter`) — *"Lint your Python architecture."* BSD-2-Clause, ~1.3k stars. *"Import Linter allows you to impose constraints on the imports between your Python modules. It also provides a browser-based user interface for exploring the architecture of any Python package."*
- **ts-arch** (`github.com/ts-arch/ts-arch`) — *"An architecture unit test framework for Typescript"*, MIT, ~676 stars; its README says *"It's similar to ArchUnit but for TS/JS projects."* *"File based architecture tests and slice based architecture tests"*; the file API reads `filesOfProject().inFolder("business").shouldNot().dependOnFiles().inFolder("ui")` and `beFreeOfCycles()`, asserted through a Jest extension. The closest structural analogue: rules as test code.
- **jQAssistant** (`github.com/jQAssistant/jqassistant`) — tagline *"Your Software. Your Structures. Your Rules."*, GPL-3.0, ~305 stars; the repository *"contains the core framework, plugins and integrations"* (core, cli, maven, plugin, arc42, manual modules). **Honest limit:** its manual was not read here, so no claim is made about how it stores or queries structures. It is listed because "scan everything into a structure and query it" is the third way of doing this, distinct from fluent assertions and config rules. **Licences across the set:** Apache-2.0 (ArchUnit), MIT (NetArchTest, dependency-cruiser, ts-arch), BSD-2-Clause (import-linter), GPL-3.0 (jQAssistant — a conversation with legal, not a footnote, if it goes into a commercial build).

### 15.6 What none of them do

Every tool in §15.5 reads a **static** representation — bytecode, source imports, or a scanned structure — and asserts on it. None will tell you that a service calls a repository through an interface whose implementation came from `application.yml`, or that the architecture at runtime differs from the architecture that compiles. That is the ceiling, and everything in §16 depends on it.

### 15.7 What it does not replace

- **Code review.** A rule cannot tell you a change is wrong, only that it crosses a line someone drew earlier: the reviewer reads intent, the rule reads an edge. A suite that makes review lazy is a net loss.
- **The design conversation.** Every rule encodes a decision a person made in a room. ArchUnit makes that decision checkable afterwards; it does not make it, and it will not notice when the decision becomes wrong.
- **The decision record.** A rule is evidence for an ADR, not a substitute for one — it cannot say why, what was rejected, or who disagreed. [architecture_decision_record_guide.md](architecture_decision_record_guide.md) already points at ArchUnit as the thing that validates a record.
- **Behaviour tests.** ArchUnit says nothing about whether the code does the right thing. [test_orchestration_guide.md](test_orchestration_guide.md) owns how behaviour tests run and [risk_based_testing_guide.md](risk_based_testing_guide.md) owns how much of that to pay for. A green architecture suite with no behaviour tests is a well-shaped system that does not work.
- **Static analysis for style and bug patterns.** Checkstyle, PMD, SpotBugs and SonarQube read the same source or bytecode for a different job: they check *how* code is written — naming, null handling, resource leaks, dead stores — not *which package may call which*. The overlap is naming rules and little else. This pass did not verify any of those tools' current releases and prints no version numbers for them.
- **The module system.** JPMS checks at compile time; Maven Enforcer rules and Gradle's `java-library` API-versus-implementation split and module metadata constrain what a dependency declaration may expose. Those act before the code compiles, which is precisely what a test cannot do (§10.5).
- **A dependency-cycle tool such as `jdeps`.** A JDK-shipped tool for "what does this jar depend on" without a test run: right for the one-off question, silent on design rules, and it will not fail a build. This pass did not read its documentation, so no flag or output format is asserted here.

## 16. The Case Against, at Full Strength, and a Cymbal Bank Adoption Plan

### 16.1 The case against, stated so that a believer has to answer it

**Objection 1 — it grades an inference, not a program.** The graph is built from bytecode by a library that will pick a class-file parser version, will stub what it cannot find, will resolve an access to zero or to two candidates, and will change any of those decisions in a minor release (three release notes in §15.4). A rule that passes therefore means "the graph ArchUnit inferred at version 1.5.1 contains no edge from A to B". It does not mean the architecture is correct and it does not mean the program has no such dependency. On a system where the dependencies are dynamic — Spring wiring, reflection, code generation, an expression language, a serialisation framework — the static graph can be 80% right and 20% wrong, and the 20% is where the incidents are.

**Objection 2 — it runs at the wrong time.** The guide's own JPMS note concedes it: a module system gives *"checks at compile time versus test time as ArchUnit does"*. A test-time check is a **post-hoc audit**. It runs after the change compiled, after the review approved, after the merge. If the pipeline does not run it, nothing ran. If the pipeline runs it but the branch protection allows an override (and every bank's does, for incident fixes), the check is a convention with a green tick on it. A compile-time check cannot be overridden without editing a build file, which is reviewable.

**Objection 3 — the rules are strings that no compiler validates.** §4.6 and §16.3. The filter is a package pattern; renaming a package changes its meaning silently; a rule can match 400 classes where 40 were intended and look identical in a diff. `failOnEmptyShould` catches the loud half of this and not the quiet half. In a codebase that reorganises packages annually, the rule file quietly drifts into fiction, and because the rules still pass, nobody looks.

**Objection 4 — the escape hatches are all default-adjacent.** `@ArchIgnore` on the field, `allowEmptyShould(true)` on the rule, `archRule.failOnEmptyShould=false` in the properties file, a regex line in `archunit_ignore_patterns.txt`, `freeze.refreeze=true` on the command line, and — the worst one — `freeze.store.default.allowStoreUpdate` is **true by default**, so the recorded debt set can grow or shrink without review unless somebody turned it off. Every one of these is a one-line change in a PR that a reviewer will read as "test config". The tool provides the mechanisms; it does not provide the governance, and the defaults do not encode the guide's own advice that CI should never create a store.

**Objection 5 — writing the rules is a specialist skill that decays.** The fluent API has a documented type-system tax (`forSubtype()`; *"somewhat tedious"*), custom conditions need `SimpleConditionEvent.violated(item, message)` and a description string that becomes the CI message, transformers require you to redefine what a "module" is in code. A team that writes 30 rules in a burst of enthusiasm and rotates its members will in two years have 30 rules that nobody can amend and that everybody has learned to route around.

**Objection 6 — a passing architecture suite proves very little.** It cannot see runtime wiring (§2.3), it cannot see whether the layers it enforces correspond to anything a customer or a regulator cares about, and it cannot see the two violations that matter most: the one created through a framework convention that never appears as an import, and the one in the code generated at build time.

**Objection 7 — the metrics are decoration.** §11.4: CCD/ACD/RACD/NCCD, Ce/Ca/I/A/D, RV/ARV/GRV are computed and not gated. A dashboard of Lakos metrics with no threshold and no owner is a chart, and a chart that nobody reads is a cost that appears in the sprint but never in the value column. ArchUnit's own documented deviation on abstractness (public classes only) will also confuse the first person who compares its numbers with a textbook.

**Objection 8 — there is a cheaper alternative that many Java shops already own.** If the codebase is Spring Boot 3.x, `ApplicationModules.of(Application.class).verify()` gives cycle detection, API-package-only access and optional `allowedDependencies` — the three checks of §10.2 — from a library that also understands the framework's own conventions. If the codebase is TypeScript, ts-arch; Python, import-linter; C#, NetArchTest or ArchUnitNET. Java is not special here, and the specific value of ArchUnit is the fluent rule language over an access graph, not the category.

### 16.2 What survives, and why it is still worth doing

Strip the objections and something specific remains, and it is not "we should enforce architecture":

- **The failure message is a fact with a file and a line** (§4.4). That is what makes the rule actionable by whoever breaks it, and it is a genuinely high bar — most static analysis output fails it.
- **Freezing converts an unpayable debt into a monotone one** (§12). Nothing else in a Java build gives you "this number can only go down, and a new violation fails the build" for architecture.
- **The Library API names the two systems everyone argues about** — layers and onion — and the two properties everyone argues about — acyclicity and independence. A rule file is a legible statement of the decision, and legible decisions get reviewed; prose decisions do not. **`GeneralCodingRules` is a cheap start**: no `System.out`, no field injection, no JodaTime, no `java.util.logging`, no generic exceptions — five rules, an afternoon, and a real convention that no compiler checks.

The correct posture is therefore narrow and unembarrassed: **use ArchUnit for the small number of rules your architecture decision record actually states; scope them to packages you import; freeze what you cannot fix; and do not pretend a passing suite is evidence of a good architecture.**

### 16.3 The deepest objection, put as a question

Of everything in §16.1, one is structural rather than cultural, and it deserves its own question:

> *If the rule's filter is a wildcard string that no compiler resolves, is the rule a specification or a guess?*

ArchUnit's own answer is `SliceAssignment` (§9.4) and `definedByAnnotation(AppModule.class)` (§10.2): both replace a wildcard with something reviewable — code, or an annotation on a package. The `@AppModule` pattern is the strongest of these, because the policy sits next to the package in source, is versioned with it, and shows up in a diff that touches the module. **If you write only one rule in the first quarter, make it an `@AppModule` rule or a `definedByAnnotation` rule**, because it is the one whose definition a reviewer can actually check.

### 16.4 A Cymbal Bank adoption plan — three phases, one owner

Cymbal Bank is the fictional institution this section uses. Everything below about it is invented; the tool behaviour it relies on is verified in the sections cited.

**Phase 1 (weeks 1-3) — six rules, one module, no freezing.**

- One rule file per deployable: `@AnalyzeClasses(packagesOf = PaymentsApplication.class, importOptions = {DoNotIncludeTests.class, DoNotIncludeJars.class})`. `packagesOf` so a package rename does not silently retarget the rules (§13.2); the import options so test fixtures and jars are out (§6.2).
- Rules, in order of value: (1) services must not reach controllers; (2) persistence must only be reached from services; (3) no field injection, from `GeneralCodingRules` — the guide documents the rule's *content* ("classes do not use field injection, but constructor injection instead") but this guide did not verify the constant's field name, so take the name from the javadoc rather than from memory, or write the `classes().should()` form directly; (4) no `System.out` or `System.err`; (5) `slices().matching("..payments.(*)..").should().beFreeOfCycles()`; (6) an `@AppModule`-driven allowed-dependencies rule.
- Success criterion is not "all rules pass". It is **"every rule for which the selection is non-empty has a recorded decision"**.

**Phase 2 (weeks 4-6) — freeze what cannot be fixed, and make the store an artefact.**

- Commit the store. Set `freeze.store.default.path` to a path inside the repository. Set `freeze.store.default.allowStoreCreation=false` in CI and rely on a developer machine to create it, exactly as the guide's advice implies (§12.3).
- Decide the `allowStoreUpdate` policy explicitly and write it down; do not leave the default `true` unexamined.
- Add `archunit.properties` to the review checklist alongside the build file. It is now the file that decides what the build means (§14.6).

**Phase 3 (months 2-3) — modules, onion, and one metric with a threshold.**

- Extend from layering to `onionArchitecture()` or the jMolecules hexagonal verification, and record which one and why (§9.3, §10.4). Take **one** metric — RACD against the guide's `0.6` acyclicity bound — put a ceiling in the decision record and publish it monthly; do not publish the other eight metrics until someone asks a question they answer (§11.4).

**The operational arithmetic, illustrative:** 6 rules at 0.5 engineer-day each is 3 days; freezing setup including a run of the full suite is 1 day; CI wiring and one review round is 0.5 days. Total 3 + 1 + 0.5 = **4.5 engineer-days** for one developer across three calendar weeks, of which the calendar is longer than the effort because the reviews are the point. Those four and a half days are invented; the sequence is what transfers.

### 16.5 The Cymbal Bank rule file, in shape

```java
@AnalyzeClasses(
    packagesOf = PaymentsApplication.class,
    importOptions = {DoNotIncludeTests.class, DoNotIncludeJars.class})
public class PaymentsArchitectureTest {
    // the decision: controllers are the only entry point
    @ArchTest
    static final ArchRule services_never_call_controllers =
        noClasses().that().resideInAPackage("..service..")
            .should().accessClassesThat().resideInAPackage("..controller..")
            .because("Cymbal Bank ADR-014: controllers are the only inbound adapter");
    // the decision: payments sub-domains stay acyclic; frozen while legacy debt is repaid
    @ArchTest
    static final ArchRule payments_domains_are_acyclic =
        FreezingArchRule.freeze(
            slices().matching("..payments.(*)..").should().beFreeOfCycles()
                .because("ADR-021: sub-domains must not form cycles"));
}
```

Two properties to copy: every rule carries `.because(..)` with an ADR number, so the failure message prints the reason — the only documentation anyone reads at 2am — and the rule that cannot pass today is frozen **in the rule file itself**, so the mitigation is as visible as the rule.

### 16.6 What to measure after ninety days

Measured, not invented — these four are observable from the repository:

- **Number of rules and the number that select at least one class.** If any rule selects zero, `failOnEmptyShould` should have failed it; a silent zero means the property was turned off (§14.4).
- **The frozen violation count, month by month.** It should be monotone by construction. If it went up, something refroze or excluded — check for `freeze.refreeze` and for `archunit_ignore_patterns.txt` in the diff history.
- **The number of PRs that changed a rule or a property** (a change is an architecture decision and belongs in the ADR record; zero in a quarter means either perfect stability or nobody looks), and **time from a rule failure to triage**: the message contains a file and a line, so if triage takes days it is not being routed to the author.

Targets for those metrics would be invented here and therefore are not given. Put them in the adoption decision record, where the reader can tell who chose them.

### 16.7 The failure modes, as a list

1. **Tests nobody runs.** The suite is written, the pull request is green, and no pipeline step executes it. A rule without a `@ArchTest` discovery path or a CI invocation is a comment with a compiler dependency (§16.1 objection 2).
2. **Empty-should rules that pass.** A package is renamed, the filter matches nothing, and the rule reports success for ever. `failOnEmptyShould` is on by default, which is the only reason this is loud; someone sets it to `false` to unblock a build and it becomes silent (§14.4).
3. **The too-strict rule that gets deleted.** A rule that fails on every team for three sprints is deleted in a commit titled "fix build", and the ADR still claims it is enforced (§16.1 objection 5).
4. **The frozen baseline updated on every commit.** `freeze.store.default.allowStoreUpdate` is `true` by default, so the store can be regenerated to green with no review; `-Darchunit.freeze.refreeze=true` in a build script is the same failure, faster (§12.3, §12.4).
5. **The import paid in every build.** Using `new ClassFileImporter()` per rule method multiplies the largest single step by the number of rule methods (§6.3) — an illustrative 90-second import becomes 90 seconds per rule method, on every build, for the same answer.
6. **Rules that describe a diagram instead of the code.** A rule written to match the boxes on a slide, rather than the packages in the repository, passes for a year while enforcing nothing; the PlantUML feature makes this easy to do by accident (§11.1, §16.3).
7. **The rule set that becomes a second architecture to maintain.** Rules nobody can amend, with description strings that have drifted from the design, are a second design document that compiles — and it is the one that wins arguments, because it fails the build (§16.1 objection 5).
8. **Green tests over a bad design.** Layers enforced perfectly around a domain model that is wrong pass every gate and prove nothing about the system (§2.2, §16.2).

### 16.8 The worked example, with the arithmetic shown

**Illustrative throughout.** The class count, the per-class cost and the rule count are assumptions of this section; the user guide publishes no timing numbers at all (§6.3).

- **Class count and import time.** Assume **4,000** production classes and an assumed bytecode import cost of **1 ms per class**: 4,000 × 1 ms = 4,000 ms ≈ **4 s** for one cold import.
- **The caching effect.** With `@AnalyzeClasses` the import happens once per JVM and location set and is reused by every `@ArchTest` field (§13.3), so **25** rules cost **one** import: 1 × 4 s = **4 s**. Without the JUnit support each rule method constructs its own importer: 25 × 4 s = **100 s**. That difference is the guide's stated reason for the integration (*"caching of imported classes between test runs"*, §6.3), not a measured speed-up.
- **Rule count and runtime budget.** 25 rules over the cached `JavaClasses`, assuming rule evaluation is negligible beside the import, gives a suite budget of the import plus JUnit overhead: ≈ **4 s**. Put the ceiling in writing — "architecture suite under 30 s on CI hardware" — and choose where: in the rule's `.as(..)` text, in the ADR as a policy, or in the pipeline timeout as a mechanism. This guide does not declare one of those correct.
- **CI budget.** If the whole pipeline is **12 minutes** (12 × 60 = 720 s) and the suite is 4 s of import plus 2 s of evaluation = **6 s**, the suite is 6 / 720 ≈ **0.8%** of the pipeline. The ratio is the point: a suite that becomes the longest step of the build has too many rules, an import per rule, or a classpath that has outgrown a test-time check.
- **The twelve-month ratchet.** The §12.6 numbers, unchanged: 137 baseline violations, 9 fixed per two-week sprint over 14 sprints → 9 × 14 = 126 removed, 137 − 126 = **11** left, 126 / 137 = **92%** retired. The store costs 137 × 180 B ≈ **24 KB**.
- **The violation a review missed.** An invented illustration, not a report from any bank: a new `PaymentReconciliationJob` lands in `..service..` and calls a `..controller..` class directly to reuse its DTO mapper. The rule of §16.5 fails with `Method <com.cymbal.payments.service.PaymentReconciliationJob.run()> calls method <com.cymbal.payments.controller.SomeController.toDto(..)> in (PaymentReconciliationJob.java:42)`. No reviewer reads "reuse a DTO mapper" as an architecture change; a static graph does.

## 17. The Claims Audit, What Could Not Be Verified, Glossary and The Close

### 17.1 Verified — with sources and the date of verification

All verified **2027-01-02 (UTC)**.

- **Version 1.5.1 released 25 September 2026, latest**, prior releases 1.5.0 (4 Aug 2026), 1.4.2 (18 Apr 2026), 1.4.1 (7 May 2025). GitHub releases page for `TNG/ArchUnit`; cross-checked at Maven Central (`maven-metadata` `lastUpdated 20260925070754`; `archunit/1.5.1/` listing 2026-09-25 07:03).
- **archunit.org's News block still lists 1.5.0 (4 Aug 2026) as newest.** Single-page user guide / site, 2027-01-02. This is the website lagging, not a different release track.
- **4.0k stars, 362 forks, 2,831 commits, 49 watching; last commit on `main` 29 Dec 2026 "add areAbstract/areStatic/areFinal to the classes fluent API"; Apache-2.0, redistributing ASM (BSD) and Google Guava (Apache 2.0).** Repository page and README licence section.
- **Module inventory** (`archunit`, `archunit-junit4`, `archunit-junit5-api/-engine/-engine-api`, `archunit-junit6-api/-engine/-engine-api`, `archunit-example`; `example-plain/-junit4/-junit5/-junit6` in the tree; `TNG/ArchUnit-Examples` for the released version) and **annotation locations** (`archunit-junit/src/api/java/com/tngtech/archunit/junit/`: `ArchTest`, `AnalyzeClasses`, `ArchIgnore`, `ArchTests`, `CacheMode`, `LocationProvider`, `ArchTag`, `ArchTags`; JUnit 5 and 6 API modules each with `AnalyzeClasses`, `ArchTag`, `ArchTags`, `ArchTest`). User guide §1.1; repository tree, 2,686 paths.
- **Every class, method and package name quoted in §§4-14**: `ArchRuleDefinition` with `classes()`, `noClasses()`, `methods()`, `members()`, `fields()`, `codeUnits()`, `constructors()` and their `no*` forms, `priority(Priority.LOW)`, `because(..)`, `as(..)`, `allowEmptyShould(..)`, `check(..)`; `ClassFileImporter` with `importPackage(s)`, `importPath`, `importClasspath`, `importPackagesOf`, `withImportOption`, `ImportOption.Predefined.DO_NOT_INCLUDE_JARS` / `DO_NOT_INCLUDE_TESTS`; `Location`, `PackageMatcher`, `DescribedPredicate`, `ArchCondition`, `SimpleConditionEvent.violated(item, message)`, `HasName.Predicates.name(..)`, `JavaClass.Predicates.simpleName(..)` / `assignableTo(..)` / `type(..)`, `forSubtype()`, `ArchConditions.callMethod(..)`, `ClassesTransformer`, `AbstractClassesTransformer`, `all(..).that(..).should(..)`. User guide §§2-10, quoted at the point of use.
- **Every Library API name quoted**: `Architectures.layeredArchitecture()` / `onionArchitecture()`, `SlicesRuleDefinition`, `SliceAssignment`, `SliceIdentifier.of/ignore`, `CycleDetector.detectCycles`, `ModuleRuleDefinition`, `ArchModules.defineByPackages(..).modularize(..)`, `ArchModule.getModuleDependenciesFromSelf()`, `GeneralCodingRules`, `DependencyRules`, `ProxyRules`, `adhereToPlantUmlDiagram` with `consideringAllDependencies` / `consideringOnlyDependenciesInDiagram` / `consideringOnlyDependenciesInAnyPackage` / `ignoreDependencies`, `MetricsComponents.fromPackages(..)`, `MetricsComponent`, `ArchitectureMetrics.lakosMetrics/componentDependencyMetrics/visibilityMetrics`, `FreezingArchRule.freeze/persistIn/associateViolationLinesVia`, `ViolationStore.initialize(props)`, `FailureDisplayFormat.formatFailure(HasDescription, FailureMessages, Priority)`, `ArchTests.in(..)`, `CacheMode.PER_CLASS`, `LocationProvider.get(Class<?>)`, `ArchUnitRunner`, `@AnalyzeClasses(packages, packagesOf, classes, locations, importOptions, wholeClasspath, cacheMode)`, `@ArchTest`, `@ArchIgnore`. User guide §§2-10.
- **Every property and default quoted** — `freeze.store.default.path`, `freeze.store.default.allowStoreCreation` (false), `freeze.store.default.allowStoreUpdate` (true), `freeze.refreeze` (false), `freeze.store`, `freeze.lineMatcher`, `cycles.maxNumberToDetect` (100), `cycles.maxNumberOfDependenciesPerEdge` (20), `resolveMissingDependenciesFromClassPath`, `classResolver`, `classResolver.args`, the seven `import.dependencyResolutionProcess.maxIterationsFor*` (`1`, `1`, `-1`, `-1`, `-1`, `-1`, `-1`), `enableMd5InClassSources`, `archRule.failOnEmptyShould`, `failureDisplayFormat`, `junit.testFilter`, `junit.displayName.replaceUnderscoresBySpaces`. User guide §§8.2, 8.6, 9.1, 10.
- **Verbatim failure message** in §4.4 (`Architecture Violation [Priority: MEDIUM]`, `(1 times)`), the `archunit_ignore_patterns.txt` semantics (regex per line, `#` comments, classpath root) and the JPMS quotation in §10.5 — all verbatim from the guide's §7.1, §7.8 and the §8.3 note.
- **Spring Modulith**: `ApplicationModules.of(Application.class).verify()`, the three checks, `detectViolations()`, `throwIfPresent()`, `VerificationOptions`, `JMoleculesArchitectureRules.ensureHexagonal(VerificationDepth.STRICT)` as an additional verification, and the statement that Spring Modulith *"optionally integrates with the jMolecules ArchUnit library"*. `docs.spring.io/spring-modulith/reference/verification.html`, 2027-01-02.
- **jMolecules**: description *"Libraries to help developers express architectural abstractions in Java code"*, Apache-2.0, module names, `org.jmolecules:jmolecules-ddd:1.9.0`; integration at `github.com/xmolecules/jmolecules-integrations/tree/main/jmolecules-archunit`. `github.com/xmolecules/jmolecules` and the Spring Modulith docs, 2027-01-02.
- **Repository gap measurement**: 747 `.md` files; `ArchUnit` in 2 files; `fitness function` in 3; `Spring Modulith` in 0. Grep over the repository, 2027-01-02, before this file existed.
- **Neighbouring tools** (§15.5): each tool's own README/api description, repository metadata (stars, licence, commit counts) and the ArchUnitNET pointer on archunit.org's home page; all 2027-01-02.
- **The fitness-function definition** (§2.2): quoted from InfoQ's article of 14 April 2025, which attributes it to Ford, Parsons, Kua and Sadalage. Fetched 2027-01-02.

### 17.2 Flagged — used, but with the caveat attached

- **Onion = Hexagonal = Ports and Adapters.** The guide says *"In an 'Onion Architecture' (also known as 'Hexagonal Architecture' or 'Ports and Adapters')"*. The three have different lineages; the guide's parenthetical is a conflation. §9.3 says so where it matters (the rule set does not enforce "ports" in the strict sense).
- **`ArchTag` / `ArchTags`.** Present in the repository tree and in both JUnit API modules; **not described anywhere in the user guide** — existence verified, semantics not asserted. **Onion architecture semantics** are the guide's restatement of Jeffry Palermo's post; the post itself was not re-fetched in this pass.
- **"Ports and adapters"/hexagonal rule sets in jMolecules.** Named via the Spring Modulith documentation (`JMoleculesArchitectureRules.ensureHexagonal(..)`); the jMolecules integrations module itself was not read, so the rule set's contents are not described.
- **Definition of architectural fitness function** is second-hand (InfoQ quoting the book); the book's edition and page were not verified.

### 17.3 Rejected — checked and not used

- **`JavaNamingConventions`** — no such class exists. Checked against all 2,686 paths on `main`, 2027-01-02. There is no naming-conventions library; naming is written with `haveSimpleNameStartingWith(..)` / `haveSimpleNameEndingWith(..)` / `haveNameMatching(..)` rules (§2.4).
- **`@FreezeRules`** — no such annotation exists in the tree. Freezing is `FreezingArchRule.freeze(rule)` (§2.4, §12.2).
- **`onlyDependOnClassesThat(..)` and `onlyAccessClassesThat(..)`** — not present in any example in the user guide. They may well exist in the fluent API, but this guide does not name them, because a rule snippet with a non-existent method costs the reader a compile cycle. `onlyHaveDependentClassesThat(..)` and `accessClassesThat()` / `dependOnClassesThat()` are the verified spellings used here.
- **A configuration property called `extension`** — not verified, not used.
- **Any performance figure for import or rule evaluation** — the user guide contains none. §6.3 quotes the guide's qualitative statement and prints only count arithmetic, labelled as such.
- **Any claim that Spring Modulith delegates its core verification to ArchUnit** — the documentation does not say it; §10.4 explicitly declines the claim.

### 17.4 What could not be verified

- **ArchUnitNET's documentation.** `archunitnet.readthedocs.io` did not render when fetched in this pass. The port is verified only because archunit.org's home page links it as *"a port for .NET/C#, which you can find here"*. No API, version or feature-parity claim is made in §15.5.
- **The book *Building Evolutionary Architectures* at source.** The O'Reilly product page did not render. The fitness-function definition is quoted from InfoQ and labelled as second-hand; no edition, year or page is printed.
- **jQAssistant's manual.** Not read. §15.5 lists it by its own tagline and repository contents and makes no claim about its query language, storage or rule format.
- **The contents of `jmolecules-archunit`.** Not read; described only as the ArchUnit extension published under `jmolecules-integrations`.
- **The `ArchTag` / `ArchTags` semantics.** Present, undocumented in the guide, not guessed at.
- **Performance and memory behaviour on a real estate.** Not measured by this guide. Every count in §§12.6, 16.4 and 16.8 is invented and labelled **illustrative**; the arithmetic is shown so it can be replaced with real numbers — the 1 ms per class and 4,000-class figures in §16.8 are assumptions, not observations.
- **Whether `onlyDependOnClassesThat(..)` / `onlyAccessClassesThat(..)` exist** (see §17.3), and **publication dates for the 2,686-path tree's individual files**: the tree was a snapshot on 2027-01-02, and only the last-commit date for `main` (29 Dec 2026) is verified.

### 17.5 Glossary

- **Access** — A dependency edge from a code unit to a field (`JavaFieldAccess`), method (`JavaMethodCall`) or constructor (`JavaConstructorCall`).
- **Architecture fitness function** — *"any mechanism that provides an objective integrity assessment of some architecture characteristic or combination of architecture characteristics"* (Ford, Parsons, Kua, Sadalage).
- **ArchModule** — ArchUnit's named module over packages or an annotation, carrying declared dependencies and exposed packages.
- **ArchRule** — an evaluated assertion: a filter over imported objects plus a condition.
- **Capture group** — `(*)` or `(**)` in a package identifier; its value becomes a slice identifier.
- **Code unit** — a method, constructor, class initializer or static initializer; the only thing that can be the origin of an access.
- **Empty should** — a rule whose filter selects nothing, so the condition is evaluated over no input. Fails by default.
- **Freezing** — wrapping a rule in `FreezingArchRule` so that only *new* violations fail the build.
- **ImportOption** — a predicate over `Location` deciding what is imported; custom, or the predefined `DO_NOT_INCLUDE_JARS` / `DO_NOT_INCLUDE_TESTS`.
- **Location** — a `file:` or `jar:` URI that ArchUnit imports.
- **Package identifier** — the `*`, `..`, `(*)`, `(**)`, `[a|b]` pattern language of `PackageMatcher`; matched against the **package name**, not the FQN.
- **Priority** — `Priority.MEDIUM` by default; a label printed in the failure message, not a severity threshold.
- **Ratchet** — the property that the recorded violation set can only shrink as violations are fixed.
- **Slice** — classes grouped by a captured package segment, for acyclicity and independence assertions.
- **Stub** — a synthesised `JavaClass` for a class not imported and not found: FQN plus the member called, and little else.
- **Violation store** — the persisted set of known violations; plain text files by default.
- **ViolationLineMatcher** — the comparison used to associate a new violation line with a stored one; ignores line numbers, anonymous-class numbers and lambda numbers by default.

### 17.6 Cross-references

Siblings in this repository, and what each owns: [architecture_decision_record_guide.md](architecture_decision_record_guide.md) (write the decision the rule enforces — it already points at a rule tool); [monolith_to_microservices_guide.md](monolith_to_microservices_guide.md) (the boundary a slice or module rule makes falsifiable); [domain_driven_design_guide.md](domain_driven_design_guide.md) (bounded contexts and aggregates, the vocabulary `onionArchitecture()` and the jMolecules annotations encode); [audit_as_code_guide.md](audit_as_code_guide.md) (controls as evidence — a frozen violation store is a crude instance); [test_orchestration_guide.md](test_orchestration_guide.md) (where the suite runs); [risk_based_testing_guide.md](risk_based_testing_guide.md) (a cheap test with an unusual failure mode); [cqrs_event_sourcing_guide.md](cqrs_event_sourcing_guide.md) (read-model-must-not-call-write-model, usually the first rule anyone needs).

Parent references: [../banking/bian_banking_architecture_guide.md](../banking/bian_banking_architecture_guide.md) (the industry architecture framework a layering rule rarely matches); [../banking/operational_resilience_framework_guide.md](../banking/operational_resilience_framework_guide.md) (operational resilience, where no static graph helps); [../banking/mas_regulations_guidelines_guide.md](../banking/mas_regulations_guidelines_guide.md) (the regulatory instrument map these controls sit under).

The gap this guide closes, in one sentence: **no other guide in this repository explains what an architecture rule can be made to fail the build for, what it cannot see, and how to keep it honest while a legacy codebase is paid down.**

### 17.7 The Close

ArchUnit is a small, well-maintained, honestly documented library that turns one sentence of architecture into one failing assertion over an inferred bytecode graph. That is worth having, and it is worth having for a reason that has nothing to do with enforcement: a rule file is the one artefact where an architectural decision is written down in a form that a machine checks and a reviewer can read. Everything else — the freezing store, the slices, the module annotations, the PlantUML diagrams, the metrics — is scaffolding for that.

The failure to watch for is not a rule that fails. It is a suite that passes because the rules no longer select anything, or because the freeze was refrozen, or because someone set an iteration budget to zero to make the build faster. Those failures are invisible in review, they arrive green, and they cost nothing in the sprint. `failOnEmptyShould` catches the loud version of exactly one of them; §16.1 lists the rest.

And keep the ceiling in mind. The static graph is 80% right on a dynamic system, and the 20% is where the incidents live. So: write fewer rules than you want, put the ADR number in `.because(..)`, scope every rule to the packages you actually import, freeze the debt rather than the rule, and check that the enforced layers are the ones the architecture framework, the resilience plan and the regulator would recognise. Architecture tests are a cheap, durable, partial argument — and a partial argument that runs on every commit beats a complete one that lives in a slide deck.

Verification pass: 2027-01-02. Sources read and dated in §17.1; sources unreachable listed in §17.4; every invented number in §§12.6 and 16.4 marked illustrative, with its arithmetic shown; no method name, property or default is printed that was not read at source.

**Signed:** Jack Liu Shurui, Solution Architect — 2027-01-02.
