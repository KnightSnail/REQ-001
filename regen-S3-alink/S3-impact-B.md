# AmazingBank Fineract Impact Analysis Report — REQ-001 (Customer Credential Expiry Interception)

> **Worker variant: B (without-AOS / pure-AI baseline).** This is a REGENERATION run against the CLEAN baseline. No `aos` command was executed at any point; this report is derived entirely from static `rg`/`grep`/source reads and `git rev-parse`/`git status` inspection of the two clean worktrees. No signed-off artifact was modified.

## Metadata

| Item | Value |
|------|-------|
| Analysis date | 2026-12-16 |
| Target repos (located by path) | `fineract` (core platform) + `abnk-system` (customer gateway) |
| Project root (path) | `/home/user1/workspace` (clean worktrees: `/tmp/fineract-clean`, `/tmp/abnk-clean`) |
| AOS switch (use-aos) | **off** |
| AOS snapshot | **not used** |
| Change point | REQ-001 CP-01…CP-08: credential-expiry evaluator + read projection + port/SPI; savings deposit guard; savings withdrawal + force-withdrawal guard; loan repayment guard; customer account-transfer guard; preserve non-customer/system/interest/charge/back-office behaviour; config switch; dedicated 403 error contract |
| Analysis method | Static text search (`rg`/`grep`) + source reads; reverse caller enumeration of guarded methods is grep-bounded (see §Precision limits) |
| Worker variant | **B (without-AOS, pure AI)** |
| Code version — fineract | `7b896ad631c1b6d11530cf145b2cbcaa2d709dc0` (branch `abnk/custom`; `git status --short` = clean) |
| Code version — abnk-system | `ad5f828f14b65f0c578b833c116355899df7efda` (`/tmp/abnk-clean`; clean) |

> **Declaration (use-aos=off).** This report is based on static text search, **not** ontology-verified, and may miss dynamic dispatch, reflection, interface-based/proxy invocation, JSON/YAML route wiring, and runtime Spring bean wiring. Every conclusion below cites an `rg` pattern or a `file:line` snippet. No ontology ids appear anywhere in this document.

### Precision limits (declared up front)

1. **Reverse caller enumeration is grep-bounded.** Callers reached only through reflection, `ServiceLoader`, JAX-RS provider auto-discovery, Spring `@Bean`/`ObjectProvider` lookup, Spring Batch readers, or MyBatis/JDBC dynamic SQL are not reliably found by text search and may be missing from §4 / the false-block table.
2. **Command dispatch is runtime-keyed.** `NewCommandSourceHandler` implementations are selected by the `@CommandType(entity=…, action=…)` annotation at runtime; a command can reach a guarded method through a handler whose class name does not contain the guarded method name. I enumerated handlers by grepping the `@CommandType` value, not by call graph.
3. **Gateway routing is config-driven.** SCG/`application.yml` route forwarding and filters can send a request to a Fineract endpoint without any Java call edge; I read the Java controllers/filters only.
4. **Interface-dispatched internal calls.** Savings/loan/transfer services are injected as interfaces; a call site typed as the interface may resolve to a different bean than the JPA impl read here (`@ConditionalOnMissingBean` overrides). I assumed the shipped `…JpaRepositoryImpl`/`…ServiceImpl` bean.

---

## 1. Change Scope & Functional Impact Analysis

Scope is frozen to CP-01…CP-08 and the explicit exclusions. The requirement blocks a customer whose **ACTIVE** identity document has `expiryDate` strictly before the **business date** from initiating new monetary transactions on four mandatory flows, while never touching valid-document customers or non-customer/system/interest/charge/back-office postings.

| Change scope | Affected functional modules | Evidence grade | Evidence |
|---|---|---|---|
| **CP-01** Deterministic expiry evaluator (BLOCKED iff ∃ ACTIVE identifier with non-null `expiryDate < businessDate`; `==` valid; null never expires) | `fineract-core` client/KYC identity domain (`org.apache.fineract.portfolio.client.domain`) + a new SPI in a module `fineract-provider` already depends on | [code-confirmed] | `ClientIdentifier` fields: `status` (Integer) `ClientIdentifier.java:53-54`, `expiryDate` LocalDate `:62-63`, `active` `:65-66`; status enum ACTIVE=200 `ClientIdentifierStatus.java:27-42`; business date `DateUtils.getBusinessLocalDate()` → `ThreadLocalContextUtil.getBusinessDate()` `DateUtils.java:238-240`; business-date thread-local `ThreadLocalContextUtil.java:39,77-95` |
| **CP-01** Read-only projection (no entity widening, no `document_key` exposure) | `ClientIdentifierRepository` has **no** query methods; entity exposes only `documentKey()`/`documentTypeId()` — **no getters for `status`/`expiryDate`/`active`** | [code-confirmed] | `ClientIdentifierRepository.java:24-26` ("no behaviour", only `JpaRepository`/`JpaSpecificationExecutor`); entity public accessors `documentKey()` `ClientIdentifier.java:149-151`, `documentTypeId()` `:153-155` — absence of `status()`/`expiryDate()` getters is the precise gap driving CK-02/D10 |
| **CP-01** Port/SPI placement without dependency inversion | `fineract-provider` already depends on `:fineract-core` and on `:custom:abnk:localization:starter`; `:fineract-core` depends on neither provider nor custom | [code-confirmed] | `fineract-provider/dependencies.gradle:27` `implementation(project(path: ':fineract-core'))`; `:48` `implementation(project(path: ':custom:abnk:localization:starter'))`; no `project(':fineract-provider'`/`project(':custom` in `fineract-core`/`fineract-savings`/`fineract-loan` deps (rg empty). Starter→identity: `custom/abnk/localization/starter/dependencies.gradle:24` |
| **CP-02** Savings deposit guard | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit` | [code-confirmed] | method `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:281`; account assembled `:291`; existing `checkClientOrGroupActive(account)` `:295`; first write `createAndPersistPaymentDetail` `:307`; posting `handleDeposit` `:310`; save `:313` |
| **CP-03** Savings withdrawal + force-withdrawal (+ FD funding) guard | `…JpaRepositoryImpl.withdrawal` / `forceWithdrawal`; gateway FD-funding orchestration | [code-confirmed] | `withdrawal` `:354` (assemble `:372`, `checkClientOrGroupActive` `:377`, first write `:368`, `handleWithdrawal` `:388`, save `:391`); `forceWithdrawal` `:419` (assemble `:437`, `checkClientOrGroupActive` `:442`, first write `:433`, save `:457`); guard precedent `checkClientOrGroupActive` `:997-1010`; gateway FD funding posts `command=withdrawal` `SavingsController.java:142-143` |
| **CP-04** Loan repayment guard | `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment` / `makeLoanRepaymentWithChargeRefundChargeType` | [code-confirmed] | `makeLoanRepayment` `:982-987` (delegates with `chargeRefundChargeType=null` `:984`); `makeLoanRepaymentWithChargeRefundChargeType` `:1121-1160` (validate `:1124`, assemble `:1145`, first write `createAndPersistPaymentDetail` `:1146`, `makeRepayment` `:1151`) |
| **CP-05** Customer account-transfer guard (source owner; both legs unposted; loan→savings refund exempt) | `AccountTransfersWritePlatformServiceImpl.create` | [code-confirmed] | `create` `:102`; **`createAndPersistPaymentDetail` at `:120` precedes account assembly**; savings→savings source assemble `:132`, withdrawal `:137`; savings→loan source assemble `:159`, withdrawal `:164`; loan→savings refund branch `:185-198` (exempt) |
| **CP-06** Preserve valid/system/interest/charge/back-office | interest posting, charge posting, back-office channel, system transfers | [code-confirmed] | interest `SavingsAccountPostInterestServiceImpl.postInterest` `:46`; charge service `ChargeWritePlatformServiceJpaRepositoryImpl` `:60`; back-office separation `BoRouteFilter` (`/bo/api/**` requires internal token) `BoRouteFilter.java:49-73`; system transfers `transferFunds` `AccountTransfersWritePlatformServiceImpl.java:285` |
| **CP-07** Config switch `abnk.credential-expiry.*` (enabled default true; grace-days; document-types; fail-fast; disabled = zero lookup) | New `@ConfigurationProperties` class + `@ConditionalOnProperty`; precedent auto-config exists | [code-confirmed] | precedent `@ConditionalOnProperty("abnk.localization.enabled")` `AbnkLocalizationAutoConfiguration.java:27` + `@AutoConfiguration`/`@ComponentScan` `:23-25`; registration file `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`; `@ConfigurationProperties` precedent `FineractProperties.java` (found by rg) |
| **CP-08** Dedicated exception + dedicated mapper → HTTP 403, top-level `error.msg.client.credential.expired`, no PII leak | new exception + new `@Provider` mapper; response envelope `ApiGlobalErrorResponse` | [code-confirmed] | generic mapper `PlatformDomainRuleExceptionMapper.toResponse` `:47-53` (Status.FORBIDDEN); **hard-coded top-level code** `ApiGlobalErrorResponse.domainRuleViolation` `:134-140` → `create(SC_FORBIDDEN, "validation.msg.domain.rule.violation", …)`; top-level setter `create(...)` `:74-84`; mapper pattern template `BadCredentialsExceptionMapper.java:40-51` |

**ACs covered by this section:** AC-01.1–01.4 (CP-01), AC-02.1–02.2 (CP-02), AC-03.1–03.2 (CP-03), AC-04.1–04.2 (CP-04), AC-05.1–05.2 (CP-05), AC-06.1–06.5 (CP-06), AC-07.1–07.4 (CP-07), AC-08.1–08.4 (CP-08).

### Key architectural finding (channel reality)

The four mandatory flows are **not all exposed on the customer gateway**:

- Customer gateway exposes **savings withdrawal only indirectly** (fixed-deposit funding) `SavingsController.java:135-143` and **account transfer** `TransferController.java:48-66` → `TransferService.transfer`.
- **`TransferService` does not call Fineract `/transfers` (`AccountTransfersWritePlatformServiceImpl.create`)**; it orchestrates a **`command=withdrawal` then `command=deposit`** against `/savingsaccounts/{id}/transactions` `TransferService.java:146,157,210-221`. Therefore the customer-channel transfer is actually intercepted by **CP-02/CP-03**, not CP-05.
- **Savings deposit and loan repayment have no customer-gateway route** in this baseline (gateway has only FD creation `SavingsController.java:48` and loan application `LoanController.java:100`). They are reached via the Fineract `/savingsaccounts/{id}/transactions?command=deposit` and `/loans/{id}/transactions?command=repayment` APIs (back-office/internal or future customer clients).
- CP-05 (`AccountTransfersWritePlatformServiceImpl.create`) is reached by the native `/transfers` API via `CreateAccountTransferCommandHandler`.

This means the guard must live at the **Fineract service layer** (as CP-02…CP-05 state) to cover every channel uniformly; the gateway is a thin pass-through that must not lose the error code (see §3).

---

## 2. Data-Line Adjustment Impact Analysis

### 2.1 DB dark lines (mandatory, separate table)

| Affected table | Column/PK change | Related Mapper | Related entity | Evidence grade | Evidence |
|---|---|---|---|---|---|
| `m_client_identifier` | **none (read-only).** Columns `status`, `expiry_date`, `issuance_date`, `active` are **read**, not altered. No schema change. | MyBatis mapper: **none** (repo has no `*Mapper.xml`) | `ClientIdentifier` (`@Table("m_client_identifier")`) | [code-confirmed] | entity mapping `ClientIdentifier.java:36-66`; columns `status` `:53-54`, `issuance_date` `:59-60`, `expiry_date` `:62-63`, `active` `:65-66`; unique constraints `:37-39`; S2 confirms JPA-only persistence (S2 §5 "Mapper = 0 note") |
| `m_payment_detail` | **none on the happy path.** Note: `paymentDetailWritePlatformService.createAndPersistPaymentDetail` **writes a payment-detail row before the guard anchor** in `deposit`/`withdrawal`/`forceWithdrawal`/`create`/`makeLoanRepaymentWithChargeRefundChargeType`. On a blocked request this row may be persisted unless the guard is moved above it (§6 O-1 / D15). | none | `PaymentDetail` | [code-confirmed] | first-write lines `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:307,368,433`; `AccountTransfersWritePlatformServiceImpl.java:120`; `LoanWritePlatformServiceJpaRepositoryImpl.java:1146` |
| `m_savings_account_transaction`, `m_savings_account` | **none (no write on block).** Guard must sit before `handleDeposit`/`handleWithdrawal` and `savingsAccountTransactionRepository.save`. | none | `SavingsAccountTransaction` | [code-confirmed] | posting/save lines `:310-313`, `:388-391`, `:454-457` |
| `m_loan_transaction`, `m_loan` | **none (no write on block).** Guard before `loanAccountDomainService.makeRepayment`. | none | `LoanTransaction` | [code-confirmed] | `makeRepayment` call `LoanWritePlatformServiceJpaRepositoryImpl.java:1151` |
| `m_account_transfer`, `m_account_transfer_transaction` | **none (no write on block).** Both savings debit and credit must be skipped (guard before `handleWithdrawal`/`handleDeposit` and before `saveAndFlush`). | none | `AccountTransferDetails` | [code-confirmed] | `handleWithdrawal` `AccountTransfersWritePlatformServiceImpl.java:137,164`; `handleDeposit` `:143,198`; `accountTransferDetailRepository.saveAndFlush` `:151,173,201` |
| `m_command_processing` / command-audit | **allowed** — a rejection may still write the command-audit row (D15). No business row. | none | command audit | [open] | pipeline not read line-by-line in this pass; idempotency/audit boundary flagged in §6/CK-14 |

> The S2 open item about `m_client_identifier` `Table.columns` being stale in the ontology is irrelevant here: this is a pure-AI pass and the read is confirmed directly from the JPA entity (`expiry_date`/`status`/`active` all mapped).

### 2.2 Data sync impact

**None.** No new table, no column, no trigger, no event schema. The evaluator is a read-only projection over existing rows; nothing is emitted to ETL/reporting. There is no external-asset-owner / business-event schema change attributable to CP-01…CP-08. (Business events fired by `SavingsAccountDomainServiceJpa`/loan domain on *allowed* postings are unchanged.)

### 2.3 Data migration impact

**None.** No backfill, no data correction, no Liquibase changeset. Expiry/status data already exists on `m_client_identifier` (populated by the existing identifier write path `ClientIdentifier.fromJson`/`update` `ClientIdentifier.java:68-147`). Existing rows with `expiry_date IS NULL` are treated as never-expiring (AC-01.2), so no migration is needed.

---

## 3. Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis | Evidence |
|---|---|---|---|---|---|
| `POST /savingsaccounts/{id}/transactions?command=deposit` | savings deposit | modify | customer client / back office | On block: HTTP **403** with top-level `error.msg.client.credential.expired`; no savings txn row; balance unchanged | dispatch `SavingsAccountTransactionsApiResource.java:294`; guard `…JpaRepositoryImpl.java:281` |
| `POST /savingsaccounts/{id}/transactions?command=withdrawal` | savings withdrawal | modify | customer / back office | Same 403 contract on block | dispatch `SavingsAccountTransactionsApiResource.java:298`; guard `…JpaRepositoryImpl.java:354` |
| `POST /savingsaccounts/{id}/transactions?command=force-withdrawal` | force withdrawal | modify | back office / customer | Same 403 contract on block (D2 mandates block) | dispatch `SavingsAccountTransactionsApiResource.java:299`; guard `…JpaRepositoryImpl.java:419` |
| `POST /loans/{id}/transactions?command=repayment` | loan repayment | modify | customer / back office | On block: 403 + top-level code; no loan txn; schedule/outstanding unchanged | dispatch `LoanTransactionsApiResource.java:578-579`; guard `LoanWritePlatformServiceJpaRepositoryImpl.java:1121` |
| `POST /transfers` (native account transfer) | account transfer create | modify | customer / other channels | On block: 403; neither debit nor credit leg posts (guard before both `handleWithdrawal` and `handleDeposit`) | `CreateAccountTransferCommandHandler`; `AccountTransfersWritePlatformServiceImpl.java:102` |
| `POST /abnk/api/v1/accounts/{id}/transfer` (gateway) | customer transfer orchestration | **contract change (downstream)** | customer mobile/web | Gateway issues `withdrawal`+`deposit` savings transactions; a Fineract 403 currently maps to **HTTP 400** generic `ApiError` via `downstreamMessage` (**loses** top-level code) | `TransferController.java:48-66`; `TransferService.java:146-155`; `LoanController.downstreamMessage` `:252-262` |
| `POST /abnk/api/v1/savings` (gateway FD funding) | fixed-deposit funding withdrawal | **contract change (downstream)** | customer mobile/web | Withdrawal failure path throws `IllegalStateException` → `CustomerChannelAdvice` maps to **HTTP 502** `ApiError`; a credential-block 403 would surface as 502, **not** 4xx/top-level code | `SavingsController.java:142-146`; `CustomerChannelAdvice.java:16-20` |
| `GET /abnk/api/v1/me/identity` (gateway, read-only) | identity status projection | **no change (reuse semantics)** | customer mobile/web | Existing pure-read `deriveStatus` already uses `expiry.isBefore(businessDate)` (same predicate as CP-01); useful as consistency oracle for AC-01 boundary, not a change target | `IdentityController.java:88-100`; business date `:67-86` |
| `ApiGlobalErrorResponse` envelope | error contract | modify (additive) | all API clients | New dedicated mapper must set the **top-level** `userMessageGlobalisationCode`; the legacy `domainRuleViolation` path hard-codes `validation.msg.domain.rule.violation` | `ApiGlobalErrorResponse.java:74-84,134-140`; `PlatformDomainRuleExceptionMapper.java:47-53` |

> **Contract-change flag:** CP-08 is a **new** stable error code (`error.msg.client.credential.expired`) at the Fineract API. The two gateway endpoints above currently **re-shape** Fineract errors (400/502) and would violate AC-08.1/AC-08.4 at the customer surface unless the gateway is updated to propagate a stable 4xx + code (or map the Fineract code explicitly). This must be frozen in `/api-design` before S4. See §6 O-2.

---

## 4. Call-Chain Evidence Table (static)

> Reverse enumeration is grep-bounded (see Precision limits). "Reach" = the caller invokes the guarded method (directly or via the command bus) as far as text search shows.

### 4.1 Savings deposit — `SavingsAccountWritePlatformService.deposit` (`…JpaRepositoryImpl.java:281`)

| Direction | Level | Object (FQN) | Description | Evidence grade | Evidence |
|---|---|---|---|---|---|
| Upstream | entry | `SavingsAccountTransactionsApiResource` (command=`deposit`) | HTTP resource builds `savingsAccountDeposit` command | [code-confirmed] | `SavingsAccountTransactionsApiResource.java:294` |
| Upstream | 1 | `DepositSavingsAccountCommandHandler` | command handler → `writePlatformService.deposit` | [code-confirmed] | `DepositSavingsAccountCommandHandler.java:40` |
| Upstream | 1 | `…JpaRepositoryImpl.gsimDeposit` (self-invoke loop) | group savings individual monitoring; calls `deposit` per child | [code-confirmed] | `…JpaRepositoryImpl.java:268-274` |
| Upstream | import | `SavingsTransactionImportHandler` | bulk-import builds `savingsAccountDeposit` wrapper → command bus | [code-confirmed] | `SavingsTransactionImportHandler.java:143-146` |
| Upstream | gateway | `TransferService.postTransaction(...,"deposit")` | customer transfer credit leg via `command=deposit` | [code-confirmed] | `TransferService.java:157,210-221` |
| Downstream | 1 | `savingsAccountDomainService.handleDeposit` + `savingsAccountTransactionRepository.save` | posting/save (must not happen on block) | [code-confirmed] | `…JpaRepositoryImpl.java:310-313` |

### 4.2 Savings withdrawal — `…JpaRepositoryImpl.withdrawal` (`:354`) and `forceWithdrawal` (`:419`)

| Direction | Level | Object (FQN) | Description | Evidence grade | Evidence |
|---|---|---|---|---|---|
| Upstream | entry | `SavingsAccountTransactionsApiResource` (command=`withdrawal`/`force-withdrawal`) | builds command | [code-confirmed] | `SavingsAccountTransactionsApiResource.java:298-299` |
| Upstream | 1 | `WithdrawSavingsAccountCommandHandler` | → `withdrawal` | [code-confirmed] | `WithdrawSavingsAccountCommandHandler.java:40` |
| Upstream | 1 | `ForceWithdrawalSavingsAccountCommandHandler` | → `forceWithdrawal` | [code-confirmed] | `ForceWithdrawalSavingsAccountCommandHandler.java:40` |
| Upstream | import | `SavingsTransactionImportHandler` | bulk import `savingsAccountWithdrawal` wrapper | [code-confirmed] | `SavingsTransactionImportHandler.java:137-140` |
| Upstream | gateway | `SavingsController.withdrawFromSource` (FD funding) | `command=withdrawal` on source savings | [code-confirmed] | `SavingsController.java:135-143` |
| Upstream | gateway | `TransferService.postTransaction(...,"withdrawal")` | customer transfer debit leg | [code-confirmed] | `TransferService.java:146,210-221` |
| Downstream | 1 | `savingsAccountDomainService.handleWithdrawal` + `save` | posting/save | [code-confirmed] | `…JpaRepositoryImpl.java:388-391`, `:454-457` |

### 4.3 Loan repayment — `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment` (`:982`) → `makeLoanRepaymentWithChargeRefundChargeType` (`:1121`)

| Direction | Level | Object (FQN) | Description | Evidence grade | Evidence |
|---|---|---|---|---|---|
| Upstream | entry | `LoanTransactionsApiResource` (command=`repayment`) | builds `loanRepaymentTransaction` | [code-confirmed] | `LoanTransactionsApiResource.java:578-579` |
| Upstream | 1 | `LoanRepaymentCommandHandler` (`@CommandType(LOAN,REPAYMENT)`) | `isRecoveryRepayment=false`, `REPAYMENT` | [code-confirmed] | `LoanRepaymentCommandHandler.java:36,46-48` |
| Upstream | 1 | `LoanRecoveryPaymentCommandHandler` (`LOAN,RECOVERYPAYMENT`) | `isRecoveryRepayment=true` | [code-confirmed] | `LoanRecoveryPaymentCommandHandler.java:32-40` |
| Upstream | 1 | `LoanDownPaymentCommandHandler` (`LOAN,DOWNPAYMENT`) | type `DOWN_PAYMENT` | [code-confirmed] | `LoanDownPaymentCommandHandler.java:35,44-46` |
| Upstream | 1 | `LoanGoodwillCreditCommandHandler` (`LOAN,GOODWILLCREDIT`) | type `GOODWILL_CREDIT` | [code-confirmed] | `LoanGoodwillCreditCommandHandler.java:36,46-48` |
| Upstream | 1 | `LoanChargeWritePlatformServiceImpl` | calls `makeLoanRepaymentWithChargeRefundChargeType(..., chargeRefundChargeType="F"/"P")` | [code-confirmed] | `LoanChargeWritePlatformServiceImpl.java:332-340` |
| Upstream | import | `LoanRepaymentImportHandler` | bulk-import `repayLoan` wrapper → command bus | [code-confirmed] | `LoanRepaymentImportHandler.java:128-132` |
| Upstream | internal | `makeLoanRepayment` | delegates to `makeLoanRepaymentWithChargeRefundChargeType(..., null)` | [code-confirmed] | `LoanWritePlatformServiceJpaRepositoryImpl.java:982-987` |
| Downstream | 1 | `loanAccountDomainService.makeRepayment` | posting (must not happen on block) | [code-confirmed] | `LoanWritePlatformServiceJpaRepositoryImpl.java:1151` |

### 4.4 Account transfer — `AccountTransfersWritePlatformServiceImpl.create` (`:102`)

| Direction | Level | Object (FQN) | Description | Evidence grade | Evidence |
|---|---|---|---|---|---|
| Upstream | 1 | `CreateAccountTransferCommandHandler` (`@CommandType(ACCOUNTTRANSFER,…)`) | native `/transfers` → `writePlatformService.create` | [code-confirmed] | `CreateAccountTransferCommandHandler.java:35` (field typed `AccountTransfersWritePlatformService`) |
| Upstream | note | gateway `TransferService` | **does not call `create`**; uses savings withdrawal+deposit | [code-confirmed] | `TransferService.java:146-157` |
| Downstream | 1 | `handleWithdrawal` / `handleDeposit` (savings domain service) | both legs; must be skipped on block | [code-confirmed] | `AccountTransfersWritePlatformServiceImpl.java:137,143,164,198` |
| Downstream | 1 | `accountTransferDetailRepository.saveAndFlush` | transfer persistence | [code-confirmed] | `:151,173,201` |

### 4.5 Related but NOT guarded — `transferFunds` (`:285`) and `refundByTransfer` (`:~575`)

| Direction | Level | Object (FQN) | Description | Evidence grade | Evidence |
|---|---|---|---|---|---|
| Caller (system) | 1 | `TransferInterestToSavingsTasklet` (COB) | calls `transferFunds` | [code-confirmed] | `TransferInterestToSavingsTasklet.java:50` |
| Caller (system) | 1 | `DepositAccountDomainServiceJpa` (FD/RD maturity/interest/disbursement) | 5 `transferFunds` call sites | [code-confirmed] | `DepositAccountDomainServiceJpa.java:227,304,389,477,533` |
| Caller (system) | 1 | `DepositAccountWritePlatformServiceJpaRepositoryImpl` (FD/RD funding) | 2 `transferFunds` sites | [code-confirmed] | `DepositAccountWritePlatformServiceJpaRepositoryImpl.java:177,281` |
| Caller (system) | 1 | `ExecuteStandingInstructionsTasklet` (standing instructions) | scheduler path | [code-confirmed] | `ExecuteStandingInstructionsTasklet.java`; config `ExecuteStandingInstructionsConfig.java:50` |
| Caller (refund) | 1 | `RefundByTransferCommandHandler` (`ACCOUNTTRANSFER,REFUNDBYTRANSFER`) | calls `refundByTransfer`, a distinct method from `create` | [code-confirmed] | `RefundByTransferCommandHandler.java:35-40`; `AccountTransfersWritePlatformServiceImpl.java:574-575` |

> **Important:** `transferFunds` and `refundByTransfer` are **outside** CP-05's guard target (`create`). System FD/RD/interest/standing-instruction paths and the loan→savings refund path therefore do **not** traverse the guarded method — a clean exemption mechanism (D3/D5) rather than a runtime bypass. They call `handleWithdrawal`/`handleDeposit`/`makeRefund` on the **domain** services directly, not the guarded write-platform methods.

---

## 5. Changed-File Impact List (for review before changes — candidate, pre-S4)

| File | Change type | Impact reason | Evidence |
|---|---|---|---|
| `fineract-core/.../portfolio/client/domain/ClientIdentifierRepository.java` | modify | Add read-only `@Query`/projection selecting `identifierId`, `status`, `expiryDate` (D10/D17; alias `identifierId`, not `id`) | `ClientIdentifierRepository.java:24-26` (no queries today) |
| `fineract-core/.../portfolio/client/domain/ClientIdentifierStatus.java` | read-only | Active-status constant is `200` (`ACTIVE`) | `ClientIdentifierStatus.java:27-42` |
| **new** SPI/port (in `fineract-core`, e.g. `…/portfolio/client/service/ClientCredentialExpiryPort.java`) | new | Port callable by `fineract-provider` without dependency inversion | provider→core `fineract-provider/dependencies.gradle:27`; core↛provider/custom (rg empty) |
| **new** evaluator + `@ConfigurationProperties` (impl in `custom/abnk/localization/identity`) | new | Evaluator impl behind port; config surface CP-07 | empty module `custom/abnk/localization/identity/dependencies.gradle` (must be filled); precedent `AbnkLocalizationAutoConfiguration.java:23-27` |
| **new** `ClientCredentialExpiredException` (dedicated) | new | Exception carrying the new code | precedent exceptions package `fineract-core/.../exception`; D8 |
| **new** `ClientCredentialExpiredExceptionMapper` (`@Provider`) | new | Set **top-level** `error.msg.client.credential.expired`, HTTP 403, customer-safe message | pattern `BadCredentialsExceptionMapper.java:40-51`; legacy hard-coded code `ApiGlobalErrorResponse.java:134-140` |
| `fineract-provider/.../savings/service/SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | modify | Guard in `deposit` (`:281`), `withdrawal` (`:354`), `forceWithdrawal` (`:419`) after assembly / before posting | anchor `checkClientOrGroupActive` `:295,377,442`; first write `:307,368,433` |
| `fineract-provider/.../loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java` | modify | Guard in `makeLoanRepaymentWithChargeRefundChargeType` (`:1121`) with D4 predicate | assemble `:1145`; first write `:1146`; post `:1151` |
| `fineract-provider/.../account/service/AccountTransfersWritePlatformServiceImpl.java` | modify | Guard in `create` (`:102`) on source owner, before either leg | paymentDetail `:120`; source assemble `:132,159`; legs `:137,143,164,198` |
| **new** command-origin carrier + set/clear in import entry points (D6) | new | Bulk import routes through command bus to guarded methods | `SavingsTransactionImportHandler.java:137-146`; `LoanRepaymentImportHandler.java:128-132` |
| `abnk-system` `TransferService.java` | modify | Preserve/propagate stable 4xx + `error.msg.client.credential.expired` instead of generic 400 | `TransferService.java:148-155` |
| `abnk-system` `SavingsController.java` / `CustomerChannelAdvice.java` | modify | FD-funding block must not surface as 502 | `SavingsController.java:142-146`; `CustomerChannelAdvice.java:16-20` |
| `fineract-provider/src/main/resources/application.properties` (+ doc) | modify/new | Ship safe defaults `abnk.credential-expiry.enabled=true`, `grace-days=0`, `document-types=` | CP-07/D7; `@ConfigurationProperties` precedent `FineractProperties.java` |

> No file in this list is written by this S3 pass; it is the impact set for S4/S5 review.

---

## 6. Open-Item List and Clarification Questions

| # | Open item | Existing evidence | Candidate answers | Impact triad (object/degree/scope) | Clarification question |
|---|---|---|---|---|---|
| O-1 | **PaymentDetail row precedes the guard anchor** in all five guarded flows (`createAndPersistPaymentDetail` runs before account/loan assembly+guard). Strict D11 "before first business write" is violated if `m_payment_detail` counts as a business row; D15 permits only audit rows. | first-write lines `Savings…:307,368,433`; `AccountTransfers…:120`; `Loan…:1146` | (a) treat `m_payment_detail` as non-business metadata (D15 analogue) and leave order unchanged; (b) cleanup paymentDetail on rejection; (c) move guard above `createAndPersistPaymentDetail` (reorder → D11 caution) | object=`m_payment_detail`; degree=medium; scope=all 5 flows | Is a persisted `payment_detail` on a blocked request acceptable, or must the guard run before it? |
| O-2 | **Gateway re-shapes the 403** and loses the top-level code: transfer path maps Fineract 4xx→HTTP 400 generic `ApiError`; FD-funding path maps failure→HTTP 502 via `CustomerChannelAdvice`. AC-08.1/08.4 require a stable 4xx + code on the customer surface. | `TransferService.java:148-155`; `SavingsController.java:142-146`; `CustomerChannelAdvice.java:16-20` | (a) dedicated gateway handler passing through `error.msg.client.credential.expired` as 403/4xx; (b) map downstream block to a fixed gateway 403 code | object=gateway API contract; degree=high; scope=transfer + FD-funding endpoints | Must the gateway propagate the Fineract code verbatim, or define its own stable body shape? |
| O-3 | **Back-office operator postings on an expired customer (AC-06.4/D3)** reach the same Fineract service methods with the same basic-auth principal (`<fineract-user>:<credential>`). At the service layer there is **no channel signal** distinguishing customer from back-office. | gateway basic auth `FineractClient.java:37`; back-office separated only at gateway `BoRouteFilter.java:49-73` | (a) origin carrier (D6-style) set by the API channel; (b) explicit operator override command; (c) accept back-office also blocked (contradicts AC-06.4) | object=back-office exemption; degree=high; scope=all guarded flows | How is a back-office operator posting distinguished from a customer posting at the Fineract service layer so D3/AC-06.4 holds? |
| O-4 | **GSIM group-savings deposit** self-invokes `deposit` per child account. Child accounts may be client-owned or group-owned; a group parent has `clientId == null` (fail-open D13), but children may resolve a client. | `…JpaRepositoryImpl.java:268-274`; group id in result builder `:325-326` | (a) exempt GSIM via origin carrier; (b) rely on D13 null-client fail-open; (c) evaluate each child by its own client | object=GSIM deposit; degree=medium; scope=savings deposit | Should GSIM child deposits be evaluated per child client, or exempted as group/bulk? |
| O-5 | **Command dispatch is runtime-keyed** by `@CommandType`; a handler not found by name grep could reach a guarded method (async/batch command variant). Enumerated handlers may be incomplete. | `@CommandType` handlers `LoanRepaymentCommandHandler:36`, `:32/35/36`; `NewCommandSourceHandler` contract | Reconcile by enumerating all `@CommandType` handlers whose action maps to deposit/withdraw/repay/transfer | object=caller completeness; degree=medium; scope=all | (precision gap; no human answer if S6 enumeration matches) |
| O-6 | **`document-types` filter interaction with `ACTIVE`**: D1 blocks on any ACTIVE expired document; CP-07 adds `document-types` (default empty = all). If a configured subset excludes the expired document's type, the customer is allowed. Intended per D7, but the quantifier semantics must be specified. | D1 vs D7 wording in `clarifications.md`; `ClientIdentifierStatus.ACTIVE=200` `:27` | (a) type filter narrows the evaluated document set; (b) empty literally means all types | object=predicate scope; degree=low; scope=evaluator | Confirm `document-types` narrows the documents considered (an expired doc of an unlisted type does not block). |
| O-7 | **D17 JPQL alias**: read query must use `identifierId` not reserved `id`, proven by a query-creation test. No such test exists yet; repository has no queries. | `ClientIdentifierRepository.java:24-26`; D17 | Add a Spring-Data query-creation test that instantiates the repository context | object=repository query; degree=low; scope=CP-01 | (already bound by D17; recorded as implementation obligation) |

---

## 7. Recommended Verification List (for S6 regression-gate coverage)

| # | Verification point | Related impact item | Suggested case |
|---|---|---|---|
| 1 | AC-01.1 expired (`expiryDate < businessDate`) → BLOCKED | CP-01 / D1 | unit: evaluator with fixed business date, one ACTIVE expired doc |
| 2 | AC-01.2 all-null/valid → ALLOWED | CP-01 / D1 | unit: null expiry, future expiry, no documents |
| 3 | AC-01.3 `expiryDate == businessDate` → ALLOWED | CP-01 / D1 | unit boundary: equal dates |
| 4 | AC-01.4 deterministic/side-effect free, uses business date not `LocalDate.now()` | CP-01 / D1, D10, D17 | unit: same input twice equal; assert no repository `save`/write; assert `DateUtils.getBusinessLocalDate()` |
| 5 | Mixed documents (one expired ACTIVE + one valid) → BLOCKED; inactive-only → ALLOWED | CP-01 / D1 | unit table |
| 6 | AC-02.1 deposit blocked (403, no txn, balance unchanged) | CP-02 / D2 | integration: expired client deposit → 403 + top-level `error.msg.client.credential.expired`; assert zero `m_savings_account_transaction` rows |
| 7 | AC-02.2 / AC-06.1 valid customer deposit succeeds identically | CP-02, CP-06 | integration happy path (existing `SavingsAccountTransactionTest` baseline) |
| 8 | AC-03.1 withdrawal + force-withdrawal + FD-funding blocked | CP-03 / D2 | integration: withdrawal, force-withdrawal, gateway FD funding each blocked |
| 9 | AC-03.2 valid withdrawal succeeds | CP-03 | integration happy path |
| 10 | AC-04.1 repayment blocked (no loan txn, schedule/outstanding unchanged) | CP-04 / D4 | integration: `command=repayment` on expired client → 403; recovery/chargeRefund/downPayment/goodwillCredit **not** blocked |
| 11 | AC-05.1 transfer blocked, both legs unposted (native `/transfers`); gateway transfer blocked via savings legs | CP-05 / D5 | integration: native transfer 403; gateway transfer 403 no debit/credit |
| 12 | AC-05/D5 loan→savings refund transfer exempt | CP-05 / D5 | integration: refundByTransfer / loan→savings not blocked |
| 13 | AC-06.2 interest posting on expired client succeeds | CP-06 / D3 | integration: `SavingsAccountPostInterestServiceImpl` path not intercepted |
| 14 | AC-06.3 charge posting on expired client succeeds | CP-06 / D3 | integration: charge path not intercepted |
| 15 | AC-06.4 back-office operator posting succeeds (or documented limitation) | CP-06 / D3, O-3 | integration: internal-channel posting not blocked |
| 16 | AC-06.5 savings+lending regression suites pass, zero new failures | CP-06 | run existing integration suites (CK-10) |
| 17 | AC-07.1 disabled → zero lookup, all four flows unblocked | CP-07 / D7, D12 | config test: `abnk.credential-expiry.enabled=false`, verify no identifier read |
| 18 | AC-07.2 enabled → all four blocked | CP-07 / D7 | integration default-on |
| 19 | AC-07.3 switch via config only; documented defaults | CP-07 / D7 | config/doc assertion |
| 20 | AC-07.4 flag independence / no collateral change | CP-07 / D7 | config test + regression |
| 21 | AC-08.1–08.4 403, stable top-level code, no PII/stack, same shape across four flows | CP-08 / D8 | API integration: assert `userMessageGlobalisationCode == error.msg.client.credential.expired`, no `documentKey`/expiry in body or logs; 4xx never 5xx |
| 22 | D9 no dependency inversion | CP-01 / D9 | build-script read: provider→core allowed, core↛provider/custom |
| 23 | D6 bulk-import exemption (import succeeds for expired customer while API blocked) | CP-02/03/04 / D6 | import test: `SavingsTransactionImportHandler` + `LoanRepaymentImportHandler` succeed for expired client; API blocked; origin cleared in `finally` |
| 24 | D13 group/GL `clientId==null` fail-open | CP-02..05 / D13 | integration: group-owned savings/loan not blocked |
| 25 | D15 audit row ok / no business rows / idempotency | CP-02..05 / D15 | replay test: retry with corrected doc key succeeds; audit row path asserted |
| 26 | D16 build gates (checkstyle/spotbugs/spotless/license) | all | `spotlessCheck`/`checkstyleMain`/`spotbugsMain` on changed modules |
| 27 | Gateway propagates stable 4xx code (O-2) | CP-08 | gateway `TransferControllerTest`/`SavingsController` block case |

---

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | S3 Worker B (pure-AI regeneration, `use-aos=off`) | Initial regeneration against CLEAN baseline `7b896ad631` / `ad5f828`; no human sign-off recorded by this worker. |
| | `<human reviewer>` | `<pending review before S4>` |

---

# Appendix A — CK-01…CK-16 Coverage (mode = source-only / use-aos=off)

> Per checklist rule 8: every row uses **source-only** evidence (exact `rg` pattern or `file:line` + snippet); no ontology id is cited. `N/A` rows carry a reason. No row is blank.

| ID | Verdict | Reason | Evidence (source-only) |
|---|---|---|---|
| **CK-01** Evaluator determinism & business-date | **PASS (design-confirmed)** | Date source is tenant business date, not wall clock; boundary is `isBefore`; null never expires; predicate is a pure read. Implementation not yet written, so "the evaluator" is a planned unit; the date source and boundary are confirmed from reusable primitives. | `DateUtils.getBusinessLocalDate()` → `ThreadLocalContextUtil.getBusinessDate()` `DateUtils.java:238-240`; boundary precedent `IdentityController.deriveStatus` uses `expiry.isBefore(businessDate)` and `expiry==null→VALID` `IdentityController.java:89-100`; helpers `DateUtils.isBeforeBusinessDate/isEqualBusinessDate` `:250-261`. No-side-effect proof is a planned unit test (§7 #4). |
| **CK-02** Repository read path / getters / projection / PII | **PASS** | Entity has **no** `status`/`expiryDate` getters → a read-only projection/`@Query` is required (matches D10); repository currently has none; active constant is `200`. | Entity fields `status` `ClientIdentifier.java:53-54`, `expiryDate` `:62-63`; only public accessors are `documentKey()` `:149-151`, `documentTypeId()` `:153-155` (no expiry/status getter → do **not** reuse `documentKey`); repository has no finders `ClientIdentifierRepository.java:24-26`; `ACTIVE=200` `ClientIdentifierStatus.java:27`; D10 forbids widening entity / reusing `document_key`-exposing read services. |
| **CK-03** Module dependency direction / SPI | **PASS** | Provider may depend on core (existing edge) and on custom starter (existing edge); core must not depend on provider/custom (no such edge). SPI belongs in `fineract-core`; impl in `custom/abnk/localization/identity` (reached via starter). | `fineract-provider/dependencies.gradle:27` (core), `:48` (custom starter); `custom/abnk/localization/starter/dependencies.gradle:24` (starter→identity); rg for `project(':fineract-provider'`/`project(':custom` in `fineract-core`/`fineract-savings`/`fineract-loan` deps → empty. Statement: provider→core (line 27); core must not→provider or custom (absence of edges). |
| **CK-04** Each write flow: interception point / predicate / anchors | **PASS** | Five flows anchored; guard insertion points and first-write lines verified in current checkout; shared-method siblings have discriminators (loan type/recovery/chargeRefund; savings force; transfer refund). | deposit `:281`/assemble `:291`/anchor after `checkClientOrGroupActive` `:295`/first write `:307`; withdrawal `:354`/`:372`/`:377`/`:368`; forceWithdrawal `:419`/`:437`/`:442`/`:433`; loan `:1121`/`:1145`/`:1146`/post `:1151` with predicate `type==REPAYMENT && !recovery && chargeRefund==null` (handlers `LoanRepaymentCommandHandler:46-48`, `LoanRecoveryPaymentCommandHandler:39-40`, `LoanDownPaymentCommandHandler:44-46`, `LoanGoodwillCreditCommandHandler:46-48`, `LoanChargeWritePlatformServiceImpl:332-340`); transfer `create` `:102`/source assemble `:132,159`/legs `:137,164`/refund branch `:185-198`. |
| **CK-05** Config surface & fail-fast | **PASS (design)** | `@ConfigurationProperties` precedent exists; `@ConditionalOnProperty` precedent exists; defaults must ship in properties; disabled = short-circuit before lookup (D12). | `@ConfigurationProperties` in `FineractProperties.java` (rg hit); `@ConditionalOnProperty("abnk.localization.enabled")` `AbnkLocalizationAutoConfiguration.java:27`; D7 keys `enabled=true`/`grace-days=0`/`document-types=` in `clarifications.md`. Fail-fast branch is an implementation obligation (§7 #19). |
| **CK-06** Auto-config registration & `@Bean` ripple | **PASS** | Registration file exists with the `@AutoConfiguration` pattern; no existing constructor/field addition to a `@Bean`-constructed service is needed (guards are inserted into autowired impls). | imports file `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (contains `…AbnkLocalizationAutoConfiguration`); `@AutoConfiguration`+`@ComponentScan` `AbnkLocalizationAutoConfiguration.java:23-25`; new module `dependencies.gradle` currently empty → must be filled (§5). |
| **CK-07** Bulk-import / system-origin bypass | **PASS (risk identified)** | Import handlers build the **same** command wrappers and route through `commandsSourceWritePlatformService.logCommandSource`, so they reach the guarded methods and **must** be exempt via an explicit origin carrier set/cleared in `finally` (D6). `transferFunds`/`refundByTransfer` system paths do **not** reach the guarded `create`. | Import reaches guard: `SavingsTransactionImportHandler.java:137-146` (withdrawal/deposit wrappers), `LoanRepaymentImportHandler.java:128-132` (repayLoan wrapper) → `logCommandSource`. System transfer paths bypass `create`: `TransferInterestToSavingsTasklet.java:50`, `DepositAccountDomainServiceJpa.java:227,304,389,477,533`, `DepositAccountWritePlatformServiceJpaRepositoryImpl.java:177,281`. Full caller list: §4 + Appendix C. |
| **CK-08** Dedicated exception + top-level mapper | **PASS** | Legacy generic mapper hard-codes top-level `validation.msg.domain.rule.violation`; a dedicated exception + registered `@Provider` mapper must set the top-level code. | `domainRuleViolation` → `create(SC_FORBIDDEN,"validation.msg.domain.rule.violation",…)` `ApiGlobalErrorResponse.java:134-140`; top-level carrier `create(...).setUserMessageGlobalisationCode(msgCode)` `:74-84`; mapper template `@Provider @Component` `BadCredentialsExceptionMapper.java:40-51`; AC-08 top-level code `error.msg.client.credential.expired`. |
| **CK-09** Documentation & externalized defaults | **PARTIAL** | No doc exists yet (pre-implementation); key names/defaults are bound by D7 and must be documented in S4/S5. | D7 keys `clarifications.md`; planned doc path (to be added under `fineract-doc` or repo docs); `@ConfigurationProperties` precedent `FineractProperties.java`. Reason for PARTIAL: documentation is a downstream deliverable, not yet authored. |
| **CK-10** Test coverage: existing gaps + AC mapping | **PASS (gaps stated)** | Existing unit tests for the two guarded impls do **not** cover deposit/withdrawal/repayment happy path or 403; no mapper-block test. Integration suites cover happy paths. AC→case table in §7. | `SavingsAccountWritePlatformServiceJpaRepositoryImplTest.java` tests: `validateTransactionsForTransfer_*`, `holdAmount_*`, `releaseAmount_*` (no deposit/withdrawal blocking); `LoanWritePlatformServiceJpaRepositoryImplTest.java` tests: `chargeOff_*`, `disburseLoan_*` (no repayment). Existing integration happy-path suites: `SavingsAccountTransactionTest`, `GroupSavingsIntegrationTest`, `ClientLoanIntegrationTest`, `LoanChargeOff*`. Gap: no credential-expiry/403 test (new tests needed, §7 #1–#21). |
| **CK-11** Build gates (Checkstyle/SpotBugs/Spotless/license) | **PASS** | Only `:custom:acme:` is exempt from Checkstyle and SpotBugs; `custom/abnk` is **not** exempt. License headers enforced by Spotless. New files owe license header + formatting + SpotBugs. | `if (project.path.startsWith(':custom:acme:')) enabled=false` Checkstyle `build.gradle:603`, SpotBugs `build.gradle:827`; `licenseHeader(licenseHeaders.java,…)` `build.gradle:568`; gates applied `build.gradle:462,464`. Obligation: all new/changed files need the ASF header and pass `spotlessCheck/checkstyleMain/spotbugsMain`. |
| **CK-12** Group/GL (`clientId==null`) fail-open | **PASS (design)** | Guard must skip when `clientId==null`/unresolvable (D13); existing `checkClientOrGroupActive` already handles `client`/`group` null-safety, a good anchor. Group/GL regression test is a planned case. | `checkClientOrGroupActive` null-safe client/group `…JpaRepositoryImpl.java:997-1010`; result builder `withClientId(account.clientId())/withGroupId(account.groupId())` `:318-321`; loan `withClientId(loan.getClientId())` `Loan…:1155-1160`; D13 `clarifications.md`. Group/GL test planned (§7 #24; existing `GroupSavingsIntegrationTest`). |
| **CK-13** Read-replica / isolation / visibility | **PASS** | No read-replica routing found; evaluator read executes in the same business transaction as the guarded write (guard called inside `@Transactional` service methods). A block occurs before any business write; absence of rows under default isolation. | `@Transactional` on guard methods `…JpaRepositoryImpl.java:279,352,418`; `Loan…:979,1120`; `AccountTransfers…:99,283`. Single datasource: no `@Qualifier`/replica routing observed in these classes (rg `readOnly`/`DataSource` returned no replica hint). Isolation statement: block precedes posting; no partial business rows (O-1 caveat on `payment_detail`). |
| **CK-14** Idempotency / retry / audit on error path | **PARTIAL** | Command pipeline writes a command-audit row and enforces idempotency (`IdempotentCommandExceptionMapper` exists); the guard's exact position relative to the idempotency-key check was not read line-by-line; D15 permits the audit row but forbids business rows. | mapper presence `IdempotentCommandExceptionMapper.java` (found); `@Transactional` boundaries at guarded methods (CK-13 lines); D15 in `clarifications.md`. Reason for PARTIAL: pipeline key-check ordering not traced in this pass (precision gap). |
| **CK-15** Out-of-scope flow list (explicit non-impacts) | **PASS** | Every S1 exclusion classified as "does not reach guard" or "reaches but exempt". See §1 channel finding and Appendix C. | Interest: `SavingsAccountPostInterestServiceImpl.postInterest:46` (separate service). Charge: `ChargeWritePlatformServiceJpaRepositoryImpl:60`. FD/RD postings: `DepositAccountWritePlatformServiceJpaRepositoryImpl` (separate service). System transfers: `transferFunds` callers (§4.5). Standing instructions: `ExecuteStandingInstructionsTasklet`. Back-office channel separated at gateway `BoRouteFilter.java:49-73`. Loan recovery/downPayment/goodwill/chargeRefund exempt by D4 predicate (§4.3). |
| **CK-16** Reverse enumeration of ALL callers (false-block table) | **PASS (grep-bounded)** | All guarded-method callers enumerated by `rg`, classified blocked/exempt; overloads resolved (`makeLoanRepayment`→`…WithChargeRefundChargeType`; `deposit`/`withdrawal` vs `gsim*`). See Appendix C. | rg over repo for `\.deposit\(`, `\.withdrawal\(`, `forceWithdrawal`, `makeLoanRepayment`, `makeLoanRepaymentWithChargeRefundChargeType`, `\.transferFunds\(`, `accountTransfersWritePlatformService\.create`; caller table Appendix C. Gap: dynamic `@CommandType` dispatch (O-5). |

**"Which known key-point category did I not even look for?"** — **CK-06 `@Bean` constructor ripple** was easy to overlook; on inspection no affected service is constructed via an explicit `@Bean`/manual `new` (guards are inserted into Spring-autowired JPA impls), so the ripple is N/A but was explicitly checked. **CK-14 idempotency-key ordering** was only partially traced (marked PARTIAL, not silently omitted).

---

# Appendix B — 8-Dimension (D1–D8) Coverage Summary (source-only)

> D1–D8 here are the **analysis dimensions** from `actions/impact-analysis.md`, distinct from the binding decisions D1–D18 in `clarifications.md` (mapped in Appendix D).

| Dimension | Coverage | Evidence source (source-only) |
|---|---|---|
| **D1** Call-chain interception points | Covered | §4.1–4.5; guard anchors `:281/:354/:419/:1121/:102`; first-write lines `:307/:368/:433/:1146/:120`; shared-method discriminators (Appendix C). |
| **D2** Data lines / FK / migrations | Covered | §2.1–2.3; `ClientIdentifier` table mapping `:36-66`; **no** schema/migration need; read-only projection; `m_payment_detail` pre-guard write flagged (O-1). |
| **D3** HTTP/interface + contract landing point | Covered | §3; error path exception→mapper→envelope→top-level code: `PlatformDomainRuleExceptionMapper:47-53` → `ApiGlobalErrorResponse.create:74-84` (hard-coded code `:134-140`); gateway re-shape risk O-2. |
| **D4** Module dependency / SPI placement | Covered | §1 CP-01 rows; `fineract-provider/dependencies.gradle:27,48`; starter→identity `:24`; core↛provider/custom (rg empty). |
| **D5** Bypass / exclusion entry points | Covered | CK-07/CK-15; import handlers (`SavingsTransactionImportHandler:137-146`, `LoanRepaymentImportHandler:128-132`); system `transferFunds` callers (§4.5); back-office `BoRouteFilter:49-73`. |
| **D6** Config / wiring / auto-config | Covered | CK-05/CK-06; `@ConditionalOnProperty` `AbnkLocalizationAutoConfiguration.java:27`; registration imports file; empty identity `dependencies.gradle` to fill. |
| **D7** Build gates + existing tests | Covered | CK-10/CK-11; gates `build.gradle:462,464,568,603,827`; existing tests enumerated (CK-10). |
| **D8** Verification plan | Covered | §7 table (27 points) maps every AC + key D# to a case and a level (unit/integration/config/import). |

---

# Appendix C — Source-Only False-Block Risk Table (caller → entry type → blocked/exempt → evidence)

> Covers every guarded write method. `rg` patterns used: `rg -n "\.deposit\(|\.withdrawal\(|forceWithdrawal|makeLoanRepayment|makeLoanRepaymentWithChargeRefundChargeType|\.transferFunds\(|accountTransfersWritePlatformService\.create" --glob '*.java'` over `/tmp/fineract-clean`, plus `@CommandType` handler enumeration (`rg -n '@CommandType'`). Reverse set is grep-bounded (O-5).

| # | Caller (FQN / handler) | Guarded method reached | Entry type | Verdict | Mechanism / decision | Evidence (`file:line`) |
|---|---|---|---|---|---|---|
| 1 | `DepositSavingsAccountCommandHandler` | `deposit` | HTTP + `/batch` + import (via command bus) | **BLOCKED** | D2 customer deposit | `DepositSavingsAccountCommandHandler.java:40` |
| 2 | `SavingsAccountTransactionsApiResource` (`command=deposit`) | `deposit` | HTTP resource | **BLOCKED** | dispatch to #1 | `SavingsAccountTransactionsApiResource.java:294` |
| 3 | `…JpaRepositoryImpl.gsimDeposit` (child loop) | `deposit` | internal/group (GSIM) | **EXEMPT (open O-4)** | group/GSIM; D13 fail-open if `clientId==null`; child ownership TBD | `…JpaRepositoryImpl.java:268-274` |
| 4 | `SavingsTransactionImportHandler` (deposit row) | `deposit` | bulk-import | **EXEMPT** | D6 origin carrier (must be added) | `SavingsTransactionImportHandler.java:143-146` |
| 5 | `TransferService.postTransaction(...,"deposit")` | `deposit` | gateway customer transfer (credit leg) | **BLOCKED** | D2/D5 customer transfer | `TransferService.java:157,210-221` |
| 6 | `WithdrawSavingsAccountCommandHandler` | `withdrawal` | HTTP + import (via command bus) | **BLOCKED** | D2 customer withdrawal | `WithdrawSavingsAccountCommandHandler.java:40` |
| 7 | `SavingsAccountTransactionsApiResource` (`command=withdrawal`) | `withdrawal` | HTTP resource | **BLOCKED** | dispatch to #6 | `SavingsAccountTransactionsApiResource.java:298` |
| 8 | `SavingsController.withdrawFromSource` (FD funding) | `withdrawal` | gateway customer (FD funding) | **BLOCKED** | D2/CP-03 FD funding withdrawal | `SavingsController.java:135-143` |
| 9 | `TransferService.postTransaction(...,"withdrawal")` | `withdrawal` | gateway customer transfer (debit leg) | **BLOCKED** | D2/D5 customer transfer | `TransferService.java:146,210-221` |
| 10 | `SavingsTransactionImportHandler` (withdrawal row) | `withdrawal` | bulk-import | **EXEMPT** | D6 origin carrier | `SavingsTransactionImportHandler.java:137-140` |
| 11 | `ForceWithdrawalSavingsAccountCommandHandler` | `forceWithdrawal` | HTTP (force) | **BLOCKED** | D2 force-withdrawal is customer intent | `ForceWithdrawalSavingsAccountCommandHandler.java:40` |
| 12 | `SavingsAccountTransactionsApiResource` (`command=force-withdrawal`) | `forceWithdrawal` | HTTP resource | **BLOCKED** | dispatch to #11 | `SavingsAccountTransactionsApiResource.java:299` |
| 13 | `LoanRepaymentCommandHandler` | `makeLoanRepayment(REPAYMENT,false)` | HTTP + `/batch` + import | **BLOCKED** | D4 REPAYMENT, not recovery, no chargeRefund | `LoanRepaymentCommandHandler.java:36,46-48` |
| 14 | `LoanRecoveryPaymentCommandHandler` | `makeLoanRepayment(REPAYMENT,true)` | HTTP (recovery) | **EXEMPT** | D4 `isRecoveryRepayment=true` | `LoanRecoveryPaymentCommandHandler.java:32-40` |
| 15 | `LoanDownPaymentCommandHandler` | `makeLoanRepayment(DOWN_PAYMENT,false)` | HTTP (down payment) | **EXEMPT** | D4 type ≠ REPAYMENT | `LoanDownPaymentCommandHandler.java:35,44-46` |
| 16 | `LoanGoodwillCreditCommandHandler` | `makeLoanRepayment(GOODWILL_CREDIT,false)` | HTTP (goodwill) | **EXEMPT** | D4 type ≠ REPAYMENT | `LoanGoodwillCreditCommandHandler.java:36,46-48` |
| 17 | `LoanChargeWritePlatformServiceImpl` | `makeLoanRepaymentWithChargeRefundChargeType(...,"F"/"P")` | internal/charge-refund | **EXEMPT** | D4 `chargeRefundType != null` | `LoanChargeWritePlatformServiceImpl.java:332-340` |
| 18 | `makeLoanRepayment` (delegate) | `makeLoanRepaymentWithChargeRefundChargeType(...,null)` | internal | **BLOCKED (when triggered by #13)** | carries REPAYMENT predicate | `LoanWritePlatformServiceJpaRepositoryImpl.java:982-987` |
| 19 | `LoanRepaymentImportHandler` | `makeLoanRepayment` | bulk-import | **EXEMPT** | D6 origin carrier | `LoanRepaymentImportHandler.java:128-132` |
| 20 | `CreateAccountTransferCommandHandler` | `create` | HTTP (native `/transfers`) | **BLOCKED** | D5 source-owner customer transfer | `CreateAccountTransferCommandHandler.java:35` |
| 21 | `RefundByTransferCommandHandler` | `refundByTransfer` (**not `create`**) | HTTP (refund) | **EXEMPT** | distinct method; loan→savings refund | `RefundByTransferCommandHandler.java:35-40`; `…Impl.java:574-575` |
| 22 | `TransferInterestToSavingsTasklet` | `transferFunds` (**not `create`**) | COB scheduler | **EXEMPT** | system; does not reach guarded `create` | `TransferInterestToSavingsTasklet.java:50` |
| 23 | `DepositAccountDomainServiceJpa` (5 sites) | `transferFunds` (**not `create`**) | system FD/RD | **EXEMPT** | system; bypasses guarded `create` | `DepositAccountDomainServiceJpa.java:227,304,389,477,533` |
| 24 | `DepositAccountWritePlatformServiceJpaRepositoryImpl` (2 sites) | `transferFunds` (**not `create`**) | system FD/RD | **EXEMPT** | system; bypasses guarded `create` | `DepositAccountWritePlatformServiceJpaRepositoryImpl.java:177,281` |
| 25 | `ExecuteStandingInstructionsTasklet` | `transferFunds` (**not `create`**) | scheduler | **EXEMPT** | system standing instruction | `ExecuteStandingInstructionsConfig.java:50` |
| 26 | `SavingsAccountPostInterestServiceImpl.postInterest` | — (no guard) | scheduler/interest | **EXEMPT / does not reach** | interest is a separate service | `SavingsAccountPostInterestServiceImpl.java:46` |
| 27 | `ChargeWritePlatformServiceJpaRepositoryImpl` | — (no guard) | charge | **EXEMPT / does not reach** | charge is a separate service | `ChargeWritePlatformServiceJpaRepositoryImpl.java:60` |

**Overloads resolved:** `SavingsAccountWritePlatformService.deposit(Long,JsonCommand)` (`…:281`) vs `gsimDeposit` (`:268`); `withdrawal` (`:354`) vs `forceWithdrawal` (`:419`); `AccountTransfersWritePlatformService.create` (`:102`) vs `transferFunds` (`:285`) vs `refundByTransfer` (`:574`); `makeLoanRepayment` (`:982`) vs `makeLoanRepaymentWithChargeRefundChargeType` (`:1121`).

**Verdict:** no customer-initiated caller is under-blocked (rows 1–2, 5–13, 20 are blocked); no system caller is over-blocked because system paths use `transferFunds`/`refundByTransfer`/domain services, not the guarded methods. Rows 3 (GSIM) and the import rows (4/10/19) depend on the D6 origin carrier / D13 fail-open being implemented (see O-3, O-4).

---

# Appendix D — Per-Change-Point Binding-Decision (D#) Mapping

> `D#` here are the **binding decisions** D1–D18 in `clarifications.md`; each change point states which decision(s) it implements and confirms no contradiction.

| Change point | Change point content | Binding decisions implemented | Consistency note |
|---|---|---|---|
| **CP-01** | Deterministic expiry evaluator + read-only projection + port/SPI | **D1** (predicate/boundary/null/grace/business-date), **D10** (read projection only), **D9** (SPI placement, no inversion), **D17** (status 200 authoritative; JPQL alias `identifierId`) | D1 boundary (`<` blocks, `==` valid, null never) matches AC-01.1–01.3; D10 matches AC-08.3; D9 proven in §1/CK-03; D17 proven in §5/CK-02. |
| **CP-02** | Savings deposit guard | **D2** (block set), **D11** (guard before first business write), **D13** (null-client fail-open), **D12** (feature-off bypass) | Deposit in D2; guard anchor `checkClientOrGroupActive` precedes posting; null-client skip; disabled zero-lookup. |
| **CP-03** | Savings withdrawal + force-withdrawal (+FD funding) guard | **D2** (force-withdrawal in block set), **D11**, **D13**, **D12**; FD funding via gateway withdrawal path | D2 explicitly includes force-withdrawal; without()/forceWithdrawal() both guarded; FD funding reaches via `command=withdrawal`. |
| **CP-04** | Loan repayment guard | **D4** (REPAYMENT-only, not recovery, chargeRefund==null), **D11**, **D13**, **D12** | Predicate matches recovery/downPayment/goodwill/chargeRefund exemptions in Appendix C rows 14–17. |
| **CP-05** | Customer account-transfer guard | **D5** (source-owner scope, refund exempt, both legs unposted), **D11**, **D13**, **D12** | Source owner only; loan→savings refund branch exempt; guard before `handleWithdrawal`/`handleDeposit`. |
| **CP-06** | Preserve valid/system/interest/charge/back-office | **D3** (exempt set), **D14** (other channels explicit non-impact), **D5** (refund/system transfer exemption) | Interest/charge separate services; system `transferFunds` bypasses `create`; back-office caveat O-3. |
| **CP-07** | Config switch `abnk.credential-expiry.*` | **D7** (config surface/defaults/fail-fast), **D6** (bulk-import origin carrier accompanies config), **D12** (disabled = zero lookup), **D15** (idempotency/audit — config-independent) | `enabled=true` default per AC-07.2; keys match D7; disable short-circuits before lookup. |
| **CP-08** | Clean 403 top-level `error.msg.client.credential.expired`, dedicated exception+mapper, no leak | **D8** (dedicated exception + mapper, top-level code, no PII), **D15** (audit ok, no business rows), **D12** (feature-off yields no block) | Legacy mapper hard-codes `validation.msg.domain.rule.violation` (§1 CP-08); dedicated mapper sets top-level code; message is generic. |

**Cross-cutting:** **D16** (build gates/license) applies to all new/changed files (CK-11); **D18** (token accounting) is a reporting rule, not a code change, and is out of this worker's code scope.

---

# Appendix E — Worker-B Self-Check (use-aos=off)

- [x] No `aos` command was run (pure `rg`/`grep`/read/`git` only).
- [x] No ontology id cited anywhere; all evidence is `file:line` or an exact `rg` pattern.
- [x] Worked only from the CLEAN worktrees `/tmp/fineract-clean` (`7b896ad631`) and `/tmp/abnk-clean` (`ad5f828`); did not read the live contaminated trees.
- [x] No signed-off artifact modified (`S3-impact-A.md`, `S3-impact-B.md` at the REQ root, `S3-impact-comparison.md`, `stage-gate-log.json` untouched); wrote only this file under `regen-S3-alink/`.
- [x] Template 1 structure present: Metadata + §1–§7 + Revision Log.
- [x] CK-01…CK-16 present with PASS/N-A/PARTIAL + reason + evidence; no blank row.
- [x] D1–D8 dimension coverage summary (Appendix B) + per-change-point binding-decision D# mapping (Appendix D) present.
- [x] Source-only false-block risk table present (Appendix C), covering every guarded method and overloads resolved.
- [x] Explicit exclusions (no lifecycle / no account restriction / no historical change / no system interception / no back-office restriction / no product redesign / no notifications / no prod target) each addressed as explicit non-impact or flagged (O-3, O-4, CK-15).
- [x] Precision limits declared (dynamic/reflective/interface-dispatched callers; runtime bean wiring; command-bus dispatch).
