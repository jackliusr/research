# Loan Prepayment and Early Closure

When a borrower wants to settle a loan before its maturity date, the system must calculate the outstanding settlement amount rather than simply sum all future installments.


```mermaid
sequenceDiagram
    autonumber

    participant API as Loan API
    participant Service as Loan Service
    participant Generator as ProgressiveLoanScheduleGenerator
    participant Model as Interest Schedule Model
    participant EMI as ProgressiveEMICalculator
    participant Schedule as Repayment Schedule

    API->>Service: Request prepayment amount
    Service->>Generator: calculatePrepaymentAmount(...)

    Generator->>Schedule: Identify installment for settlement date
    Generator->>Generator: Resolve pre-closure interest strategy

    alt TILL_PRE_CLOSURE_DATE
        Generator->>Generator: Use settlement date
    else TILL_REST_FREQUENCY_DATE
        Generator->>Generator: Use applicable repayment period date
    else Unsupported strategy
        Generator-->>Service: Throw exception
    end

    Generator->>Model: Retrieve saved interest schedule
    Model-->>Generator: Interest schedule model

    Generator->>EMI: getOutstandingAmountsTillDate(...)
    EMI-->>Generator: Outstanding principal and interest

    Generator->>Schedule: Include additional amounts
    Generator->>Schedule: Calculate outstanding fees and penalties
    Generator->>Generator: Apply applicable adjustments

    Generator-->>Service: OutstandingAmountsDTO
    Service-->>API: Prepayment quotation

    Note over API,Service: Actual repayment and closure are separate operations
```

A simplified settlement amount can be expressed as:

```math
S=P+I+F+C
```

Where:
- $P$: outstanding principal
- $I$: applicable outstanding interest
- $F$: outstanding fees
- $C$: outstanding penalties
Source: ProgressiveLoanScheduleGenerator.java