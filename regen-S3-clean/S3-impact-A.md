# Fineract / ABNK Impact Analysis Report — REQ-001 (Worker A, with-AOS) — REGEN (clean baseline)

> Regeneration run (new task / clean-baseline story). Produced against the **clean fineract snapshot** only, so no prior-implementation contamination. Companion machine artifact: `evidence-pack.json` (schema `s3-evidence-pack/v1`).
> This is a fresh re-generation; it does not modify the signed-off `../S3-impact-A.md`.

## Metadata

| Item | Value |
|------|-------|
| Analysis date | 2026-12-16 (regen) |
| Requirement | REQ-001 — Customer credential expiry interception |
| Target repos (located by path) | `fineract` (`/tmp/fineract-clean`, baseline), supplementary `abnk-system` (`/tmp/abnk-clean`) |
| Project root (path) | `/home/user1/workspace` |
| AOS switch (use-aos) | **on** |
| AOS snapshot (primary) | `2586b612-f8b5-4458-912b-48f0bfae88be` (fineract, status=complete, sourceVersion=head @ clean baseline `7b896ad631`, 49,695 objects) |
| AOS snapshot (gateway) | `b30ea43d-cd7d-443a-964f-b41f896b0dec` (abnk-system @ `ad5f828`, 326 objects / 1,191 links) |
| Code version | fineract `7b896ad631` (= `abnk/custom` tip, clean); abnk-system `ad5f828` (clean baseline) |
| Analysis method | AOS reverse call-chain (`link calledBy`), data-line (`query Table`/`query Class --where tableName`), error contract (`query Class ~=ExceptionMapper`), config/module surface, **plus** clean-worktree source reads. All AOS results pinned to the snapshot ids; results cached under `/tmp/aos-REQ-001-*.json`; compacted into `evidence-pack.json`. |
| Worker variant | A (with-AOS) |
| Change points | CP-01 evaluator/SPI · CP-02 savings deposit · CP-03 savings withdrawal(+force) · CP-04 loan repayment · CP-05 account transfer · CP-06 non-block preservation · CP-07 config switch · CP-08 error contract |

> Requirement scope, S1 exclusions, 25 ACs and frozen decisions D1–D18 were supplied in the dispatch and treated as frozen. No `D#` added/changed/contradicted. Existing signed artifacts untouched.

---

## 1. Change Scope & Functional Impact Analysis

| Change scope | Affected functional modules | Evidence grade | Evidence |
|---|---|---|---|
| CP-01 evaluator + read projection + SPI | `portfolio.client.domain` (read), `custom/abnk` (impl), `fineract-core` (port) | [code-confirmed] | `query Class name=ClientIdentifier` → `cls:…ClientIdentifier` (table `m_client_identifier`); `ClientIdentifier.java:53-54` (status), `:60` (issuanceDate), `:62-63` (expiryDate); `query Interface name~=ClientIdentifierRepository` → `intf:…ClientIdentifierRepository`; `DateUtils.java:238 getBusinessLocalDate` |
| CP-02 savings deposit guard | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit` | [code-confirmed] | `mtd:…SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit(:Long:JsonCommand)`; src `:281`; `link calledBy` → `DepositSavingsAccountCommandHandler.processCommand`, `gsimDeposit` |
| CP-03 savings withdrawal + force | `.withdrawal`, `.forceWithdrawal` | [code-confirmed] | `mtd:….withdrawal(:Long:JsonCommand)` src `:354` (`calledBy`→ `WithdrawSavingsAccountCommandHandler`); `mtd:….forceWithdrawal(:Long:JsonCommand)` src `:419` (`calledBy`→ `ForceWithdrawalSavingsAccountCommandHandler`) |
| CP-04 loan repayment guard | `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment(WithChargeRefundChargeType)` | [code-confirmed] | `mtd:….makeLoanRepayment(:LoanTransactionType:Long:JsonCommand:boolean)` src `:982` → `:1121`; `calledBy`→ `makeLoanRepayment`, `LoanChargeWritePlatformServiceImpl.loanChargeRefund` |
| CP-05 customer account transfer guard | `AccountTransfersWritePlatformServiceImpl.create` (NOT `transferFunds`) | [code-confirmed] | `mtd:….create(:JsonCommand)` src `:102`; `calledBy`→ `CreateAccountTransferCommandHandler.processCommand`; `transferFunds` src `:285` has **15** mixed callers (see §4) |
| CP-06 preserve non-customer/system postings | interest/charge/COB/back-office | [code-confirmed] | `transferFunds` callers include COB tasklets + FD closure (exempt); `D3`/`D6` |
| CP-07 config switch | `custom/abnk` properties | [code-confirmed] | precedent `AbnkLocalizationAutoConfiguration.java:27 @ConditionalOnProperty("abnk.localization.enabled")`; `count Class name~=Configuration` = 238 |
| CP-08 clean error contract | dedicated exception + mapper + `ApiGlobalErrorResponse` | [code-confirmed] | `query Class name~=ExceptionMapper` → 43 classes incl. `PlatformDomainRuleExceptionMapper` (`:44`, handles `AbstractPlatformDomainRuleException`); envelope `ApiGlobalErrorResponse.create(...)` `:74,:85`; gateway `CustomerChannelAdvice.java:16 @ExceptionHandler(IllegalStateException)` |

---

## 2. Data-Line Adjustment Impact Analysis

### 2.1 DB dark lines

| Affected table | Column/PK change | Related Mapper | Related entity | Evidence grade | Evidence |
|---|---|---|---|---|---|
| `m_client_identifier` | **none** (read-only: `status`, `expiry_date`, `issuance_date`; no DDL change) | n/a (JPA repo) | `cls:…ClientIdentifier` | [code-confirmed] | `query Table name~=client_identifier` → `table:m_client_identifier`; `ClientIdentifier.java:53-54,62-63`; `query Interface ClientIdentifierRepository` |

Read path is projection-only (D10): no entity widening, no `document_key` selection. No `m_savings_transaction` / `m_loan_transaction` / `m_account_transfer_transaction` schema change — the guard rejects before the write.

### 2.2 Data sync impact
None — no new table/column, no ETL/reporting surface touched.

### 2.3 Data migration impact
None — read-only projection over existing columns; no backfill.

---

## 3. Interface Impact Analysis

| Interface name | Function | Type | External systems | Impact analysis | Evidence |
|---|---|---|---|---|---|
| fineract savings transactions API | deposit / withdrawal / force-withdrawal | modify (behaviour) | none | Blocked for expired-doc customer; same 403+`CREDENTIAL_EXPIRED` contract | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:281/:354/:419`; handlers → `:33` |
| fineract loans API | repayment | modify (behaviour) | none | Blocked per D4 predicate (REPAYMENT, not recovery, chargeRefund null) | `LoanWritePlatformServiceJpaRepositoryImpl.java:982/:1121` |
| fineract account-transfers API | customer transfer create | modify (behaviour) | none | Blocked on source-owner expiry; neither leg posts (D5) | `AccountTransfersWritePlatformServiceImpl.java:102`; `CreateAccountTransferCommandHandler.processCommand` |
| gateway transfer | `POST /transfer` | modify (pass-through) | fineract | 403 propagated unchanged | `TransferController.java:28(:49)`, `TransferService.java:43(:70)` |
| gateway savings | `openFixedDeposit` (FD funding withdrawal) | modify (pass-through) | fineract | 403 propagated | `SavingsController.java:27(:49)` |
| gateway identity | `deriveStatus(businessDate, expiry)` | reference (reuse pattern) | — | Existing expiry-vs-business-date logic reused for consistency | `IdentityController.java:89(:60)` |

> No contract signature change; only additive error code `error.msg.client.credential.expired` (top-level, D8). No `/api-design` freeze change beyond the additive code.

---

## 4. Call-Chain Evidence Table (AOS `link calledBy`, snapshot 2586b612)

| Direction | Level | Object (ID / FQN) | Description | Grade | Evidence |
|---|---|---|---|---|---|
| Upstream | 1 | `DepositSavingsAccountCommandHandler.processCommand` | deposit HTTP/batch command entry | [code-confirmed] | `link calledBy` on `deposit(:Long:JsonCommand)` |
| Upstream | 1 | `gsimDeposit` (self) | alias action re-enters `deposit` | [code-confirmed] | same `calledBy` set |
| Upstream | 1 | `WithdrawSavingsAccountCommandHandler.processCommand` | withdrawal entry | [code-confirmed] | `calledBy` on `withdrawal` |
| Upstream | 1 | `ForceWithdrawalSavingsAccountCommandHandler.processCommand` | force-withdrawal entry | [code-confirmed] | `calledBy` on `forceWithdrawal` |
| Upstream | 1 | `makeLoanRepayment` → `makeLoanRepaymentWithChargeRefundChargeType` | repayment chain | [code-confirmed] | `calledBy` on `:1121` |
| Upstream | 1 | `LoanChargeWritePlatformServiceImpl.loanChargeRefund` | charge-refund path (exempt, D4) | [code-confirmed] | `calledBy` on `:1121` |
| Upstream | 1 | `CreateAccountTransferCommandHandler.processCommand` | customer transfer entry | [code-confirmed] | `calledBy` on `create` |
| Upstream | 1 | **15 callers of `transferFunds`** incl. `ExecuteStandingInstructionsTasklet`, `TransferFeeChargeForLoansTasklet`, `GuarantorDomainServiceImpl`, `payLoanCharge`, `bulkLoanDisbursal`, `disburseLoan(ToSavings)`, `handleFDAccountClosure/Maturity/PreMatureClosure` | **system/COB/batch — must stay exempt** | [code-confirmed] | `link calledBy` on `transferFunds(:AccountTransferDTO)` |
| Downstream | 1 | `ClientIdentifierRepository` (read), `m_client_identifier` | expiry read | [code-confirmed] | `query Interface`, `query Table` |

**Why the guard sits on `create`/`deposit`/`withdrawal`/`forceWithdrawal`/`makeLoanRepayment`, not `transferFunds`:** `transferFunds` is a shared writer reached by 15 system/COB/batch callers; guarding it would false-block standing instructions, FD maturity, disbursal and charge flows (D3/D6).

---

## 5. Changed-File Impact List (for S4/S5/S6)

| File | Change type | Impact reason | Evidence |
|---|---|---|---|
| `fineract-core/.../portfolio/client/domain/ClientIdentifierRepository.java` | modify | add read-only projection query (D10) | `intf:…ClientIdentifierRepository` |
| `fineract-core/.../portfolio/client/domain` (new evaluator port) | new | SPI port reachable without cycle (D9) | module edge analysis (§ matrix D4) |
| `custom/abnk/localization/identity/...` (evaluator impl) | new | ABNK impl of port | `custom/abnk` module |
| `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | modify | guard at `:281/:354/:419` before first write (D11) | `:281,:354,:419` |
| `LoanWritePlatformServiceJpaRepositoryImpl.java` | modify | guard at repayment path `:1121`, predicate D4 | `:982,:1121` |
| `AccountTransfersWritePlatformServiceImpl.java` | modify | guard at `create` `:102` (source-owner), not `transferFunds` (D5) | `:102,:285` |
| new `CredentialExpiredException` + mapper | new | dedicated top-level `CREDENTIAL_EXPIRED` (D8) | `PlatformDomainRuleExceptionMapper:44`, `ApiGlobalErrorResponse:74` |
| `AbnkLocalizationAutoConfiguration.java` (+ properties) | modify | register beans under `@ConditionalOnProperty` (D7,D12) | `:27` |
| gateway `TransferService.java` / `SavingsController.java` | modify | propagate 403 unchanged | `:70`/`:49` |

---

## 6. Open-Item List and Clarification Questions

| # | Open item | Existing evidence | Candidate answers | Impact triad | Question |
|---|---|---|---|---|---|
| 1 | Exact legacy constant emitted by `PlatformDomainRuleExceptionMapper` (for non-credential exceptions) | `:44` class; envelope `ApiGlobalErrorResponse:74` | read mapper body | low/med | Confirm no other exception must move off legacy path (D8 says keep legacy) |
| 2 | `dependencies.gradle` project edges for SPI placement | root `dependencies.gradle` shows no `implementation(project(...))` in this pass | inspect module-specific gradle | med | Confirm port module reachable from `fineract-provider` (D9) before S4 |

---

## 7. Recommended Verification List (for S6)

| # | Verification point | Related impact | Suggested case |
|---|---|---|---|
| V1 | Expired → BLOCKED; equals-date → ALLOWED; null → ALLOWED; determinism/no side-effect | CP-01 / AC-01.x | unit on evaluator (business date injected) |
| V2 | deposit blocked, zero `m_savings_transaction` row, balance unchanged | CP-02 / AC-02.1 | integration + row-count |
| V3 | withdrawal + force-withdrawal blocked | CP-03 / AC-03.1 | integration |
| V4 | repayment blocked; recovery/charge-refund exempt | CP-04 / AC-04.1, D4 | integration |
| V5 | transfer blocked, both legs unposted; loan→savings refund exempt | CP-05 / AC-05.1, D5 | integration + dual balance |
| V6 | interest/charge/COB/back-office not blocked | CP-06 / AC-06.2-4, D3 | integration (expired customer) |
| V7 | feature-off = zero lookup/bypass | CP-07 / AC-07.1, D12 | config test + repo spy |
| V8 | 403 top-level `CREDENTIAL_EXPIRED`, no leak | CP-08 / AC-08.x, D8 | controller test asserting top-level field |
| V9 | group/GL/unknown fail-open | CP-06 / D13 | integration |
| V10 | import/batch exempt via carrier, cleared in finally | CP-06 / D6 | import-vs-API test |
| V11 | existing savings/loan suites pass | AC-06.5 | regression run |

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | Worker A (with-AOS) — regen (clean baseline) | Fresh A report generated at `7b896ad631` / snapshot `2586b612`; companion `evidence-pack.json`. Awaiting developer review (human sign-off is owned by the PM). |

---

## Appendix · Cross-cutting D1–D8 × Change-point matrix

| Dimension \ CP | CP-01 | CP-02 | CP-03 | CP-04 | CP-05 | CP-06 | CP-07 | CP-08 |
|---|---|---|---|---|---|---|---|---|
| D1 Call-chain | calledBy evaluator/read [AOS] | `calledBy deposit` (2) | `calledBy withdrawal`(1)/`forceWithdrawal`(1) | `calledBy makeLoanRepayment`(2) | `calledBy create`(1); `transferFunds`(15) ctx | system callers enumerated | command-source entry | — N/A (error path) |
| D2 Data lines | `m_client_identifier` read-only | no write | no write | no write | no write | none | — | none |
| D3 Interface+landing | — | 409→ see CP-08 | see CP-08 | see CP-08 | see CP-08 | — | — | `PlatformDomainRuleExceptionMapper:44`→`ApiGlobalErrorResponse:74`; new dedicated mapper (D8) |
| D4 Module/SPI | port in `fineract-core`, impl `custom/abnk` (D9) | provider deps only | same | same | same | same | starter auto-config | core envelope |
| D5 Bypass/exclusion | — | `gsimDeposit` exempt (D6) | — | `loanChargeRefund`/recovery exempt (D4) | refund loan→savings exempt (D5); 15 transferFunds callers exempt | full exclusion sweep | — | — |
| D6 Config/wiring | — | — | — | — | — | — | `@ConditionalOnProperty` (`:27`), keys D7, fail-fast (D7) | — |
| D7 Build+tests | headers/spotless (`build.gradle:199`), license (`:225`), spotbugs (`:125`); not exempt (D16) | existing savings write test | existing savings write test | existing loan write test | — | — | — | mapper unit test |
| D8 Verification | V1 | V2 | V3 | V4 | V5 | V6,V9,V10 | V7 | V8 |

## Appendix · False-block risk table (reverse enumeration, every guarded method)

| Caller (FQN) | Entry type | Reaches guard? | Blocked / exempt | Evidence |
|---|---|---|---|---|
| `DepositSavingsAccountCommandHandler.processCommand` | HTTP/batch command | yes | **blocked** | `calledBy deposit`, src `:281` |
| `…JpaRepositoryImpl.gsimDeposit` | bulk/GSIM alias | yes | **exempt (D6 carrier)** | `calledBy deposit` |
| `WithdrawSavingsAccountCommandHandler.processCommand` | HTTP command | yes | **blocked** | `calledBy withdrawal` `:354` |
| `ForceWithdrawalSavingsAccountCommandHandler.processCommand` | HTTP command | yes | **blocked (D2)** | `calledBy forceWithdrawal` `:419` |
| `CreateAccountTransferCommandHandler.processCommand` | HTTP command | yes | **blocked (D5, source owner)** | `calledBy create` `:102` |
| `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment` | service (repayment) | yes | **blocked (D4)** | `calledBy :1121` |
| `LoanChargeWritePlatformServiceImpl.loanChargeRefund` | service (charge refund) | yes | **exempt (D4)** | `calledBy :1121` |
| `ExecuteStandingInstructionsTasklet.transferAmount` | COB tasklet | reaches `transferFunds` only | **exempt (D3)** | `calledBy transferFunds` |
| `TransferFeeChargeForLoansTasklet.transferFeeCharge` | COB tasklet | `transferFunds` only | **exempt** | `calledBy transferFunds` |
| `GuarantorDomainServiceImpl.transferAmount` | internal service | `transferFunds` only | **exempt** | `calledBy transferFunds` |
| `LoanChargeWritePlatformServiceImpl.payLoanCharge` | internal | `transferFunds` only | **exempt** | `calledBy transferFunds` |
| `LoanWritePlatformServiceJpaRepositoryImpl.bulkLoanDisbursal / disburseLoan / disburseLoanToSavings` | batch/system | `transferFunds` only | **exempt** | `calledBy transferFunds` |
| `DepositAccountDomainServiceJpa.handleFDAccountClosure/Maturity/PreMatureClosure` | system FD | `transferFunds` only | **exempt** | `calledBy transferFunds` |

> Guard is on the customer command methods (`deposit`/`withdrawal`/`forceWithdrawal`/`makeLoanRepayment`/`create`), so the 15 `transferFunds` system callers are structurally bypassed (no false block).

## Appendix · Bypass enumeration completeness (D5/CK-16)

- `link calledBy` (recursive entry) **plus** source cross-check on the guarded method names. `transferFunds` returned 15 callers; all are non-customer (tasklets/batch/system) and are exempt by placement (guard on `create`). `deposit` has one HTTP entry + one GSIM alias. No customer-initiated caller was found missing from the blocked set; no system caller is blocked.

## Appendix · D# implemented per change point

| CP | Implements |
|---|---|
| CP-01 | D1, D9, D10, D13, D17 |
| CP-02 | D2, D11, D12, D13, D15 |
| CP-03 | D2, D11, D12 |
| CP-04 | D4, D11, D12 |
| CP-05 | D5, D11, D12 |
| CP-06 | D3, D6, D13, D14 |
| CP-07 | D7, D12 |
| CP-08 | D8 |

## Appendix · Self-check record (R7)

- **(i) Content:** `evidence-pack.json` `gaps` lists only `D8` (verification plan is derived, not a snapshot query) — resolved here by §7 V1–V11; CK-01…CK-16 all filled. Red-team: "which key-point category did I not look for?" → D8 has no raw AOS query; covered by §7.
- **(ii) Form:** every change point carries an AOS id/command + `file:line` re-verified on clean worktree `7b896ad631`.
- **(iii) Decisions:** every CP names its `D#` (above); no CP contradicts a binding decision.
