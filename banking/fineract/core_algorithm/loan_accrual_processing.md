# Loan Accrual Processing

Accrual processing recognizes interest and charges as they are earned or incurred, rather than waiting for cash repayment.

Fineract's accrual activity processing is also worth investigating separately from its accounting accrual processing.

```mermaid
sequenceDiagram
    autonumber

    participant COB as Loan COB Job
    participant Step as AccrualActivityPostingBusinessStep
    participant Service as LoanAccrualActivityProcessingService
    participant Loan as Loan
    participant Schedule as Repayment Schedule
    participant Repo as LoanTransactionRepository

    COB->>Step: Process loan for business date
    Step->>Service: makeAccrualActivityTransaction(...)

    Service->>Loan: Retrieve existing accrual activities
    Service->>Schedule: Retrieve eligible installments

    loop Eligible installments
        Service->>Schedule: Determine principal and interest components
        Service->>Schedule: Determine applicable fees and penalties
        Service->>Loan: Compare with existing accrual activity

        alt New accrual activity required
            Service->>Loan: Create accrual activity transaction
            Service->>Repo: Persist transaction
        else Existing activity requires correction
            Service->>Loan: Reverse or regenerate activity
        else Already processed
            Service->>Service: No additional activity
        end
    end

    Service-->>Step: Processing completed
    Step-->>COB: Continue loan COB
```

For accounting accrual, a simplified GL example is:
```
Account	            Debit	Credit
Interest receivable	100	
Interest income		         100
```

Source: AccrualActivityPostingBusinessStep.java