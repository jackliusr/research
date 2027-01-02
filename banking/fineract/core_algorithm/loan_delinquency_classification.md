# Loan Delinquency Classification

Delinquency processing determines how overdue a loan is and assigns it to an appropriate delinquency range.

```mermaid
sequenceDiagram
    autonumber

    participant COB as Loan COB Job
    participant Service as Delinquency Processing
    participant Loan as Loan Aggregate
    participant Schedule as Repayment Schedule
    participant Policy as Delinquency Configuration
    participant Repo as Delinquency Repository
    participant Event as Business Event Notifier

    COB->>Service: Evaluate loan using business date
    Service->>Loan: Retrieve loan status
    Service->>Schedule: Retrieve unpaid installments
    Service->>Policy: Retrieve applicable delinquency rules

    alt Loan has overdue obligations
        Service->>Schedule: Identify oldest overdue obligation
        Service->>Service: Calculate days past due
        Service->>Policy: Resolve delinquency range

        Policy-->>Service: Matching delinquency range

        alt Delinquency classification changed
            Service->>Repo: Update delinquency classification
            Service->>Event: Notify delinquency change
        else Classification unchanged
            Service->>Service: Retain current classification
        end

    else No qualifying overdue obligations
        Service->>Repo: Clear or resolve delinquency
    end

    Service-->>COB: Processing completed
```

Example delinquency buckets:

```
DPD	    Risk classification
0	    Current
1–30	Early delinquency
31–60	Moderate delinquency
61–90	High delinquency
91+	    Severe delinquency
```

These classifications support portfolio risk measurements such as PAR30, PAR60 and PAR90.

```math

PAR_{30}=
\frac{\text{Outstanding portfolio balance of loans overdue more than 30 days}}{\text{Total outstanding loan portfolio}}
\times100\%

```

PAR is Portfolio at Risk. Unlike mutually exclusive delinquency buckets, PAR thresholds are cumulative.