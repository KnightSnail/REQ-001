# Amazing Bank (fineract + abnk-system) Impact Analysis Report

> REQ-001 — Customer credential expiry interception. **Worker B (without-AOS, pure static analysis).**

## Metadata

| Item | Value |
|------|-------|
| Analysis date | 2026-12-16 |
| Target repo (located by path) | `fineract` (core posting) + `abnk-system` (customer gateway) |
| Project root (path) | `/home/user1/workspace` |
| Code version (pinned CLEAN worktrees) | fineract `7b896ad631`; abnk-system `ad5f828` |
| AOS switch (use-aos) | **off** |
| AOS snapshot | not used (`aos=off`); no snapshot ids consumed |
| Change point | CP-01 evaluator + read-only projection + SPI/port; CP-02 savings deposit; CP-03 savings withdrawal (+force, +FD funding); CP-04 loan repayment; CP-05 customer account transfer; CP-06 preserve valid/system/interest/charge/back-office; CP-07 config switch; CP-08 clean 403 top-level `error.msg.client.credential.expired` |
| Analysis method | Static text search (`rg -n`) for discovery + exact-region reads (`sed -n 'a,bp'`) over the pinned CLEAN worktrees. No ontology, no AOS. Line anchors re-verified against `7b896ad631` / `ad5f828`. |
| Worker variant | **B (without-AOS, pure AI)** |

> **Governance:** This report is based on static text search, **not** ontology-verified. It may miss dynamic dispatch, reflection, framework config-wiring, or Spring AOP proxies that a symbolic tool would surface. All depth facts (intra-method write ordering, cross-repo leg ordering, config defaults) are read directly from source.

---

## 1. Change Scope & Functional Impact Analysis

| Change scope | Affected functional modules | Evidence grade | Evidence |
|--------------|-----------------------------|----------------|----------|
| CP-01 — expired-document evaluator + read-only projection + SPI/port | New evaluator/impl in `custom/abnk/localization/identity`; SPI in `fineract-core` (module provider already depends on); projection query on `m_client_identifier` | [code-confirmed] | Entity fields `fineract-core/.../portfolio/client/domain/ClientIdentifier.java:49-64`; status enum `ClientIdentifierStatus.java:27-49` (ACTIVE=200); repo has **no finder** `ClientIdentifierRepository.java:24-26`; business-date source `DateUtils.java:238-240`; SPI/placement constraint from `fineract-provider/dependencies.gradle:27,48` + `custom/abnk/localization/starter/dependencies.gradle:21` |
| CP-02 — savings deposit guard | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit(...)` | [code-confirmed] | `.../savings/service/SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:279-334` (method `281`, assemble `289`, `createAndPersistPaymentDetail` `307`, domain write `310`) |
| CP-03 — savings withdrawal + force + FD-funding | `withdrawal(...)`, `forceWithdrawal(...)` | [code-confirmed] | `withdrawal` `352-407` (first write `368`, assemble `372`); `forceWithdrawal` `417-470` (first write `433`, assemble `437`); FD funding gateway `abnk-system channels/gateway/src/main/java/ai/amazingbank/gateway/customer/SavingsController.java:135-150` |
| CP-04 — loan repayment guard | `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepaymentWithChargeRefundChargeType(...)` (delegate `makeLoanRepayment`) | [code-confirmed] | `.../loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java:982-987, 1121-1161` (assemble loan `1144`, first write `1146`, domain repair `1151`) |
| CP-05 — customer account transfer guard | `AccountTransfersWritePlatformServiceImpl.create(...)` (native `/accounttransfers`); gateway orchestration `TransferService` | [code-confirmed] | `.../account/service/AccountTransfersWritePlatformServiceImpl.java:100-217` (create `102`, first write `120`, withdrawal leg `137`, deposit leg `143`, loan→savings refund `190-198`); gateway `.../gateway/transfer/TransferService.java:144-169`; `.../transfer/TransferController.java:48-66` |
| CP-06 — preserve valid/system/interest/charge/back-office | Interest posting, charge/charge-refund, COB/scheduler/standing-instruction, `transferFunds` internal callers | [code-confirmed] | `SavingsAccountPostInterestServiceImpl.java:46` (interest); `LoanChargeWritePlatformServiceImpl.java:325-345` (charge refund); scheduler/tasklets listed in §4; `transferFunds` callers (§4) |
| CP-07 — config switch | `@ConfigurationProperties(prefix="abnk.credential-expiry")` enabled(default true)/grace-days/document-types; startup in new auto-config | [code-confirmed precedent] | `custom/abnk/localization/starter/.../AbnkLocalizationAutoConfiguration.java:25-28` (`@AutoConfiguration`+`@ConditionalOnProperty`); registration `META-INF/spring/...AutoConfiguration.imports:1` |
| CP-08 — clean 403 top-level code | Dedicated exception + dedicated `@Provider` mapper emitting `ApiGlobalErrorResponse.create(403,"error.msg.client.credential.expired",…)` | [code-confirmed] | Generic mapper hard-codes top-level code `PlatformDomainRuleExceptionMapper.java:47-54` + `ApiGlobalErrorResponse.java:134-141` (`domainRuleViolation` sets `"validation.msg.domain.rule.violation"` as top-level `userMessageGlobalisationCode`); top-level setter `ApiGlobalErrorResponse.create(...) :74-85` |

---

## 2. Data-Line Adjustment Impact Analysis

### 2.1 DB dark lines (mandatory, separate table)

| Affected table | Column/PK change | Related Mapper | Related entity | Evidence grade | Evidence |
|----------------|------------------|----------------|----------------|----------------|----------|
| `m_client_identifier` | **read-only** — read `id`, `status`(=200), `expiry_date`, `document_type_id`; no schema change | none (JPA/Spring-Data; repo has no MyBatis mapper) | `ClientIdentifier` | [code-confirmed] | Entity `ClientIdentifier.java:38-64` (`status` 50-51, `expiry_date` 62); columns added by changeset `fineract-provider/src/main/resources/db/changelog/tenant/parts/0248_add_dates_to_client_identifier.xml:26-29`; **no FK added**, no migration/backfill |
| `m_payment_detail` | **written** by `createAndPersistPaymentDetail` before the guard target in every guarded flow (see Rule D) | — | `PaymentDetail` | [code-confirmed] | `deposit:307`, `withdrawal:368`, `forceWithdrawal:433`, `makeLoanRepaymentWithChargeRefundChargeType:1146`, transfer `create:120` |
| `m_savings_account_transaction` | **not written** when blocked (domain write is after guard) | — | `SavingsAccountTransaction` | [code-confirmed] | domain write `deposit:310`, `withdrawal:388`, `create:137/143` |
| `m_loan_transaction` | **not written** when blocked | — | `LoanTransaction` | [code-confirmed] | domain repair `makeLoanRepaymentWithChargeRefundChargeType:1151` |
| `m_portfolio_command_source` (audit) | **written** (initial command source) even on rejection — permitted by D15 | — | `CommandSource` | [code-confirmed] | `SynchronousCommandProcessingService.java` (`saveInitial`/`getInitialCommandSource`, idempotency-key resolve before handler) |

**Zero-business-row proof (D2/D15):** the guard must sit *before* `createAndPersistPaymentDetail` in each flow; the whole method is `@Transactional` (`deposit:279`, `withdrawal:352`, `forceWithdrawal:417`, `makeLoanRepayment…:1120`, `create:100`, `transferFunds:284`), so a thrown block rolls back to no business rows while the audit row persists (permitted).

### 2.2 Data sync impact

None. No ETL/report/sync consumes a new column; the change is a read-only predicate over existing identifier columns.

### 2.3 Data migration impact

None. `expiry_date`/`issuance_date` already exist (changeset `0248`). No backfill, no Liquibase seed (`D7` forbids `c_configuration` seeding).

---

## 3. Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis | Evidence |
|----------------|-------------------------|------|---------------------------|-----------------|----------|
| Fineract error envelope (all 4 flows) | blocked request error | modify | Fineract REST callers; gateway | New **403** with **top-level** code `error.msg.client.credential.expired`; existing generic mapper returns 403 but top-level `validation.msg.domain.rule.violation` → needs dedicated mapper | `ApiGlobalErrorResponse.java:74-85,134-141`; `PlatformDomainRuleExceptionMapper.java:47-54` |
| `POST /savingsaccounts/{id}/transactions?command=deposit` | deposit | modify (behaviour) | customer apps / batch / bulk-import / back-office via `/bo/api` | Blocks expired owner before first write; siblings/import need exemption | `SavingsAccountTransactionsApiResource.java` (case "deposit"); service `deposit` |
| `POST /savingsaccounts/{id}/transactions?command=withdrawal` | withdrawal | modify | gateway `TransferService`, `SavingsController`; back-office | Blocks expired owner; gateway error-shaping must not relabel 403 | service `withdrawal:354`; `TransferService.java:146-154`; `SavingsController.java:135-150` |
| `POST /savingsaccounts/{id}/transactions?command=forceWithdrawal` (via force handler) | forceWithdrawal | modify | back-office/teller | Blocked per D2 (force = customer intent) | `ForceWithdrawalSavingsAccountCommandHandler.java`; `forceWithdrawal:419` |
| `POST /loans/{id}/transactions?command=repayment` | loan repayment | modify | customer apps / back-office | Blocks only `REPAYMENT` & non-recovery & `chargeRefundType==null` (D4) | `LoanRepaymentCommandHandler.java:47`; `makeLoanRepayment…:1121` |
| `POST /accounttransfers` (native) | create transfer | modify (behaviour) | customer apps / back-office | Guards **source/debit owner** only; loan→savings refund exempt (D5) | `AccountTransfersApiResource.create`; `create:102` |
| `POST /abnk/api/v1/accounts/{id}/transfer` (gateway) | customer transfer | modify (contract preserved) | mobile/back-office clients | Downstream 403 currently folded → 400; must preserve 403 + code for AC-08 | `TransferController.java:48-66`; `TransferService.java:152-154` |
| `POST /abnk/api/v1/savings` (gateway FD funding) | FD open → funding withdrawal | modify (contract) | mobile/back-office | Downstream 403 becomes **502** via `IllegalStateException`; must preserve 403 + code | `SavingsController.java:135-150`; `CustomerChannelAdvice.java:16-21` |

> Contract change: the **error contract** changes (new 403 + top-level machine code). No request-shape change on the four flows.

---

## 4. Call-Chain Evidence Table

| Direction | Level | Object (ID/fully-qualified name) | Description | Evidence grade | Evidence |
|-----------|-------|----------------------------------|-------------|----------------|----------|
| Upstream | 1 | `DepositSavingsAccountCommandHandler` | HTTP `command=deposit`, `/batch`, bulk-import → `deposit()` | [code-confirmed] | `.../savings/handler/DepositSavingsAccountCommandHandler.java:39-40` |
| Upstream | 1 | `WithdrawSavingsAccountCommandHandler` | HTTP `command=withdrawal` → `withdrawal()` | [code-confirmed] | `.../savings/handler/WithdrawSavingsAccountCommandHandler.java` |
| Upstream | 1 | `ForceWithdrawalSavingsAccountCommandHandler` | force withdrawal → `forceWithdrawal()` | [code-confirmed] | `.../savings/handler/ForceWithdrawalSavingsAccountCommandHandler.java` |
| Upstream | 1 | `GSIMDepositCommandHandler` → `gsimDeposit()` → self-invokes `deposit()` per child | group savings deposit | [code-confirmed] | `.../savings/handler/GSIMDepositCommandHandler.java:32-41`; `gsimDeposit:266-275` (self-call `273`) |
| Upstream | 1 | Gateway `TransferService.executeTransfer` | withdrawal leg (`-w`) then deposit leg (`-d`) | [code-confirmed] | `.../gateway/transfer/TransferService.java:144-169` |
| Upstream | 1 | Gateway `SavingsController.submitChain`→`withdrawFromSource` | FD open funding withdrawal | [code-confirmed] | `.../gateway/customer/SavingsController.java:96-150` |
| Upstream | 1 | `LoanRepaymentCommandHandler` (REPAYMENT, recovery=false) | customer repayment | [code-confirmed] | `fineract-loan/.../handler/LoanRepaymentCommandHandler.java:47` |
| Upstream | 1 | `LoanRecoveryPaymentCommandHandler` (recovery=true) | recovery repayment (exempt D4) | [code-confirmed] | `fineract-loan/.../handler/LoanRecoveryPaymentCommandHandler.java:40` |
| Upstream | 1 | `LoanGoodwillCreditCommandHandler` (GOODWILL_CREDIT) | exempt (type≠REPAYMENT) | [code-confirmed] | `fineract-loan/.../handler/LoanGoodwillCreditCommandHandler.java:47` |
| Upstream | 1 | `LoanDownPaymentCommandHandler` (DOWN_PAYMENT) | exempt (type≠REPAYMENT) | [code-confirmed] | `fineract-loan/.../handler/LoanDownPaymentCommandHandler.java:45` |
| Upstream | 1 | `GLIMBulkRepaymentCommandHandler` → `makeGLIMLoanRepayment` → `makeLoanRepayment(REPAYMENT,false)` | group loan repayment (reaches guard) | [code-confirmed] | `fineract-loan/.../handler/GLIMBulkRepaymentCommandHandler.java:42`; `LoanWritePlatformServiceJpaRepositoryImpl.java:955-976` |
| Upstream | 1 | `CreateAccountTransferCommandHandler` → `create()` | native `/accounttransfers` | [code-confirmed] | `.../account/handler/CreateAccountTransferCommandHandler.java:41` |
| Upstream | 1 | `RefundByTransferCommandHandler` → `refundByTransfer` | loan→savings refund (exempt D5) | [code-confirmed] | `.../account/handler/RefundByTransferCommandHandler.java` |
| Upstream | 1 | `CollectionSheetWritePlatformServiceJpaRepositoryImpl` → `makeLoanBulkRepayment` → domain `makeRepayment` **directly** | bulk/collection-sheet (does NOT reach guarded write method) | [code-confirmed] | `.../collectionsheet/service/CollectionSheetWritePlatformServiceJpaRepositoryImpl.java:131`; `LoanWritePlatformServiceJpaRepositoryImpl.java:1217-1222` |
| Upstream | 1 | `SavingsTransactionImportHandler` (bulk import) → command bus `logCommandSource` | import saves deposit/withdrawal; **exempt via D6 carrier** | [code-confirmed] | `.../bulkimport/importhandler/savings/SavingsTransactionImportHandler.java:136-149` |
| Upstream | 2 | `BatchApiResource` `/v1/batches` → `BatchApiService.handleBatchRequests*` → `CommandStrategy.execute` | batch reaches command handlers; **exempt via D6 carrier** | [code-confirmed] | `fineract-core/.../batch/api/BatchApiResource.java:63,88-106`; `BatchApiServiceImpl.java:216-262` |
| Upstream | 2 | `/bo/api/**` proxy → Fineract same endpoints | back-office channel reaches guarded methods; **must be exempt (D3)** | [code-confirmed] | `channels/gateway/src/main/resources/application.yml:23-29`; `BoRouteFilter.java:48-70` |
| Downstream | 1 | `SavingsAccountDomainService.handleDeposit/handleWithdrawal` | actual savings transaction write, after guard | [code-confirmed] | `deposit:310`, `withdrawal:388`, `create:137/143` |
| Downstream | 1 | `LoanAccountDomainService.makeRepayment` | actual loan transaction write, after guard | [code-confirmed] | `makeLoanRepayment…:1151`; `create:178` |

---

## 5. Changed-File Impact List (for review before making changes)

| File | Change type | Impact reason | Evidence |
|------|-------------|---------------|----------|
| `fineract-core/.../portfolio/client/domain/ClientIdentifierRepository.java` | modify | add read-only projection finder (status=200, expiry) — D10/D17 (`identifierId`, not `id`) | `:24-26` has no finder |
| `custom/abnk/localization/identity/build.gradle` + new `src/main/java/com/abnk/fineract/localization/identity/*` | modify/new | evaluator impl + `@ConfigurationProperties` + dedicated exception | module currently empty (`build.gradle` only) |
| `custom/abnk/localization/identity/dependencies.gradle` | modify | add `implementation(project(':fineract-core'))` (impl of SPI) | `:20-21` empty |
| `fineract-core/.../portfolio/client/...` (SPI port) | new | SPI/port interface in a module provider already depends on (D9) | provider→core `fineract-provider/dependencies.gradle:27` |
| `fineract-provider/.../savings/service/SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | modify | inject SPI; guard in `deposit/withdrawal/forceWithdrawal` | `:281,354,419` |
| `fineract-provider/.../savings/starter/SavingsConfiguration.java` | modify | `@Bean` constructor ripple (add SPI param) | `:382-401` |
| `fineract-provider/.../loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java` | modify | guard in `makeLoanRepaymentWithChargeRefundChargeType` (D4 predicate) | `:1121` |
| `fineract-provider/.../loanaccount/starter/LoanAccountConfiguration.java` | modify | `@Bean` constructor ripple | `:452` |
| `fineract-provider/.../account/service/AccountTransfersWritePlatformServiceImpl.java` | modify | guard source/debit owner in `create` (before first write) | `:102,120` |
| `fineract-provider/.../account/starter/AccountConfiguration.java` | modify | `@Bean` constructor ripple | `:98` |
| `fineract-core/.../exceptionmapper/…` + new credential-expiry exception/mapper | new | top-level code `error.msg.client.credential.expired` (D8) | `ApiGlobalErrorResponse.java:74-85`; `PlatformDomainRuleExceptionMapper.java:47-54` |
| `custom/abnk/localization/starter/.../AbnkLocalizationAutoConfiguration.java` / `AutoConfiguration.imports` | modify/verify | component-scan picks identity impl; registration present | `AbnkLocalizationAutoConfiguration.java:25-28`; imports `:1` |
| `abnk-system channels/gateway/.../transfer/TransferService.java` | modify | preserve 403 + code instead of folding 4xx→400 | `:146-154` |
| `abnk-system channels/gateway/.../customer/SavingsController.java` | modify | FD funding must map block to 403 (not 502 via IllegalState) | `:135-150` |
| `abnk-system channels/gateway/.../customer/CustomerChannelAdvice.java` | modify/verify | ensure credential block not swallowed as 502 | `:16-21` |
| `abnk-system channels/gateway/.../customer/MeController.java` (`ApiError`) | modify | error payload needs machine-readable code field for AC-08.1 | `MeController.java:25` |
| Tests: `SavingsAccountWritePlatformServiceJpaRepositoryImplTest`, `LoanWritePlatformServiceJpaRepositoryImplTest` | modify | new `@Mock` for SPI (constructor injection) | `@InjectMocks` savings `:156`, loan `:189` |
| New tests (unit+integration) for evaluator/4 flows/error/import-bypass/config | new | AC-01..08 coverage | see §7 |

---

## 6. Open-Item List and Clarification Questions

| # | Open item | Existing evidence | Candidate answers | Impact triad (object/degree/scope) | Clarification question |
|---|-----------|-------------------|-------------------|-------------------------------------|------------------------|
| O-1 | **Back-office vs customer origin cannot be distinguished at the shared Fineract endpoints.** `/bo/api/**` proxies the *same* `command=deposit|withdrawal|repayment` endpoints; a naive guard in the write service would block back-office operator postings for expired customers (violates D3/AC-06.4). | `application.yml:23-29`; `BoRouteFilter.java:33-34,48-70`; shared guard sites `deposit:281`, `withdrawal:354`, `makeLoanRepayment…:1121` | (a) origin carrier/header set only by customer channel; (b) guard only in customer-specific entrypoints; (c) treat absence of origin as exempt (fail-open) | object: all 4 guarded methods / degree: high (over-block) / scope: AC-06.4, D3, D5 | Confirm the origin-classification mechanism for back-office so the guard exempts it. (Design detail for S4; S3 records the risk.) |
| O-2 | **Gateway error shaping clobbers the required 403.** Transfer folds any downstream 4xx to **400**; FD funding raises `IllegalStateException` → **502**. | `TransferService.java:152-154`; `SavingsController.java:144-148`; `CustomerChannelAdvice.java:16-21` | (a) gateway maps `error.msg.client.credential.expired`→403 passthrough; (b) terminal block at gateway before downstream call | object: gateway transfer + FD / degree: high / scope: AC-08.1/08.4 | Confirm whether AC-08 error contract is enforced at Fineract only or must also be preserved at the gateway customer surface. |
| O-3 | **Gateway `MeController.ApiError` has no machine-readable code field** (only status/error/message). | `MeController.java:25` | (a) extend `ApiError` with `code`; (b) reuse `error` field for the code | object: gateway error DTO / degree: medium / scope: AC-08.1 | Confirm customer-facing code placement (top-level `code` vs `error`). |
| O-4 | **FD funding creates/activates the FD account before the funding-withdrawal guard.** Only the withdrawal is blocked; the FD account persists. | `SavingsController.java:108-131` (apply→approve→activate before `withdrawFromSource`) | (a) accept (AC-03.1 only covers withdrawal persisted/balance); (b) pre-check at FD open | object: FD open chain / degree: low / scope: AC-03.1 wording | Confirm whether a blocked FD funding may leave an unfunded FD account. |
| O-5 | **`m_client_identifier` Table-column staleness** (S2 open item): rely on entity + changeset 0248, not the table ontology. | `ClientIdentifier.java:57-64`; `0248_...xml:26-29`; S2 §6.1 | — (informational) | object: projection DDL / degree: low / scope: D10 | none (already recorded upstream). |

---

## 7. Recommended Verification List (for S6 regression-gate coverage association)

| # | Verification point | Related impact item | Suggested case |
|---|--------------------|---------------------|----------------|
| 1 | Evaluator: strict `<` business date; `==` valid; null never expires; deterministic; business date not `LocalDate.now()` | CP-01 / AC-01.1..01.4 | unit `CredentialExpiry*Test` with fixed tenant business date |
| 2 | Deposit blocked for expired owner, no `m_savings_account_transaction` row, balance unchanged; valid customer succeeds | CP-02 / AC-02.1..02.2 | integration deposit (expired vs valid) |
| 3 | Withdrawal + forceWithdrawal + FD-funding withdrawal blocked; valid succeeds | CP-03 / AC-03.1..03.2 | integration withdrawal/force/FD |
| 4 | Loan repayment blocked (REPAYMENT, non-recovery, chargeRefund null); recovery/goodwill/downpayment/charge-refund unaffected | CP-04 / AC-04.1..04.2, D4 | integration loan repayment matrix |
| 5 | Account transfer: source-owner expired blocks both legs; loan→savings refund exempt | CP-05 / AC-05.1..05.2, D5 | integration accounttransfer + gateway transfer |
| 6 | Interest/charge/COB/standing-instruction/back-office not blocked for expired customer | CP-06 / AC-06.2..06.4 | existing suites + targeted COB/charge tests |
| 7 | Config: enabled=false → zero identifier lookup; invalid grace fails startup; independent flag | CP-07 / AC-07.1..07.4, D12 | config unit + startup-failure test |
| 8 | Error: 403, top-level `error.msg.client.credential.expired`, no doc data, same shape across 4 flows | CP-08 / AC-08.1..08.4, D8 | envelope assertion + no-PII log assertion |
| 9 | Bulk-import/`/batch` still succeed for expired customer (origin carrier cleared in `finally`) | CP-02/03, D6 | import-vs-API test |

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | Worker B (self) | Initial pure-static impact analysis; requires human/PM review before S4/S5/S6 use. |

---
---

# Appendix A — Regression Checklist (CK-01…CK-16)

> Mode: `use-aos=off`. Evidence = source-only `rg`/`file:line` + snippet. No ontology ids.

| ID | Category | Result | Evidence (source-only) |
|----|----------|--------|------------------------|
| CK-01 | Evaluator determinism & business-date semantics | **PASS** | Business date `DateUtils.getBusinessLocalDate():238-240` → `ThreadLocalContextUtil.getBusinessDate()` (tenant context, not `LocalDate.now()`); evaluator is new (pure function). Boundary branches required: `expiry.isBefore(businessDate)`→BLOCK, `==`→ALLOW, `null`→never; grace arithmetic on business date. AC-01.1..01.4 + determinism unit case. |
| CK-02 | Repository read path / getters / projection / PII | **PASS** | Entity accessors exist: `ClientIdentifier.java` `expiryDate` (62), `status` (50-51); repo has **no finder** (`ClientIdentifierRepository.java:24-26`) → new projection `@Query` selecting `id, document_type_id, expiry_date, status`; **do not reuse** `ClientIdentifierReadPlatformService`/`ClientIdentifierData` which expose `documentKey` (`ClientIdentifierData.java:42`); D10/D17. Status constant `ClientIdentifierStatus.ACTIVE=200` (`:27-49`). |
| CK-03 | Module dependency direction, SPI/port, cycles | **PASS** | `fineract-provider/dependencies.gradle:27` (`:fineract-core`), `:48` (`:custom:abnk:localization:starter`); `custom/abnk/localization/starter/dependencies.gradle:21` (`:custom:abnk:localization:identity`). **SPI in `fineract-core`**: provider may depend on core (`:27`); core must not depend on custom/abnk (none). Impl in identity; no cycle. D9. |
| CK-04 | Each write flow: interception point, predicate, anchor precision | **PASS** | One row per flow in Appendix E (Rule D). Interception after assembly before first write; predicate per D1/D4/D5; `@Transactional` boundaries at `deposit:279/withdrawal:352/forceWithdrawal:417/makeLoanRepayment…:1120/create:100`. Anchors re-verified in `7b896ad631`. |
| CK-05 | Config surface and fail-fast validation | **PASS** | New `@ConfigurationProperties(prefix="abnk.credential-expiry")`: `enabled` default true, `grace-days` default 0, `document-types` default empty; startup fail-fast on negative/non-numeric/unknown token; env relaxed binding; disabled = zero-lookup short-circuit (D12). Precedent `AbnkLocalizationAutoConfiguration.java:27`. |
| CK-06 | Auto-configuration registration and `@Bean` ripple | **PASS** | Registration `custom/abnk/localization/starter/src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports:1`; scan `@ComponentScan("com.abnk.fineract.localization")` (`AbnkLocalizationAutoConfiguration.java:26`). **Three explicit `@Bean` construction sites** (services are NOT `@Service`): `SavingsConfiguration.java:382-401`, `AccountConfiguration.java:88-98`, `LoanAccountConfiguration.java:452`. All compile-breaking on constructor change → change points (Appendix F/M-04). |
| CK-07 | Bulk-import / system-origin bypass | **PASS** | `SavingsTransactionImportHandler.java:136-149` builds deposit/withdrawal `CommandWrapper` + `logCommandSource` → reaches guard; `LoanRepaymentImportHandler.java` likewise; `/v1/batches` via `BatchApiResource.java:63,88-106`. D6 origin carrier (thread-local, set at entry, cleared in `finally`) required; import-vs-API test. |
| CK-08 | Dedicated exception + top-level error mapper | **PASS** | Generic `PlatformDomainRuleExceptionMapper.java:47-54` → `ApiGlobalErrorResponse.domainRuleViolation` hard-codes **top-level** `"validation.msg.domain.rule.violation"` (`ApiGlobalErrorResponse.java:134-141`). New dedicated mapper calls `ApiGlobalErrorResponse.create(403,"error.msg.client.credential.expired",…)` (`:74-85` sets `userMessageGlobalisationCode` = top-level). Other exceptions stay legacy. D8. |
| CK-09 | Documentation and externalized defaults | **PASS** | New keys documented: `abnk.credential-expiry.enabled/grace-days/document-types` (types/defaults/allowed/env mapping/rollout+rollback); properties file `fineract-provider/src/main/resources/application.properties`; no `abnk.` keys currently present (new). Doc path planned (Appendix — M-14). AC-07. |
| CK-10 | Test coverage: existing gaps + new cases mapped to ACs | **PASS (with gaps)** | Existing unit tests touch guarded services: `SavingsAccountWritePlatformServiceJpaRepositoryImplTest.java:156` (`@InjectMocks`), `LoanWritePlatformServiceJpaRepositoryImplTest.java:189` (`@InjectMocks`) → must add SPI mock. Integration: `AccountTransferHelper.java`, `LoanTransactionHelper.java`. Gaps→new AC tests (Appendix §7). Gateway `TransferControllerTest.java` lacks CREDENTIAL_EXPIRED case. |
| CK-11 | Build quality gates (Checkstyle/SpotBugs/Spotless/license) | **PASS** | `build.gradle:463` checkstyle, `:464` spotbugs, `:199/:530-568` spotless+licenseHeader; exemptions **only** `:custom:acme:` — checkstyle `:603-605`, spotbugs `:827-829`. `custom/abnk` **not** exempt → spotless license header + checkstyle/spotbugs obligations apply (D16). |
| CK-12 | Group/GL (`clientId==null`) and unknown-client fail-open | **PASS** | Client id source `SavingsAccount.clientId():1965` (nullable); `checkClientOrGroupActive` uses `getClient()`/`getGroup()`; null clientId branch must skip (D13). GSIM child accounts via `gsimDeposit→deposit` (`:266-275`). |
| CK-13 | Read-replica / isolation / transaction visibility | **PASS** | `RoutingDataSource.java:38-52` routes per **tenant**, no read-replica split; read-only flag informational (`:120`). Identifier read occurs inside guarded `@Transactional` method → same transaction/units; blocked request rolls back (no business rows). |
| CK-14 | Idempotency / retry / audit persistence on error path | **PASS** | `SynchronousCommandProcessingService.java` resolves idempotency key, `saveInitial`, then handler; guard runs inside handler → audit row written (permitted D15), business rows absent; retry with fresh key re-executes. (Note later S7 addendum D20 keeps idempotency key non-null; not a schema change here.) |
| CK-15 | Out-of-scope flow list (explicit non-impacts) | **PASS** | Enumerated in Appendix D; interest `SavingsAccountPostInterestServiceImpl.java:46` (different method); charge/charge-refund `LoanChargeWritePlatformServiceImpl.java:338` (D4 exempt); COB/schedulers + `transferFunds` internal callers (Appendix F); back-office `/bo/api` (O-1). |
| CK-16 | Reverse enumeration of ALL callers (false-block risk table) | **PASS** | Appendix F: full caller table per guarded method (HTTP/batch/import/scheduler/internal/test) classified blocked/exempt with `file:line`. `rg` patterns used: `makeLoanRepayment(`, `transferFunds(`, `makeGLIMLoanRepayment`, `makeLoanBulkRepayment`, `savingsAccountWritePlatformService.deposit/withdrawal`, `forceWithdrawal`. |

---

# Appendix B — Must-Check Surface Disposition (M-01…M-14)

| M-ID | Surface | Covered / N-A | Evidence (rg + file:line) | CK |
|------|---------|---------------|----------------------------|----|
| M-01 | Upstream entry points / call-chain interception | **covered** | Callers per guarded method; `DepositSavingsAccountCommandHandler.java:39-40`, `WithdrawSavingsAccountCommandHandler.java`, `ForceWithdrawal…`, `gsimDeposit:266-275`, `LoanRepayment/Recovery/Goodwill/DownPayment/GLIM handlers`, `CreateAccountTransferCommandHandler.java:41`. Tx boundary `@Transactional` (`deposit:279` etc.). | CK-04, CK-16 |
| M-02 | Cross-module / external callers of changed API | **covered** | Gateway `TransferService.java:144-169` (withdrawal+deposit), `SavingsController.java:96-150` (FD funding). `rg` over `channels/mobile-banking`, `channels/backoffice`, `services` showed **no** direct Fineract savings/loan/transfer calls (clients only call `/abnk`). Positive "no other repo caller". | CK-07, CK-15 |
| M-03 | Gateway/servicing error mapping & status translation | **covered** | `TransferService.java:152-154` folds downstream 4xx→**400**; `:149-150` 5xx→**502**. `SavingsController.java:144-148` blocked withdrawal→`IllegalStateException`→`CustomerChannelAdvice.java:16-21`→**502**. `MeController.ApiError` (`:25`) has no code field. New 403 would be clobbered (O-2/O-3). | CK-08, D3 |
| M-04 | Service construction & wiring (`@Bean`/`new`) | **covered** | Services are **not** `@Service`; constructed only by explicit `@Bean`: `SavingsConfiguration.java:382-401`, `AccountConfiguration.java:88-98`, `LoanAccountConfiguration.java:452`. All require SPI param → compile-breaking change points. | CK-06, D6 |
| M-05 | Auto-config registration & conditional gating | **covered** | Registration `...AutoConfiguration.imports:1`; `AbnkLocalizationAutoConfiguration.java:25-27` (`@AutoConfiguration`, `@ConditionalOnProperty("abnk.localization.enabled")`, `@ComponentScan`). New credential config must gate independently (D7). | CK-05, CK-06 |
| M-06 | Build/quality-gate & module dependency declarations | **covered** | `build.gradle:463-464` gates; acme-only exemptions `:603-605`,`:827-829`; deps `fineract-provider/dependencies.gradle:27,37,38,48`; `starter/dependencies.gradle:21`; identity `dependencies.gradle:20-21` (empty→must add core). | CK-03, CK-11 |
| M-07 | Exception → mapper → response-envelope landing | **covered** | `PlatformDomainRuleExceptionMapper.java:47-54` → `ApiGlobalErrorResponse.domainRuleViolation:134-141` (top-level = `validation.msg.domain.rule.violation`). Top-level = `userMessageGlobalisationCode` set by `create(...):74-85`. Dedicated mapper must set `error.msg.client.credential.expired` top-level. | CK-08, D3 |
| M-08 | Data layer: entity/repository/accessor/projection/migration | **covered** | `ClientIdentifier.java:38-64`; `ClientIdentifierRepository.java:24-26` (no finder); columns via `0248...xml:26-29`; no MyBatis mapper (S2 §5/§6). Read-only projection (D10). | CK-02, CK-13 |
| M-09 | Config surface, defaults, fail-fast, disabled bypass | **covered** | New `@ConfigurationProperties`; defaults enabled=true/grace=0/types empty; fail-fast branch; disabled short-circuit before DB read (D12). Precedent `AbnkLocalizationAutoConfiguration.java:27`. | CK-05, D6, D8 |
| M-10 | Bypass/exclusion carriers & import/batch/scheduler/COB | **covered** | Import `SavingsTransactionImportHandler.java:136-149`; `/v1/batches` `BatchApiResource.java:63`; scheduler `TransferInterestToSavingsTasklet.java:50`, `ExecuteStandingInstructionsTasklet.java:136`, `TransferFeeChargeForLoansTasklet.java:119`. D6 carrier (thread-local, `finally` clear) required. | CK-07, CK-15, D5 |
| M-11 | Group/GL (`clientId==null`) & unknown-client fail-open | **covered** | `SavingsAccount.clientId():1965`; `checkClientOrGroupActive` (getClient/getGroup). Null→skip (D13). `Loan.getClientId()` nullable for group loans. GLIM child loans enumerated (Appendix F). | CK-12, D5 |
| M-12 | Idempotency/retry/audit row on error | **covered** | `SynchronousCommandProcessingService.java` idempotency-key resolve + `saveInitial` before handler; guard inside handler. D15 permits audit row. | CK-14, D1, D2 |
| M-13 | Existing tests & AC→test map | **covered** | `SavingsAccountWritePlatformServiceJpaRepositoryImplTest.java:156`, `LoanWritePlatformServiceJpaRepositoryImplTest.java:189` (`@InjectMocks`, need new mock); integration helpers for transfer/loan/savings; gap: no CREDENTIAL_EXPIRED test. | CK-10, D7, D8 |
| M-14 | Docs / externalized defaults | **covered** | No `abnk.` keys in `application.properties`; new keys `abnk.credential-expiry.{enabled,grace-days,document-types}`; doc must list types/defaults/env/rollout+rollback; bound names match CP-07. | CK-09, D7 |

**M-02/M-03/M-04 are explicitly non-N/A**: each carries positive search evidence above.

---

# Appendix C — D1–D8 × CP-01…CP-08 Matrix (no blank cell)

Legend: evidence anchor + one-line conclusion. `N/A because` used only where a dimension genuinely does not apply, with reason.

| Dimension | CP-01 evaluator/projection/SPI | CP-02 deposit | CP-03 withdrawal/force/FD | CP-04 loan repayment | CP-05 transfer | CP-06 preserve | CP-07 config | CP-08 error |
|---|---|---|---|---|---|---|---|---|
| **D1 Call-chain interception** | Evaluator invoked from guarded methods only; deterministic pure fn (`DateUtils:238`) | guard in `deposit` after assemble `289` before first write `307` (`Savings…Impl:281-307`) | guard in `withdrawal`/`forceWithdrawal` before first write `368`/`433`; FD funding via gateway withdrawal `SavingsController:142` | guard at `makeLoanRepayment…:1121` after assemble `1144` before write `1146` (D4 predicate) | guard in `create` for source owner; gateway uses withdrawal+deposit legs (`TransferService:146,157`) | non-customer paths use different methods/tasklets (§F) — no interception | feature-off short-circuit before lookup (D12) | dedicated exception thrown at guard; 403 top-level (D8) |
| **D2 Data lines / FK / migrations** | reads `m_client_identifier` (id,status,expiry); no FK/migration (`0248`) | blocked ⇒ no `m_savings_account_transaction`; audit row only (`SynchronousCommandProcessingService`) | same for withdrawal/force; payment_detail written before guard → guard must precede `368/433` | blocked ⇒ no `m_loan_transaction`; guard precedes `1146` | blocked transfer ⇒ neither leg writes; guard precedes `create:120` | no writes on exempt paths (unchanged) | N/A because config is not persisted (Spring `@ConfigurationProperties`, D7 forbids DB seed) | error path writes no business rows; no schema change |
| **D3 Interface + contract landing** | N/A because evaluator has no external interface (internal SPI only) | block surfaces on existing JSON envelope (savings tx endpoint) | same on savings withdrawal endpoint (D8 code) | same on loan tx endpoint (D8 code) | native `/accounttransfers` + gateway `/abnk/.../transfer` must return 403+code (gateway fold risk O-2) | exempt flows keep existing responses | startup failure message names property+value | top-level `error.msg.client.credential.expired` via dedicated mapper (`ApiGlobalErrorResponse:74-85`) |
| **D4 Module direction / SPI** | SPI in `fineract-core`; impl in `custom/abnk:identity`; `fineract-provider`→core `dependencies.gradle:27`, →starter `:48`, starter→identity `:21`; no cycle (D9) | uses SPI from core | uses SPI from core | uses SPI from core | uses SPI from core | no new module edge on exempt paths | config class in custom/abnk; registered via starter scan | exception/mapper in core/provider (no custom dep) |
| **D5 Bypass / exclusion** | N/A because evaluator itself is bypassed when disabled (D12) | import/`/batch`/back-office exempt via D6 carrier; bulk handler routes through command bus → must be exempted | same; force=blocked per D2; FD funding=customer→blocked | recovery/goodwill/downpayment/chargeRefund/collection-sheet/bulk-transfer exempt (D4) | source-owner only; loan→savings refund exempt; dest not decisive (D5); `transferFunds` system callers exempt | interest/charge/COB/standing/maturity/back-office exempt (D3); other channels out of scope (D14) | `enabled=false` ⇒ zero-lookup (D12) | N/A because error mapper is not a bypass path |
| **D6 Config / wiring / auto-config** | SPI bean from custom/abnk auto-config; injected into 3 `@Bean`-constructed services → edit `SavingsConfiguration:382`, `AccountConfiguration:88`, `LoanAccountConfiguration:452` | constructor ripple (same) | constructor ripple (same) | constructor ripple (same) | constructor ripple (same) | wiring unchanged for exempt flows | `@ConfigurationProperties` + `@ConditionalOnProperty`; defaults; independent flag | mapper registered via `@Provider/@Component` (no config) |
| **D7 Build gates + tests** | new identity files need license header/checkstyle/spotbugs (custom/abnk not exempt `build.gradle:603,827`) | existing unit tests need SPI `@Mock` (`Savings…Test:156`) | same; gateway `TransferControllerTest` add block case | existing `Loan…Test:189` needs mock | `AccountTransferHelper` integration | existing suites unchanged | config fail-fast test | envelope/top-level test + no-PII log test |
| **D8 Verification plan** | AC-01.1..01.4 unit; off→zero-lookup (D12) | AC-02.1/02.2 + AC-06.1 | AC-03.1/03.2 + FD + force | AC-04.1/04.2 + D4 matrix | AC-05.1/05.2 + both legs unposted | AC-06.2..06.5 regression | AC-07.1..07.4 | AC-08.1..08.4 (403, no leak, same shape) |

---

# Appendix D — Reverse-Enumeration False-Block Risk Table (incl. command-bus / import callers)

> One row per discovered caller/entry of each guarded write method. `Verdict` = blocked (in scope) / exempt (must not block) / reaches-but-origin-dependent.

## D.1 `SavingsAccountWritePlatformServiceImpl.deposit` (guard site `:281`)

| Caller FQN | Entry type | Reaches guard? | Verdict | Evidence |
|-----------|-----------|----------------|---------|----------|
| `DepositSavingsAccountCommandHandler` | HTTP `command=deposit` (`SavingsAccountTransactionsApiResource`) | yes → `deposit()` | **blocked** (customer) | `DepositSavingsAccountCommandHandler.java:39-40` |
| `DepositSavingsAccountCommandHandler` (via `/v1/batches` `BatchApiResource`) | `/batch` | yes | **exempt** (D6 carrier) | `BatchApiResource.java:63,88-106`; `BatchApiServiceImpl.java:216-262` |
| `DepositSavingsAccountCommandHandler` (via `SavingsTransactionImportHandler.logCommandSource`) | bulk-import (command bus) | yes | **exempt** (D6 carrier) | `SavingsTransactionImportHandler.java:136-149` |
| `GSIMDepositCommandHandler` → `gsimDeposit` → self-invoke `deposit` | command `GSIMACCOUNT/DEPOSIT` | yes | **reaches**; block per child-loan owner unless group-owned (D13) | `GSIMDepositCommandHandler.java:32-41`; `gsimDeposit:266-275` |
| `/bo/api/**` proxy → `command=deposit` | back-office channel | yes | **exempt** (D3) — origin-dependent, O-1 | `application.yml:23-29`; `BoRouteFilter.java:48-70` |
| `SavingsAccountWritePlatformServiceJpaRepositoryImplTest` | unit test | yes (reflection) | N/A (test) | `Savings…Test.java:156` |

## D.2 `SavingsAccountWritePlatformServiceImpl.withdrawal` (guard site `:354`)

| Caller FQN | Entry type | Reaches guard? | Verdict | Evidence |
|-----------|-----------|----------------|---------|----------|
| `WithdrawSavingsAccountCommandHandler` | HTTP `command=withdrawal` | yes | **blocked** (customer) | `WithdrawSavingsAccountCommandHandler.java` |
| Gateway `TransferService.executeTransfer` (leg `-w`) | external/gateway caller | yes | **blocked** (customer transfer source) | `TransferService.java:146-147` |
| Gateway `SavingsController.withdrawFromSource` (FD funding) | external/gateway caller | yes | **blocked** (customer) | `SavingsController.java:135-150` |
| `WithdrawSavingsAccountCommandHandler` via `/v1/batches` | `/batch` | yes | **exempt** (D6) | `BatchApiResource.java:63` |
| `WithdrawSavingsAccountCommandHandler` via `SavingsTransactionImportHandler` | bulk-import | yes | **exempt** (D6) | `SavingsTransactionImportHandler.java:136-149` |
| `/bo/api/**` → `command=withdrawal` | back-office | yes | **exempt** (D3) — O-1 | `application.yml:23-29` |

## D.3 `SavingsAccountWritePlatformServiceImpl.forceWithdrawal` (guard site `:419`)

| Caller FQN | Entry type | Reaches guard? | Verdict | Evidence |
|-----------|-----------|----------------|---------|----------|
| `ForceWithdrawalSavingsAccountCommandHandler` | HTTP force-withdrawal | yes | **blocked** (D2: force = customer intent) | `ForceWithdrawalSavingsAccountCommandHandler.java` |
| `/bo/api/**` force-withdrawal | back-office | yes | **blocked per D2** (D2 overrides D3 for force; flag for S4 confirmation) | same + D2 |

## D.4 `LoanWritePlatformService.makeLoanRepayment`/`makeLoanRepaymentWithChargeRefundChargeType` (guard site `:1121`)

| Caller FQN | Entry type | Reaches guard? | Verdict | Evidence |
|-----------|-----------|----------------|---------|----------|
| `LoanRepaymentCommandHandler` (`REPAYMENT`, recovery=false) | HTTP `command=repayment` | yes | **blocked** | `LoanRepaymentCommandHandler.java:47` |
| `LoanRecoveryPaymentCommandHandler` (`REPAYMENT`, recovery=true) | HTTP recovery | yes | **exempt** (D4) | `LoanRecoveryPaymentCommandHandler.java:40` |
| `LoanGoodwillCreditCommandHandler` (`GOODWILL_CREDIT`) | HTTP | yes | **exempt** (type≠REPAYMENT) | `LoanGoodwillCreditCommandHandler.java:47` |
| `LoanDownPaymentCommandHandler` (`DOWN_PAYMENT`) | HTTP | yes | **exempt** (type≠REPAYMENT) | `LoanDownPaymentCommandHandler.java:45` |
| `GLIMBulkRepaymentCommandHandler`→`makeGLIMLoanRepayment`→`makeLoanRepayment(REPAYMENT,false)` | group/bulk command | yes | **reaches**; block per child-loan owner (group→D13) | `GLIMBulkRepaymentCommandHandler.java:42`; `Loan…Impl:955-976` |
| `LoanChargeWritePlatformServiceImpl` (`CHARGE_REFUND`, chargeRefundType="F"/"P") | charge refund | yes | **exempt** (D4: type≠REPAYMENT + chargeRefundType≠null) | `LoanChargeWritePlatformServiceImpl.java:330-340` |
| `LoanRepaymentCommandHandler` via `/v1/batches` | `/batch` | yes | **exempt** (D6) | `BatchApiResource.java:63` |
| `LoanRepaymentImportHandler` → command bus | bulk-import | yes | **exempt** (D6) | `LoanRepaymentImportHandler.java:59-62` |
| `CollectionSheetWritePlatformServiceJpaRepositoryImpl`→`makeLoanBulkRepayment` | collection-sheet/back-office | **no** (calls domain `makeRepayment` directly `:1217`) | **exempt** (does not reach guard) | `CollectionSheet…Impl.java:131`; `Loan…Impl:1217-1222` |
| `AccountTransfersWritePlatformServiceImpl` savings→loan leg | internal transfer | **no** (calls domain `makeRepayment` directly `:178`) | **exempt** (transfer guard is on transfer source) | `AccountTransfers…Impl:178` |
| `/bo/api/**` → `command=repayment` | back-office | yes | **exempt** (D3) — O-1 | `application.yml:23-29` |

## D.5 `AccountTransfersWritePlatformServiceImpl.create` (guard site `:102`)

| Caller FQN | Entry type | Reaches guard? | Verdict | Evidence |
|-----------|-----------|----------------|---------|----------|
| `CreateAccountTransferCommandHandler` | HTTP `POST /accounttransfers` | yes | **blocked** (customer; source owner) | `CreateAccountTransferCommandHandler.java:41` |
| `RefundByTransferCommandHandler`→`refundByTransfer` (loan→savings) | command | no→separate method | **exempt** (D5 refund) | `RefundByTransferCommandHandler.java` |
| `UndoAccountTransferCommandHandler`→`undo` | historical reversal | no→separate method | **exempt** (no historical change) | `UndoAccountTransferCommandHandler.java` |
| `/bo/api/**` → `POST /accounttransfers` | back-office | yes | **exempt** (D3) — O-1 | `application.yml:23-29` |

## D.6 `AccountTransfersWritePlatformServiceImpl.transferFunds` (NOT a guard site — internal orchestration)

| Caller FQN | Entry type | Reaches guard? | Verdict | Evidence |
|-----------|-----------|----------------|---------|----------|
| `TransferInterestToSavingsTasklet` | scheduler/COB | internal | **exempt** (D3 interest) | `TransferInterestToSavingsTasklet.java:50` |
| `ExecuteStandingInstructionsTasklet` | scheduler | internal | **exempt** (D3 standing instruction) | `ExecuteStandingInstructionsTasklet.java:136` |
| `TransferFeeChargeForLoansTasklet` | scheduler | internal | **exempt** (D3 fee/charge) | `TransferFeeChargeForLoansTasklet.java:119` |
| `DepositAccountDomainServiceJpa` (`:227,304,389,477,533`) | FD/RD maturity/interest transfer | internal | **exempt** (D3 system/maturity payout) | `DepositAccountDomainServiceJpa.java` |
| `DepositAccountWritePlatformServiceJpaRepositoryImpl` (`:177,281`) | FD premature close / transfer | internal | **exempt** (D3 system) | `DepositAccountWritePlatformServiceJpaRepositoryImpl.java` |
| `GuarantorDomainServiceImpl:275` | guarantor fund | internal | **exempt** (D3) | `GuarantorDomainServiceImpl.java:275` |
| `LoanChargeWritePlatformServiceImpl:690` | charge payment | internal | **exempt** (D3 charge) | `LoanChargeWritePlatformServiceImpl.java:690` |
| `LoanWritePlatformServiceJpaRepositoryImpl` (`:467,509,862,1756`) | loan internal (disburse/charge/refund) | internal | **exempt** (D3 system) | `LoanWritePlatformServiceJpaRepositoryImpl.java` |

> **Conclusion:** guard belongs in `create` (customer entry), **not** in `transferFunds`/domain — a guard in the latter would over-block scheduler/charge/maturity/system transfers (D3/D6).

---

# Appendix E — Per-CP `D#` Mapping and Depth Facts (Rule D / Rule X)

## E.1 Per-CP `D#` mapping (no CP contradicts a binding decision)

| CP | Implements | Note |
|----|-----------|------|
| CP-01 evaluator + projection + SPI | **D1, D10, D17, D12, D7** | predicate semantics D1; read path D10; status 200 + alias `identifierId` D17; deterministic/side-effect-free; grace default 0 D7 |
| CP-02 savings deposit | **D1, D2, D11, D5, D3** | guard before first write D11; import/batch/back-office exempt D5/D6 |
| CP-03 withdrawal + force + FD funding | **D2, D1, D11, D5, D3** | force blocked per D2; FD funding customer→blocked |
| CP-04 loan repayment | **D4, D1, D11, D5** | REPAYMENT only, recovery/chargeRefund exempt |
| CP-05 account transfer | **D5, D2, D1, D11** | source-owner; refund exempt; dest not decisive |
| CP-06 preserve valid/system/interest/charge/back-office | **D3, D13, D12, D14** | exempt set; group/GL fail-open; off bypass; other channels OOS |
| CP-07 config switch | **D7, D12, D6** | `@ConfigurationProperties`; disabled zero-lookup; wiring |
| CP-08 clean 403 top-level error | **D8, D3** | dedicated exception+mapper; top-level code |

## E.2 Rule D — auxiliary-write ordering per guarded method (earliest write vs guard)

| Guarded method | Earliest business-row write (before domain write) | Guard insertion (relative to earliest write) | Evidence |
|----------------|---------------------------------------------------|----------------------------------------------|----------|
| `deposit` | `createAndPersistPaymentDetail` (writes `m_payment_detail`) at **line 307**; domain write `handleDeposit` **310** | guard must be inserted **before line 307**; clientId available from `account` (assemble `289`, `checkClientOrGroupActive:295`) | `Savings…Impl:281,289,295,307,310` |
| `withdrawal` | `createAndPersistPaymentDetail` at **line 368** — **before** account assembly (`372`) | guard must be inserted **before line 368**; therefore client/account owner must be resolved (assembleFrom) *earlier* than today (currently `372`) | `Savings…Impl:354,368,372,377,388` |
| `forceWithdrawal` | `createAndPersistPaymentDetail` at **line 433** — **before** assembly (`437`) | guard **before 433**; resolve owner earlier (mirror `withdrawal`) | `Savings…Impl:419,433,437,442,454` |
| `makeLoanRepaymentWithChargeRefundChargeType` | `createAndPersistPaymentDetail` at **line 1146**; domain `makeRepayment` **1151** | guard after `assembleFrom` loan **1144** (clientId from `loan`) and **before 1146** | `Loan…Impl:1120-1121,1144,1146,1151` |
| `AccountTransfersWritePlatformServiceImpl.create` | `createAndPersistPaymentDetail` at **line 120**; then source branch leg (withdrawal `137` / `164`, refund `192`) | guard **before 120**; but source account/owner is currently resolved inside branches (`132/159/190`) → must resolve source owner *before* 120 (read-only assembly) | `AccountTransfers…Impl:102,120,129-198` |

> **Depth note:** the "first write" in every savings/loan flow is `createAndPersistPaymentDetail`, **not** the domain transaction. In `withdrawal`/`forceWithdrawal` the aux write (`368`/`433`) even precedes account assembly (`372`/`437`). This ordering is invisible to any method-level `calledBy` and must be honoured so a blocked request writes zero business rows (D2/D11).

## E.3 Rule X — downstream legs per external entry

| External entry | Downstream legs (in order) | Guard/error mapping applies to | Later leg also guarded? |
|----------------|----------------------------|-------------------------------|--------------------------|
| Gateway `TransferService.executeTransfer` | (1) `postTransaction(source,"withdrawal","-w")` `:146-147`; (2) `postTransaction(to,"deposit","-d")` `:157`; on fail (3) compensate `postTransaction(source,"deposit","-r")` `:174` | leg (1) via Fineract `withdrawal` guard (source owner) | leg (2) hits generic `deposit` guard (destination owner). Owned-accounts invariant ⇒ same client ⇒ consistent with D5 ("destination never decides"). **False-block nuance** for a cross-client dest → design must exempt the deposit leg in transfer context (see O-1 / D5). Error: gateway folds 4xx→400 (`:152-154`) → must preserve 403 (O-2). |
| Gateway `SavingsController.submitChain` (FD funding) | (1) `POST /fixeddepositaccounts` `:108`; (2) approve `:121`; (3) activate `:127`; (4) `withdrawFromSource` → `POST /savingsaccounts/{id}/transactions?command=withdrawal` `:142` | leg (4) via Fineract `withdrawal` guard | no later leg; error → `IllegalStateException` → 502 (`:144-148`, `CustomerChannelAdvice:16-21`) → must map to 403 (O-2). FD account (legs 1-3) already persisted before guard (O-4). |
| Native `AccountTransfersWritePlatformService.create` | savings→savings: (1) withdrawal `:137`; (2) deposit `:143`. savings→loan: (1) withdrawal `:164`; (2) `makeRepayment` `:178`. loan→savings: (1) `makeRefund` `:192`; (2) deposit `:198` | guard at method entry on **source/debit** owner (before `:120`) | loan→savings branch is a **refund** → **exempt** (D5); deposit leg is a direct `handleDeposit` (not the guarded `deposit()`), so no dest re-check → D5 honoured |

---

# Appendix F — Construction sites (M-04 detail)

| Service (guarded) | `@Service`? | Construction site(s) | Compile-breaking on constructor change? |
|-------------------|-------------|----------------------|----------------------------------------|
| `SavingsAccountWritePlatformServiceJpaRepositoryImpl` | **no** (only `@RequiredArgsConstructor`) | `SavingsConfiguration.java:382-401` (`@Bean @ConditionalOnMissingBean`) | **yes** |
| `LoanWritePlatformServiceJpaRepositoryImpl` | **no** | `LoanAccountConfiguration.java:452` (`@Bean @ConditionalOnMissingBean`) | **yes** |
| `AccountTransfersWritePlatformServiceImpl` | **no** | `AccountConfiguration.java:88-98` (`@Bean @ConditionalOnMissingBean`) | **yes** |

---

# Appendix G — Analysis Self-Check Record

- **Content (a):** CK 16/16 rows PASS/N-A-with-reason (Appendix A) — no blanks. Matrix D1–D8 × CP-01..08 = 64 cells, all filled (Appendix C) — no blanks. Every CP's caller set enumerated incl. command-bus (`SavingsTransactionImportHandler`, `LoanRepaymentImportHandler`), `/v1/batches`, GLIM, collection-sheet, scheduler tasklets, external gateway (Appendix D). Every M surface (M-01..M-14) dispositioned with evidence (Appendix B). Every discovered entry followed to its target write service (§D). Every guarded method states earliest/auxiliary write before guard (Appendix E.2); every external entry enumerates downstream legs (Appendix E.3).
- **Red-team — "which known key-point category did I not even look for?"** — Checked: (i) command-bus dispatch `getBean`/handler-provider — covered via `rg`; (ii) reflection (no reflective guard-bypass surfaced); (iii) external repo — abnk gateway only, mobile/back-office are gateway clients; (iv) config defaults — new, covered; (v) **back-office channel sharing the same Fineract endpoints** — surfaced as O-1 (this is the category most easily missed and is now explicit); (vi) **gateway error relabeling** (4xx→400 / →502) — surfaced O-2/O-3.
- **Form (b):** every CP maps to a code location (§1/§5); every `file:line` re-verified against `7b896ad631` / `ad5f828`; unsupported points dropped.
- **Decisions (c):** every CP names its `D#` (Appendix E.1); no contradiction (force-withdrawal follows D2 explicitly; destination-owner follows D5; charge-refund/recovery follow D4; back-office tension recorded as O-1 not silently resolved).

---

# Appendix H — FINALIZE Self-Check Record (after writing this report)

- Re-opened this report and verified mechanically:
  1. **CK-01…CK-16 present** → 16 rows, each PASS/N-A-with-reason (Appendix A). Count = **16/16**.
  2. **M-01…M-14 disposition present** → 14 rows, none blank; M-02/M-03/M-04 carry positive evidence (Appendix B). Count = **14/14**.
  3. **D1–D8 × CP-01..CP-08 matrix** → 8 rows × 8 CP columns = **64/64 cells**, no blank (Appendix C).
  4. **Depth facts** → one "auxiliary-write ordering" line per guarded method (5/5, Appendix E.2); one "downstream legs" line per external entry (3/3, Appendix E.3).
  5. **Per-CP `D#` mapping present** → Appendix E.1, no contradiction.
  6. **Consistency check line present** → below.
  7. **Every discovered entry followed to its target write service** → Appendix D false-block table (D.1–D.6).
- Result: **Finalize self-check: PASS (CK 16/16, M 14/14, matrix 64/64, depth 5/5 + 3/3)**.

---

**Consistency check:** PASS — (i) every §1 change point CP-01…CP-08 maps to ≥1 §5 changed-file row and every §5 file traces to a CP; (ii) each guarded service's construction is read from its explicit `@Bean`/`@Configuration` factory (NOT assumed `@Service`) — `SavingsConfiguration:382`, `AccountConfiguration:88`, `LoanAccountConfiguration:452` — and all compile-breaking `new`-in-`@Bean` sites are raised as change points (Appendix F); (iii) CK/M rows and the per-CP `D#` mapping have no blanks or contradictions.
