# Overall Financial Engine Architecture

The following diagram connects the major algorithms into a logical architecture.

```mermaid
flowchart TD
    API[REST API]
    CMD[Command Dispatcher]
    Handler[Command Handler]
    Service[Loan Business Service]

    API --> CMD
    CMD --> Handler
    Handler --> Service

    subgraph LoanEngine[Loan Processing Engine]
        Schedule[Loan Schedule Generation]
        EMI[Progressive EMI Calculator]
        Allocation[Payment Allocation]
        Reprocessing[Transaction Reprocessing]
        Interest[Interest Recalculation]
        Restructure[Re-aging and Re-amortization]
        Settlement[Prepayment Calculation]

        Schedule --> EMI
        Allocation --> EMI
        Interest --> EMI
        Reprocessing --> Allocation
        Reprocessing --> Interest
        Restructure --> EMI
        Settlement --> EMI
    end

    Service --> Schedule
    Service --> Allocation
    Service --> Reprocessing
    Service --> Restructure
    Service --> Settlement

    subgraph COB[Close of Business Engine]
        Accrual[Accrual Processing]
        Delinquency[Delinquency Processing]
        Savings[Savings Interest Processing]
    end

    subgraph Infrastructure[Financial Infrastructure]
        Accounting[Accounting Engine]
        Events[Business Event Framework]
        Outbox[External Event Repository]
        Broker[Message Broker]
        DB[(Database)]

        Events --> Outbox
        Outbox --> Broker
        Accounting --> DB
        Outbox --> DB
    end

    Service --> Accounting
    Service --> Events
    LoanEngine --> DB
    COB --> LoanEngine
    COB --> Accounting
    COB --> Events
```