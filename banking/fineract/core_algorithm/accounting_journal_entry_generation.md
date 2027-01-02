# Accounting Journal Entry Generation

Fineract translates financial transactions into double-entry accounting journal entries according to loan product accounting configuration.


```mermaid
sequenceDiagram
    autonumber

    participant Service as Loan Transaction Service
    participant Poster as LoanJournalEntryPoster
    participant Accounting as Accounting Processor
    participant Helper as AccountingProcessorHelper
    participant Mapping as Product GL Account Mapping
    participant Repo as Journal Entry Repository
    participant DB as Database

    Service->>Poster: Post journal entries for loan transaction
    Poster->>Accounting: Process financial transaction

    Accounting->>Helper: Resolve accounting context
    Helper->>Mapping: Retrieve configured GL accounts
    Mapping-->>Helper: Account mappings

    alt Loan disbursement
        Accounting->>Helper: Debit loan portfolio
        Accounting->>Helper: Credit fund source
    else Loan repayment
        Accounting->>Helper: Debit cash or settlement account
        Accounting->>Helper: Credit principal receivable
        Accounting->>Helper: Credit interest accounts
        Accounting->>Helper: Credit fee and penalty accounts
    else Transaction reversal
        Accounting->>Helper: Generate compensating journal entries
    end

    Helper->>Repo: Persist debit and credit entries
    Repo->>DB: Save journal entries

    Accounting-->>Poster: Accounting completed
    Poster-->>Service: Return
```

For example, a repayment of $1,100 under accrual accounting, comprising $1,000 principal and $100 previously accrued interest:

```
GL account	         Debit	      Credit
Cash	             $1,100	
Loan portfolio		              $1,000
Interest receivable		          $100
Total	             $1,100	      $1,100
```

Design concepts:
- Double-entry bookkeeping
- Product-level accounting configuration
- Financial audit trail
- Compensating transactions
- Separation of business and accounting logic