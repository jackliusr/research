# Savings Interest Calculation

Savings interest calculation differs from loan interest calculation because it depends on deposit balances, balance changes, interest calculation periods, compounding periods and posting dates.

Key class: SavingsAccountInterestCalculationServiceImpl

```mermaid
sequenceDiagram
    autonumber

    participant Job as Savings Interest Job or API
    participant Service as SavingsAccountInterestCalculationServiceImpl
    participant Account as SavingsAccount
    participant Calculator as Savings Interest Calculator
    participant Period as PostingPeriod
    participant Summary as SavingsAccountSummary

    Job->>Service: calculateInterestUsing(...)

    Service->>Account: Determine calculation end date

    alt Pivot configuration enabled
        Service->>Account: Retrieve pivot opening balance
    else Full calculation
        Service->>Account: Use initial opening balance
    end

    Service->>Account: recalculateDailyBalances(...)
    Account-->>Service: Recalculated balances

    Service->>Calculator: calculatePostingPeriods(...)

    loop Interest posting periods
        Calculator->>Period: Determine applicable balance
        Calculator->>Period: Apply interest rate
        Calculator->>Period: Calculate period interest
        Calculator->>Period: Apply compounding rules
    end

    Calculator-->>Service: Interest posting periods
    Service->>Summary: updateFromInterestPeriodSummaries(...)
    Service->>Account: Update account summary

    Service-->>Job: Interest calculation completed

    Note over Job,Account: Interest posting is a subsequent operation
```

Design concepts:
- Daily balance calculation
- Interest compounding
- Calculation versus posting
- Pivot-based calculation optimization
Source: SavingsAccountInterestCalculationServiceImpl.java