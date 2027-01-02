# Loan Re-aging and Re-amortization

Both operations restructure loan repayment obligations, but they address different problems.

```
Operation	      Purpose
Re-aging	      Reschedule overdue obligations into new repayment installments
Re-amortization	  Redistribute overdue principal across remaining installments
Rescheduling	  Modify the loan repayment schedule under revised terms
```

## Loan re-aging

```mermaid
sequenceDiagram
    autonumber

    participant Service as Loan Service
    participant Processor as AdvancedPaymentScheduleTransactionProcessor
    participant Loan as Loan
    participant Schedule as Repayment Schedule
    participant EMI as ProgressiveEMICalculator
    participant Txn as LoanTransaction

    Service->>Processor: Process re-aging transaction
    Processor->>Loan: Retrieve outstanding obligations
    Processor->>Schedule: Identify overdue installments

    Processor->>Processor: Determine amounts eligible for re-aging

    alt No eligible outstanding amount
        Processor->>Txn: Reverse ineffective transaction
    else Eligible outstanding amount exists
        Processor->>Txn: Update re-aging transaction amounts
        Processor->>Schedule: Adjust affected installments
        Processor->>Processor: Calculate new installment amounts

        loop New re-aging installments
            Processor->>Schedule: Generate repayment due date
            Processor->>Schedule: Merge or insert installment
        end

        Processor->>EMI: updateModelRepaymentPeriodsDuringReAge(...)
        EMI-->>Processor: Updated interest schedule model
        Processor->>Loan: Update derived loan balances
    end

    Processor-->>Service: Re-aging completed
```

## Loan re-amortization

```mermaid
sequenceDiagram
    autonumber

    participant Service as Loan Service
    participant Processor as AdvancedPaymentScheduleTransactionProcessor
    participant Schedule as Repayment Schedule
    participant EMI as ProgressiveEMICalculator
    participant Loan as Loan

    Service->>Processor: Process re-amortization transaction
    Processor->>Schedule: Identify overdue principal
    Processor->>Schedule: Identify remaining installments

    Processor->>Processor: Calculate principal redistribution

    loop Remaining installments
        Processor->>Schedule: Adjust scheduled principal
        Processor->>Schedule: Apply applicable rounding
    end

    Processor->>EMI: updateModelRepaymentPeriodsDuringReAmortization(...)
    EMI-->>Processor: Updated interest schedule

    Processor->>Loan: Recalculate derived balances
    Processor-->>Service: Re-amortization completed
```