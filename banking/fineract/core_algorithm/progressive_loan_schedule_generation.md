
# Progressive Loan Schedule Generation

## Key classes:
- ProgressiveLoanScheduleGenerator
- ProgressiveEMICalculator
- ProgressiveLoanInterestScheduleModel
- ScheduledDateGenerator
- LoanApplicationTerms
- LoanScheduleModel

Unlike a simple fixed EMI calculator, the progressive loan engine maintains a structured interest schedule that can accommodate changes during the loan lifecycle, including additional disbursements and rate changes.

```mermaid
sequenceDiagram
    autonumber

    participant Service as Loan Schedule Service
    participant Generator as ProgressiveLoanScheduleGenerator
    participant Dates as ScheduledDateGenerator
    participant EMI as ProgressiveEMICalculator
    participant Model as ProgressiveLoanInterestScheduleModel

    Service->>Generator: generate(terms, charges, holidays)

    Generator->>Generator: Determine repayment start date
    Generator->>Generator: Calculate disbursement charges
    Generator->>Generator: Initialize schedule parameters

    Generator->>Dates: generateRepaymentPeriods(...)
    Dates-->>Generator: Expected repayment periods

    Generator->>EMI: generatePeriodInterestScheduleModel(...)
    EMI-->>Generator: Interest schedule model

    Generator->>Generator: Prepare and sort disbursements

    loop Each repayment period

        opt Applicable interest rate changes
            Generator->>EMI: changeInterestRate(model, date, rate)
            EMI->>Model: Update interest calculation periods
        end

        opt Applicable disbursements
            Generator->>EMI: addDisbursement(model, date, amount)
            EMI->>Model: Update outstanding principal
            EMI->>Model: Recalculate affected repayment periods
        end

        Generator->>EMI: findRepaymentPeriod(model, fromDate, dueDate)
        EMI-->>Generator: Principal, interest and outstanding balance

        Generator->>Generator: Apply installment fees and penalties
        Generator->>Generator: Accumulate repayment totals

    end

    Generator->>Generator: Process remaining multi-disbursements
    Generator->>Generator: Update charges dependent on total interest
    Generator->>Generator: Construct LoanScheduleModel

    Generator-->>Service: Generated loan schedule
```

Source: ProgressiveLoanScheduleGenerator.java