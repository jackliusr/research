# Loan Transaction Reprocessing

What happens when a repayment is backdated, reversed or inserted between existing financial transactions?

Instead of simply adjusting the outstanding balance, Fineract can replay loan transactions to reconstruct the affected financial state.

This is particularly important because a historical repayment may affect subsequent interest calculations, payment allocations and accounting entries.


```mermaid
sequenceDiagram
    autonumber

    participant Service as ReprocessLoanTransactionsServiceImpl
    participant Processing as LoanTransactionProcessingService
    participant Processor as AdvancedPaymentScheduleTransactionProcessor
    participant EMI as ProgressiveEMICalculator
    participant Loan as Loan Aggregate
    participant Repo as LoanTransactionRepository
    participant Accounting as LoanJournalEntryPoster
    participant Event as ReplayedTransactionBusinessEventService

    Service->>Service: Retrieve transactions for reprocessing
    Service->>Processing: reprocessLoanTransactions(...)
    Processing->>Processor: reprocessProgressiveLoanTransactions(...)

    Processor->>Processor: Reset charge payment amounts
    Processor->>Processor: Remove generated additional installments
    Processor->>Processor: Reset installment derived balances

    Processor->>EMI: generateInstallmentInterestScheduleModel(...)
    EMI-->>Processor: Interest schedule model

    Processor->>Processor: createSortedChangeList(...)

    loop Chronologically ordered changes
        alt Loan term variation
            Processor->>EMI: Apply schedule variation
        else Loan transaction
            Processor->>Processor: Reprocess transaction allocation
        else Loan charge
            Processor->>Processor: Reprocess charge
        end
    end

    Processor-->>Processing: ChangedTransactionDetail
    Processing-->>Service: Changed transactions

    Service->>Loan: Update transaction references and balances
    Service->>Loan: Recalculate summary fields
    Service->>Service: Recalculate accrual activity

    loop Changed transactions
        Service->>Repo: Persist replacement transaction
        Service->>Accounting: Post replacement journal entries

        opt Original transaction exists
            Service->>Accounting: Post reversal journal entries
        end

        Service->>Event: Raise transaction replayed events
    end
```

Design concepts:
- Deterministic transaction replay
- Historical transaction correction
- Derived-state reconstruction
- Compensating accounting entries
- Auditability

Although this resembles Event Sourcing, Fineract's loan transaction replay mechanism should not be confused with a fully event-sourced architecture.

Source: ReprocessLoanTransactionsServiceImpl.java