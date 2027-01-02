# Advanced Payment Allocation

When a customer makes a repayment, the payment must be allocated across principal, interest, fees and penalties according to the configured allocation strategy.

## Key classes:
- AdvancedPaymentScheduleTransactionProcessor
- PaymentAllocationRule
- LoanRepaymentScheduleInstallment
- LoanTransaction
- LoanTransactionToRepaymentScheduleMapping

```mermaid
sequenceDiagram
    autonumber

    participant Service as Loan Service
    participant Processor as AdvancedPaymentScheduleTransactionProcessor
    participant Rule as PaymentAllocationRule
    participant Installment as LoanRepaymentScheduleInstallment
    participant EMI as ProgressiveEMICalculator
    participant Charge as LoanCharge
    participant Txn as LoanTransaction

    Service->>Processor: handleRepayment(transaction)
    Processor->>Txn: Reset derived transaction components
    Processor->>Rule: Resolve payment allocation rules

    opt Interest recalculation required
        Processor->>EMI: Recalculate interest
        EMI-->>Processor: Updated installment amounts
    end

    loop Configured allocation rules
        Processor->>Processor: Identify eligible installments

        Note over Processor: Past due, due or future installments

        loop Eligible installments
            Processor->>Installment: Get outstanding component

            alt Outstanding amount exists
                Processor->>Installment: Allocate available payment
                Installment-->>Processor: Allocated amount

                opt Principal or interest allocation
                    Processor->>EMI: Update interest schedule model
                end

                opt Fee or penalty allocation
                    Processor->>Charge: Allocate charge payment
                end

                Processor->>Txn: Update transaction components
                Processor->>Txn: Add installment mapping
                Processor->>Installment: Check obligations met
                Processor->>Processor: Reduce remaining payment
            end
        end
    end

    opt Remaining payment greater than zero
        Processor->>Txn: Record overpayment
    end

    Processor-->>Service: Processed transaction
```

The allocation order is configurable rather than hardcoded. Fineract supports different allocation rules for transaction types and strategies for distributing payments across future installments.

Design concepts:
- Strategy pattern
- Configurable business rules
- Payment waterfall
- Transaction-to-installment mapping

Source: AdvancedPaymentScheduleTransactionProcessor.java