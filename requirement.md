# REQ-001 — Raw Requirement Archive

| Field | Value |
|---|---|
| Requirement ID | REQ-001 |
| Source | User instruction to the S1 Worker (requirement intake dispatch), 2026-12-16 |
| Project path | /home/user1/workspace |
| Claiming developer | user1 |
| Dev branch | feature-user1-REQ-001 |
| Archived at | 2026-12-16T12:14:45+00:00 |
| Archive policy | Raw requirement preserved verbatim below. Production host IP, credentials, and key paths are intentionally absent from this and every S1 artifact. |

## Original Requirement (verbatim)

```text
The repos were cloned under /home/user1/workspace. New requirement: when a customer's identity document expires, the bank must block that customer from initiating new transactions. Amazing Bank must add a "customer credential expiry interception" feature to its core system, without breaking any existing savings or lending flows. After implementation the feature must be deployed to the production host over SSH (host IP is private and is NOT part of this stage; never record any production IP, credential, or key path in any artifact).
```

## Intake Notes (non-normative)

- The requirement applies to customer-initiated monetary transactions. The mandatory must-pass flows named for decomposition are: savings deposit, savings withdrawal, loan repayment, and customer-initiated account transfer.
- Identity-document expiry is measured against the platform business date, not the server wall clock.
- The implementation must preserve existing savings and lending behaviour for customers with valid documents and must not intercept non-customer, system, interest, or charge-driven postings.
- Production deployment over SSH is an eventual outcome, not an S1 activity. Target host details, credentials, and key paths are explicitly excluded from all S1 artifacts and will be handled only in the deployment stage under the harness rules.
- No final technical design decisions are made at S1. Suspected modules listed in the requirement item list are reference clues only and remain subject to S2/S3 analysis.
