# Progressive Interest Recalculation

Interest recalculation is necessary when actual loan transactions differ from the original repayment schedule.

Typical scenarios include:
- Early repayment
- Late repayment
- Partial repayment
- Additional disbursement
- Interest rate changes
- Backdated transactions

```mermaid
sequenceDiagram
    autonumber

    participant Processor as AdvancedPaymentScheduleTransactionProcessor
    participant Loan as Loan
    participant EMI as ProgressiveEMICalculator
    participant Model as ProgressiveLoanInterestScheduleModel
    participant Period as RepaymentPeriod
    participant Installment as LoanRepaymentScheduleInstallment

    Processor->>Loan: Check interest recalculation eligibility

    alt Recalculation enabled and applicable
        Processor->>EMI: recalculateModelOverdueAmountsTillDate(...)

        EMI->>Model: Retrieve repayment periods

        loop Affected repayment periods
            EMI->>Period: Retrieve outstanding principal
            EMI->>Period: Calculate applicable rate factor
            EMI->>Period: Recalculate interest amounts
            EMI->>Model: Update repayment period
        end

        EMI-->>Processor: Recalculation result

        opt Interest schedule changed
            loop Matching repayment installments
                Processor->>Model: Get updated period amounts
                Processor->>Installment: Update principal and interest
                Processor->>Installment: Check obligations met
            end
        end
    else Recalculation not applicable
        Processor->>Processor: Preserve existing schedule
    end
```

At its simplest, interest calculation follows the relationship:

```math
I = P \times r \times {\frac d B}
```

Where:
- $P$: outstanding principal
- $r$: annual interest rate
- $d$: applicable number of days
- $B$: configured year basis

The actual progressive loan algorithm is more sophisticated because it considers repayment periods, balance changes, rate factors, loan configuration and rounding.


Source: ProgressiveEMICalculator.java