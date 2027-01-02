# Apache Fineract Learning Resources

Given your background in solution architecture, banking systems, PostgreSQL and Kubernetes, I recommend learning Apache Fineract from three perspectives: **banking domain knowledge, internal engine implementation and enterprise architecture**.

## 1. Official documentation

| Resource | Coverage | Priority |
|---|---|---|
| [Apache Fineract Official Documentation](https://fineract.apache.org/docs/stable/) | Architecture, configuration, business logic, loan products, deployment | Very high |
| [Apache Fineract Official Website](https://fineract.apache.org/) | Platform capabilities, releases, community | High |
| [Apache Fineract GitHub](https://github.com/apache/fineract) | Source code, implementation, tests | Very high |
| [Mifos Developer Portal](https://mifos.readme.io/) | REST API reference and integration guides | Very high |
| [Mifos User Documentation](https://docs.mifos.org/) | Banking operations and product configuration | Very high |
| [Mifos Documentation Hub](https://mifos.org/resources/docs/) | User manuals, developer tools and community resources | High |
| [Apache Fineract Hackathon 2026](https://events.apache.org/events/2026/community-over-code/fineract.html) | Local setup, Postman exercises, debugging and integration testing | Very high |

The **2026 Apache Fineract Hackathon guide** is particularly useful for experienced developers. It provides a practical path from running Fineract locally to debugging the backend and testing loan operations.

## 2. Banking domain documentation

The Mifos user documentation is useful for understanding banking functionality before studying its Java implementation.

| Topic | Learning resource |
|---|---|
| Loan product configuration | [Loan Products](https://docs.mifos.org/mifosx/user-manual/for-administrators-mifos-x-platform/administration/products/loan-products) |
| Loan accounting | [Loan Integration with Accounting](https://mifosforge.jira.com/wiki/spaces/MIFOSX/pages/31850515/Loan%2BIntegration%2BWith%2BAccounting) |
| General ledger | [Accounting](https://docs.mifos.org/mifosx/user-manual/for-administrators-mifos-x-platform/accounting) |
| Journal entries | [Add Journal Entries](https://docs.mifos.org/mifosx/user-manual/for-operational-users-mifos-x-web-app/accounting-operations/add-journal-entries) |
| Interest and fee accrual | [Accruals](https://docs.mifos.org/mifosx/user-manual/for-operational-users-mifos-x-web-app/accounting-operations/accruals) |
| Loan loss provisioning | [Provisioning Entries](https://docs.mifos.org/mifosx/user-manual/for-administrators-mifos-x-platform/accounting/provisioning-entries) |
| Loan transaction reporting | [Loan Transactions Report](https://docs.mifos.org/mifosx/user-manual/for-operational-users-mifos-x-web-app/accounts-and-transactions/loan-accounts/how-to-generate-loan-transactions-report) |

Some Mifos documentation describes older versions, so cross-check its behavior against your target Fineract release and integration tests.

## 3. Source code and implementation

For a deep understanding of Fineract, study the following modules in the [GitHub repository](https://github.com/apache/fineract).

| Module | Purpose |
|---|---|
| `fineract-provider` | Application entry point, REST APIs and configuration |
| `fineract-core` | Shared infrastructure and domain components |
| `fineract-loan` | Loan lifecycle and servicing |
| `fineract-progressive-loan` | Progressive loan calculations and servicing |
| `fineract-savings` | Savings account management |
| `fineract-security` | Authentication and authorization |
| `integration-tests` | API and banking business scenario tests |
| `fineract-e2e-tests-runner` | Cucumber end-to-end scenarios |
| `fineract-doc` | Documentation source files |

The module structure above is based on the [official 2026 developer guide](https://events.apache.org/events/2026/community-over-code/fineract.html).

### Recommended source code exploration flow

```mermaid
flowchart TD
    A[REST API Resource] --> B[Command Processing]
    B --> C[Command Handler]
    C --> D[Write Platform Service]
    D --> E[Domain Model]
    E --> F[Business Logic / Calculation Engine]
    F --> G[Repository]
    G --> H[(PostgreSQL)]
    E --> I[Accounting Processing]
    I --> J[General Ledger]
    E --> K[Business Events]
    K --> L[External Systems]
```

This is a conceptual navigation pattern; the actual execution path varies by operation.

### Integration tests — executable documentation

I highly recommend reading the [Fineract integration tests](https://github.com/apache/fineract/tree/develop/integration-tests) instead of relying exclusively on documentation.

Search for test cases covering:

- Progressive loan schedules
- Equal installment and equal principal amortization
- Interest recalculation
- Advanced payment allocation
- Capitalized income
- Amortization adjustment
- Loan rescheduling and re-amortization
- Charge-offs and write-offs
- Backdated transactions
- Transaction reversals
- Accrual accounting
- Close of Business (COB)
- Loan delinquency

These tests are particularly valuable for understanding expected calculations, transaction sequences and edge cases.

## 4. Video tutorials and technical presentations

- **[Modularizing Fineract: The Journey So Far](https://www.youtube.com/watch?v=8qp3zQGh5s4)** — Apache Software Foundation. Modular architecture, extensibility, custom modules and security.
- **[Mifos X Tutorial – Introduction and Architecture](https://www.youtube.com/watch?v=Q5nVcs2IHYw)** — Tech With Joshua. Platform overview, system architecture and AWS deployment.
- **[Mifos YouTube Channel](https://www.youtube.com/@MifosInitiative)** — Community webinars, product demonstrations and financial inclusion use cases.

## 5. Community and technical discussions

These resources are particularly useful for investigating why certain architectural and business logic decisions were made.

| Resource | Purpose |
|---|---|
| [Apache Fineract Wiki](https://cwiki.apache.org/confluence/display/FINERACT) | Historical design documents and proposals |
| [Apache Fineract Developer Mailing List](https://lists.apache.org/list.html?dev@fineract.apache.org) | Technical discussions and architectural decisions |
| [Apache Fineract Jira](https://issues.apache.org/jira/projects/FINERACT) | Requirements, feature requests and defect analysis |
| [GitHub Pull Requests](https://github.com/apache/fineract/pulls) | Implementation changes and code reviews |
| [Mifos Web App](https://github.com/openMF/web-app) | Angular frontend demonstrating Fineract API usage |
| [Fineract Community](https://fineract.apache.org/#contribute) | Developer chat and community collaboration |

**Important:** Focus on Fineract 1.x rather than Fineract CN. According to the [official website](https://fineract.apache.org/), the CN microservices subproject was deprecated in May 2023 and subsequently archived.

## 6. Fineract knowledge map

```mermaid
mindmap
  root((Apache Fineract))
    Banking Domain
      Client Management
      Loan Management
      Savings Management
      Product Configuration
    Calculation Engines
      Interest Calculation
      Loan Schedule
      Amortization
      Payment Allocation
      Fee and Penalty
      Accrual
    Accounting
      Chart of Accounts
      General Ledger
      Journal Entries
      Cash Accounting
      Accrual Accounting
      Provisioning
    Business Processing
      Business Date
      Close of Business
      Transaction Reprocessing
      Delinquency
      Loan Restructuring
    Architecture
      Command Processing
      Multi-tenancy
      Domain Events
      Batch Processing
      Modularization
    Integration
      REST API
      Kafka
      Webhooks
      External Events
    Infrastructure
      Spring Boot
      PostgreSQL
      Kubernetes
      Observability
      High Availability
      Disaster Recovery
```

## 7. Recommended eight-week learning roadmap

| Week | Focus | Hands-on exercise |
|---|---|---|
| 1 | Platform fundamentals | Deploy Fineract and Mifos Web App |
| 2 | Loan lifecycle | Create, approve, disburse and repay a loan |
| 3 | Calculation engines | Compare flat interest, declining balance, equal principal and equal installments |
| 4 | Advanced loan servicing | Experiment with progressive loans, capitalized income and payment allocation |
| 5 | Accounting engine | Trace disbursements, repayments, accruals and journal entries |
| 6 | Batch processing | Investigate business date, COB, overdue charges and delinquency |
| 7 | Internal architecture | Debug command handlers, transaction reprocessing, domain events and persistence |
| 8 | Enterprise deployment | Design Kubernetes deployment, HA, DR, scalability and external integration |

## 8. Recommended hands-on project

Build a small digital lending platform using Fineract as the core banking engine.

```mermaid
flowchart TD
    A[Customer Portal] --> B[API Gateway]
    C[Banking Operations Portal] --> B
    B --> D[Loan Origination Service]
    D --> E[Apache Fineract]
    E --> F[(PostgreSQL)]
    E --> G[Kafka]
    G --> H[Notification Service]
    G --> I[Risk Management]
    G --> J[Data Warehouse]
    K[Payment Gateway] <--> L[Payment Service]
    L <--> E
```

This is a proposed reference architecture, not Fineract's official internal architecture.

For the project, implement:

- Loan origination and approval
- Loan disbursement and repayment
- Flexible repayment schedules
- Interest and fee calculations
- Automated accounting
- Payment reconciliation
- COB processing
- Event-driven integration
- Audit and transaction traceability

## Top five recommended resources

1. [Official Fineract Documentation](https://fineract.apache.org/docs/stable/) — Business features and technical architecture.
2. [Fineract Integration Tests](https://github.com/apache/fineract/tree/develop/integration-tests) — Actual business behavior and calculation scenarios.
3. [Apache Fineract Hackathon Guide](https://events.apache.org/events/2026/community-over-code/fineract.html) — Practical developer onboarding.
4. [Mifos User Manual](https://docs.mifos.org/) — Banking domain knowledge and configuration.
5. [Developer Mailing List](https://lists.apache.org/list.html?dev@fineract.apache.org) — Design rationale and architectural decisions.

For your experience level, prioritize **the loan calculation engine, accounting engine, transaction reprocessing engine, and COB engine**. Understanding these four areas will give you a much deeper understanding of core banking architecture beyond simply knowing how to use Fineract's REST APIs.