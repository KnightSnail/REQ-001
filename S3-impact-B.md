# Fineract / ABNK — Impact Analysis Report (Worker B, without-AOS / pure-AI)

## Metadata

| Item | Value |
|------|-------|
| Analysis date | 2026-12-16 (12:25 UTC) |
| Target repo (located by path) | `fineract` (primary) + `abnk-system` (gateway, supplementary) |
| Project root (path) | `/home/user1/workspace` |
| AOS switch (use-aos) | **off** |
| AOS snapshot | **not used** (Worker B is the pure-AI baseline; no `aos` invocation was made) |
| Change point | Customer credential-expiry interception across savings deposit / savings withdrawal (incl. force) / loan repayment / customer account transfer; evaluation, config switch, and clean error contract |
| Analysis method | Pure static source search (`rg`/`grep`) + file reads over checkout at `7b896ad631`, plus `abnk-system` HEAD `ad5f828f14b6`; no ontology |
| Worker variant | **B (without-AOS, pure AI)** |

> **Mode declaration (`use-aos=off`).** This report is based on static text search and manual source reads, **not** ontology-verified. It may miss purely dynamic/reflective callers, runtime bean wiring, and Spring AOP interception that a call-graph snapshot would surface. Every migration/build/dependency/error-serialization claim is `source-only in both modes` by the checklist rules and is therefore not weakened by AOS being off; every call-chain and bypass claim is backed by an explicit `rg`/`grep` pattern and a `file:line`. No ontology ids are cited anywhere in this document.

> **Baseline / scope inputs verified independently** (not copied from S1/S2): requirement 8 items and 25 ACs (S1), exclusions (S1 §2), frozen decisions D1–D18 (`clarifications.md`). The `m_client_identifier` column gap is confirmed in source: `ClientIdentifier.java:60,63` maps `issuance_date`/`expiry_date` and `db/changelog/tenant/parts/0248_add_dates_to_client_identifier.xml:27-28` adds them, so **Java/Liquibase source is authoritative** over any stale table metadata.

---

## 1. Change Scope & Functional Impact Analysis

| Change scope | Affected functional modules | Evidence grade | Evidence |
|---|---|---|---|
| CP-01 Credential-expiry evaluator + read projection + port/SPI | `org.apache.fineract.portfolio.client.domain` (read), `com.abnk.fineract.localization.identity` (new impl), `fineract-core` (port) | [code-confirmed] | `fineract-core/.../portfolio/client/domain/ClientIdentifier.java:40,53-63`; `ClientIdentifierRepository.java:23`; `fineract-core/.../service/DateUtils.java:238-239`; `ClientIdentifierStatus.java:30` |
| CP-02 Savings **deposit** guard | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit` | [code-confirmed] | `.../savings/service/SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:279-313` |
| CP-03 Savings **withdrawal** + **force-withdrawal** guards | `withdrawal`, `forceWithdrawal` | [code-confirmed] | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:352-391`, `417-457` |
| CP-04 Loan **repayment** guard | `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepaymentWithChargeRefundChargeType` | [code-confirmed] | `.../loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java:980-1155` |
| CP-05 **Customer account-transfer** guard | `AccountTransfersWritePlatformServiceImpl.create` | [code-confirmed] | `.../portfolio/account/service/AccountTransfersWritePlatformServiceImpl.java:100-201` |
| CP-06 Dedicated exception + top-level error mapper | `fineract-core` exception/mapper + `ApiGlobalErrorResponse` | [code-confirmed] | `.../core/exceptionmapper/PlatformDomainRuleExceptionMapper.java:36-50`; `.../core/data/ApiGlobalErrorResponse.java:134-140` |
| CP-07 Config surface + auto-config wiring | `@ConfigurationProperties` + `AbnkLocalizationAutoConfiguration` starter | [code-confirmed] | `custom/abnk/localization/starter/.../AbnkLocalizationAutoConfiguration.java:27-28`; `starter/src/main/resources/META-INF/spring/...AutoConfiguration.imports:1` |
| CP-08 Import/batch/system-origin exemption carrier | bulk-import handlers + `BulkImportEventListener` + `/batch` | [code-confirmed] | `SavingsTransactionImportHandler.java:137-148`; `LoanRepaymentImportHandler.java:128-132`; `BulkImportEventListener.java:51-104`; `fineract-core/.../batch/api/BatchApiResource.java:97-106` |
| CP-09 Gateway transfer error-contract passthrough | `abnk-system` `TransferService` / `TransferController` | [code-confirmed] | `abnk-system/.../transfer/TransferService.java:144-157,227-230`; `TransferController.java:48-61` |
| CP-10 Gateway fixed-deposit funding withdrawal error-contract | `abnk-system` `SavingsController` + `CustomerChannelAdvice` | [code-confirmed] | `.../customer/SavingsController.java:135-147`; `.../customer/CustomerChannelAdvice.java:16-21` |

---

## 2. Data-Line Adjustment Impact Analysis

### 2.1 DB dark lines (no schema change; read-only path)

| Affected table | Column/PK change | Related Mapper | Related entity | Evidence grade | Evidence |
|---|---|---|---|---|---|
| `m_client_identifier` (READ ONLY) | **none** — columns `status`, `issuance_date`, `expiry_date`, `document_type_id`, `client_id` already exist | none (JPA, no MyBatis XML) | `ClientIdentifier` | [code-confirmed] | `ClientIdentifier.java:44-63`; `db/changelog/tenant/parts/0248_add_dates_to_client_identifier.xml:27-28` |
| `m_savings_account_transaction` | none (no write on blocked path) | none | `SavingsAccountTransaction` | [code-confirmed] | write sites `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:313,391,457` (only after guard) |
| `m_loan_transaction` | none (no write on blocked path) | none | `LoanTransaction` | [code-confirmed] | write entry `LoanWritePlatformServiceJpaRepositoryImpl.java:1151-1153` (`makeRepayment`) |
| `m_account_transfer` / `m_account_transfer_transaction` | none on blocked customer transfer (debit leg blocked) | none | `AccountTransfer` | [code-confirmed] | `AccountTransfersWritePlatformServiceImpl.java:102,285` |
| `m_payment_detail` (supporting row) | written before account assembly in several flows — **guard-ordering risk**, see §6 item O2 | none | `PaymentDetail` | [code-confirmed] | `createAndPersistPaymentDetail` at `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:307,368,433`; `LoanWritePlatformServiceJpaRepositoryImpl.java:1146`; `AccountTransfersWritePlatformServiceImpl.java:120` |
| `m_appuser`/command audit (`m_command_source`) | audit row permitted on error path | none | `CommandSource` | [code-confirmed] | `SynchronousCommandProcessingService.java:213-233` |

### 2.2 Data sync impact

None. No new table/column, no ETL/read-model change. The evaluator adds a read-only query against `m_client_identifier`; no downstream synchronisation is introduced.

### 2.3 Data migration impact

None. `expiry_date`/`issuance_date` already exist at baseline (Liquibase `0248…xml:27-28`). No backfill/correction script is required by AC-01.1..AC-01.4. (D1's null-expiry = never expires removes any need to backfill legacy null rows.)

---

## 3. Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis | Evidence |
|---|---|---|---|---|---|
| `POST /savingsaccounts/{id}/transactions?command=deposit` | `SavingsAccountTransactionsApiResource.transaction` | modify (behaviour) | none | Blocks with HTTP 403 + top-level `error.msg.client.credential.expired` for expired customer; no business row; no contract shape change otherwise | `SavingsAccountTransactionsApiResource.java:314,320`; `DepositSavingsAccountCommandHandler.java:37-41` |
| `POST /savingsaccounts/{id}/transactions?command=withdrawal` / `force-withdrawal` | same | modify | none | Same block contract; both the normal and force variants guarded | `SavingsAccountTransactionsApiResource.java:316-317`; `ForceWithdrawalSavingsAccountCommandHandler.java:33-41` |
| `POST /loans/{id}/transactions?command=repayment` | `LoanTransactionsApiResource` → `LoanRepaymentCommandHandler` | modify | none | Block only `REPAYMENT` non-recovery non-refund | `LoanRepaymentCommandHandler.java:39-50` |
| `POST /accounttransfers` | `AccountTransfersApiResource.create` | modify | none | Block customer debit-leg transfer; loan→savings refund exempt | `AccountTransfersApiResource.java:85-96` |
| `abnk-system POST /abnk/api/v1/accounts/{id}/transfer` | `TransferController.transfer` → `TransferService` | **modify (contract defect)** | Fineract core | Currently any downstream 4xx is re-shaped to gateway **400** (loses code) at `TransferService.java:153-154`; and a blocked FD-funding withdrawal becomes **502** (`SavingsController.java:145-146` → `CustomerChannelAdvice.java:18-20`). Must be corrected to 403 + top-level code per AC-05.1/AC-08.1 | `TransferService.java:148-157,227-230`; `SavingsController.java:144-147`; `CustomerChannelAdvice.java:16-21` |
| `POST /abnk/api/v1/savings` (fixed-deposit funding) | `SavingsController.openFixedDeposit` | modify | Fineract core | Source withdrawal is a customer-initiated withdrawal (D2); blocked response currently surfaces as 502, violating "never 5xx" | `SavingsController.java:124-147` |
| `POST /batch` | `BatchApiResource.handleBatchRequests` | exempt (D6) | none | Batch reaches same command handlers; must carry an exempt origin | `BatchApiResource.java:97-106`; `SavingsAccountTransactionCommandStrategy.java:44-57` |

No contract change is proposed here beyond adding a dedicated error contract; that contract freeze belongs to `/api-design` (S4).

---

## 4. Call-Chain Evidence Table

| Direction | Level | Object (FQN) | Description | Evidence grade | Evidence |
|---|---|---|---|---|---|
| Upstream | 1 | `SavingsAccountTransactionsApiResource.transaction` | Builds `savingsAccountDeposit/Withdrawal/ForceWithdrawal` wrapper → command bus | [code-confirmed] | `SavingsAccountTransactionsApiResource.java:310-322` |
| Upstream | 2 | `DepositSavingsAccountCommandHandler.processCommand` | dispatches to `deposit` | [code-confirmed] | `DepositSavingsAccountCommandHandler.java:37-41` |
| Upstream | 2 | `WithdrawSavingsAccountCommandHandler` / `ForceWithdrawalSavingsAccountCommandHandler` | dispatch to `withdrawal`/`forceWithdrawal` | [code-confirmed] | `WithdrawSavingsAccountCommandHandler.java:40`; `ForceWithdrawalSavingsAccountCommandHandler.java:40` |
| Upstream | 1 | `LoanTransactionsApiResource` → `LoanRepaymentCommandHandler` | `makeLoanRepayment(REPAYMENT,…,false)` | [code-confirmed] | `LoanRepaymentCommandHandler.java:44-48` |
| Upstream | 1 | `AccountTransfersApiResource.create` → `CreateAccountTransferCommandHandler` | `create` → `transferFunds` | [code-confirmed] | `AccountTransfersApiResource.java:92-96`; `CreateAccountTransferCommandHandler.java:37-43` |
| Upstream | 0 (bypass) | `SavingsTransactionImportHandler` / `LoanRepaymentImportHandler` | build same wrappers via `logCommandSource` → reaches guards | [code-confirmed] | `SavingsTransactionImportHandler.java:137-148`; `LoanRepaymentImportHandler.java:128-132`; `BulkImportEventListener.java:51-104` |
| Upstream | 0 (bypass) | `BatchApiResource.handleBatchRequests` | `/batch` reaches same resources/commands | [code-confirmed] | `BatchApiResource.java:97-106` |
| Downstream | 1 | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.checkClientOrGroupActive` | existing client/group null-aware check; reuse as place to obtain client for fail-open | [code-confirmed] | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:997-1010` |
| Downstream | 1 | `SavingsAccountDomainServiceJpa.handleDeposit/handleWithdrawal` | first business mutation after guard point | [code-confirmed] | `SavingsAccountDomainServiceJpa.java:92,203` |
| Downstream | 1 | `LoanAccountDomainServiceJpa.makeRepayment` | loan write after guard | [code-confirmed] | `LoanAccountDomainServiceJpa.java:166,216` |
| Downstream | 1 | `PlatformDomainRuleExceptionMapper` → `ApiGlobalErrorResponse.domainRuleViolation` | current generic 403 path hard-codes top-level `validation.msg.domain.rule.violation` | [code-confirmed] | `PlatformDomainRuleExceptionMapper.java:36-47`; `ApiGlobalErrorResponse.java:134-140` |

---

## 5. Changed-File Impact List (Group B — independent)

| File | Change type | Impact reason | Evidence |
|---|---|---|---|
| `fineract-provider/.../savings/service/SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | modify | guard `deposit` (CP-02) | `:281-313` |
| (same file) | modify | guard `withdrawal` (CP-03) | `:354-391` |
| (same file) | modify | guard `forceWithdrawal` (CP-03, D2 force variant) | `:419-457` |
| `fineract-provider/.../loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java` | modify | guard `makeLoanRepaymentWithChargeRefundChargeType` (CP-04) | `:1121-1155` |
| `fineract-provider/.../account/service/AccountTransfersWritePlatformServiceImpl.java` | modify | guard customer `create` (CP-05) | `:102-201` |
| `fineract-core/src/main/java/org/apache/fineract/portfolio/client/domain/` (+ new projection/repository method) | add | read-only projection selecting `identifierId, documentType, expiryDate, status` (D10, D17) | `ClientIdentifier.java:40,53-63`; `ClientIdentifierRepository.java:23` |
| `fineract-core/.../core/exception/` (new dedicated exception) | add | dedicated `CREDENTIAL_EXPIRED` exception (D8) | governed by D8; mirror `AbstractPlatformDomainRuleException` usage |
| `fineract-core/.../core/exceptionmapper/` (new mapper, `@Provider @Component`) | add | set **top-level** `error.msg.client.credential.expired`, HTTP 403 (D8) | pattern `PlatformDomainRuleExceptionMapper.java:36-47` |
| `fineract-core/.../core/data/ApiGlobalErrorResponse.java` | modify (or new factory) | dedicated builder that does **not** reuse `domainRuleViolation`'s hard-coded code | `:134-140` |
| `custom/abnk/localization/identity/dependencies.gradle` | modify | add `implementation(project(':fineract-core'))` etc. for port/impl | `:20` currently empty block |
| `custom/abnk/localization/identity/` (new evaluator impl + properties + projection use) | add | CP-01/CP-07 impl | `identity/build.gradle:23-26`; `starter/dependencies.gradle:21` |
| `custom/abnk/localization/starter/.../AbnkLocalizationAutoConfiguration.java` | modify | register feature beans under independent `@ConditionalOnProperty` (D7) | `:27-28` |
| `custom/abnk/localization/starter/src/main/resources/META-INF/spring/....AutoConfiguration.imports` | modify (only if a new auto-config class is added) | registration | `:1` |
| `fineract-provider/.../infrastructure/bulkimport/service/BulkImportEventListener.java` | modify | set/clear command-origin exemption in `finally` (D6) | `:51-104` |
| `fineract-core/.../batch/api/BatchApiResource.java` (or batch service) | modify | set/clear command-origin exemption for `/batch` (D6) | `:97-106` |
| `abnk-system/channels/gateway/.../transfer/TransferService.java` | modify | pass through 403 + `error.msg.client.credential.expired` instead of 400 (CP-09) | `:148-157` |
| `abnk-system/channels/gateway/.../customer/SavingsController.java` | modify | do not convert a blocked FD-funding withdrawal into 502; surface 403 + code (CP-10) | `:144-147` |
| `abnk-system/channels/gateway/.../customer/CustomerChannelAdvice.java` | modify (likely) | generic `IllegalStateException`→502 must not swallow credential-expiry contract | `:16-21` |
| Tests (fineract `fineract-provider/src/test/...`, `integration-tests/...`; gateway `channels/gateway/src/test/...`) | add/modify | AC coverage + bypass + fail-open + feature-off (D8 verification) | existing: `SavingsAccountWritePlatformServiceJpaRepositoryImplTest.java`; `TransferControllerTest.java:247-260` |

---

## 6. Open-Item List and Clarification Questions

All items below are governed by an existing binding `D#`; they are implementation watch-items for S4/S6, **not** requests to change a decision. No genuinely-new blocking fact requiring a clarification was found.

| # | Open item (watch-item) | Existing evidence | Governing D# | Candidate resolution (no decision change) |
|---|---|---|---|---|
| O1 | Guard insertion must precede the **first business write**, but in `withdrawal`/`forceWithdrawal`/`create` the `createAndPersistPaymentDetail` supporting row is written *before* the account is assembled | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:368,372` and `433,437`; `AccountTransfersWritePlatformServiceImpl.java:120,132` | D11, D15 | Assemble source/account **before** `createAndPersistPaymentDetail`, then guard, then persist; validate "no business rows on rejection" with an integration test. Not a decision conflict — D11 already requires it. |
| O2 | Idempotency state: error path persists `CommandSource.status=ERROR`; a same-key retry is then rejected | `SynchronousCommandProcessingService.java:133,241-260,213-233` | D15 | Either throw before `saveInitial` idempotency persistence or document that a corrected retry uses a new key; verify with a replay test. D15 explicitly requires the corrected retry to succeed. |
| O3 | Gateway has its own business-date helper that can fall back to `LocalDate.now()` | `IdentityController.java:67-85` | D1, AC-01.4 | Keep the **authoritative** predicate in Fineract using `DateUtils.getBusinessLocalDate()`; gateway helper is display-only. Do not let gateway `LocalDate.now()` decide blocking. |
| O4 | Gateway FD-funding + transfer currently convert downstream 403 into 400/502 | `TransferService.java:148-157`; `SavingsController.java:144-147`; `CustomerChannelAdvice.java:16-21` | D8, AC-08.1 | Add explicit 403 + top-level code passthrough for `error.msg.client.credential.expired`; keep other downstream 4xx mapping unchanged. |
| O5 | `ClientIdentifier` exposes no getters for `expiryDate`/`status`; repository has no finder | `ClientIdentifier.java:149,153` (only `documentKey()`,`documentTypeId()`); `ClientIdentifierRepository.java:23` | D10, D17 | Use a dedicated read-only projection query with aliases `identifierId` (not `id`) and status `200`; add a query-creation test. |
| O6 | Group/GL accounts (`clientId == null`) | `checkClientOrGroupActive` handles null client at `:997-1007`; `SavingsAccount.clientId()`/`getClient()` `:1965,2158` | D13 | Fail-open (do not block/throw) when clientId null or unresolvable; add regression test. |

---

## 7. Recommended Verification List (for S6 regression-gate coverage association)

| # | Verification point | Related impact item | Suggested case |
|---|---|---|---|
| V1 | Expired vs equal-to-business-date vs null expiry (AC-01.1/01.2/01.3) | CP-01 | Unit tests on evaluator with fixed business date |
| V2 | Deterministic + side-effect-free + tenant business date (AC-01.4) | CP-01, O3 | Unit test asserting no repository write, reading `DateUtils.getBusinessLocalDate()` |
| V3 | Deposit blocked, no tx, balance unchanged (AC-02.1); valid succeeds (02.2) | CP-02 | Integration: 403 + code; ledger row count unchanged |
| V4 | Withdrawal and force-withdrawal blocked (AC-03.1); fixed-deposit funding blocked | CP-03, CP-10 | Integration + gateway test |
| V5 | Loan repayment blocked; recovery/charge-refund/down-payment/goodwill exempt (D4) | CP-04 | Integration per transaction type |
| V6 | Customer transfer blocked, both legs not posted; loan→savings refund exempt (D5) | CP-05, CP-09 | Integration + gateway `TransferControllerTest` |
| V7 | Interest posting, charge posting, back-office postings not blocked (AC-06.2–06.4) | CP-08 (exempt) | Integration / job run |
| V8 | Import + `/batch` succeed for expired customer while HTTP blocked (D6) | CP-08 | Import-vs-API test; batch test |
| V9 | Feature off = zero lookup + unchanged behaviour (AC-07.1/07.4, D12) | CP-07 | Config test + spy on repository |
| V10 | Config fail-fast (negative/non-numeric/unknown token) names property+value (D7) | CP-07 | Context startup test |
| V11 | Error contract: 403, top-level `error.msg.client.credential.expired`, generic message, no PII/stack/SQL (AC-08.1–08.4) | CP-06 | Mapper unit test asserting top-level field and body shape |
| V12 | Group/GL fail-open; valid customer unchanged (D13, AC-06.1) | CP-01/CP-02 | Regression test |
| V13 | Existing savings/lending suites pass with zero new failures (AC-06.5) | all | Run existing suites (`SavingsAccountWritePlatformServiceJpaRepositoryImplTest`, `LoanWritePlatformServiceJpaRepositoryImplTest`, integration suites) |
| V14 | Build gates (Checkstyle/Spotless/SpotBugs/license) for `custom/abnk` (D16) | CP-07 | Gradle `check`/`spotlessCheck` |
| V15 | Token/lower-bound accounting for S3 (D18) | process | `scripts/token_usage.sh` (see Appendix G) |

---

## Appendix A — Per-change-point D1–D8 analysis (source evidence; use-aos=off)

> Evidence form used throughout: `file:line` + the `rg`/`grep` pattern or the read range. No ontology ids.

### CP-01 — Credential-expiry evaluator + read projection + port/SPI (REQ-001-01)

- **D1 Call-chain/interception:** the evaluator is a pure decision called from CP-02..CP-05 guard sites; entry points are the guarded write methods enumerated in the false-block table. No HTTP entry of its own. Evidence: `rg -n "getBusinessLocalDate"` → `fineract-core/.../service/DateUtils.java:238-239` (tenant business date via `ThreadLocalContextUtil.getBusinessDate()`), which is the same source core posting uses.
- **D2 Data lines/FK/migrations:** reads only `m_client_identifier` (`ClientIdentifier.java:40-63`); the row/columns already exist (`0248…xml:27-28`); no write; no FK change. Projection must select `identifierId, documentType, expiryDate, status` (D10/D17).
- **D3 Interface/contract:** N/A for the evaluator itself (no HTTP surface); consumer contract covered at CP-06.
- **D4 Module/SPI:** port must live in a module `fineract-provider` already depends on, impl in `custom:abnk:localization:identity`. Provider already depends on `:custom:abnk:localization:starter` (`fineract-provider/dependencies.gradle:47-48`) and the starter depends on `:custom:abnk:localization:identity` (`starter/dependencies.gradle:21`); `fineract-core` is a provider dep (`fineract-provider/dependencies.gradle:27`). No cycle (core does not depend on custom).
- **D5 Bypass/exclusion:** the evaluator is skipped entirely when `enabled=false` (D12 short-circuit) and returns fail-open for null/unresolved client (D13). These two are the only exempt paths *inside* the evaluator.
- **D6 Config/wiring:** evaluator bean is created by the new auto-config (see CP-07); no DB seed (D7).
- **D7 Build gates/tests:** new files under `custom/abnk` are **not** exempt from Checkstyle/SpotBugs/Spotless/license (`build.gradle:603` exempts only `:custom:acme:`; `:827` same; license header enforced `:568`) → D16 obligations apply.
- **D8 Verification:** V1, V2, V12 above.

### CP-02 — Savings deposit guard (REQ-001-02, AC-02)

- **D1:** method `deposit` `:281`; assembly `assembleFrom` `:289`; existing client check `:295`; first supporting write `createAndPersistPaymentDetail` `:307`; business write `handleDeposit` `:310` + `save` `:313`. Guard slot: after `:295`, before `:307`. Sibling `gsimDeposit` `:266-277` self-invokes `deposit` `:273` → reaches guard (customer-initiated group deposit → blocked; see false-block table).
- **D2:** no schema change; blocked path must not reach `:307/:310/:313`.
- **D3:** returns through dedicated mapper (CP-06).
- **D4:** guard injected as a provider-side collaborator resolved from the custom-module port (no provider→custom inversion; provider already depends on custom starter).
- **D5:** import path `SavingsTransactionImportHandler.java:143-148` builds `savingsAccountDeposit` → reaches `deposit`; must be exempt via origin carrier (CP-08). `/batch` likewise.
- **D6:** gated by `abnk.credential-expiry.enabled` (D7/D12).
- **D7:** tests to extend `SavingsAccountWritePlatformServiceJpaRepositoryImplTest` (exists).
- **D8:** V3, V8, V9.

### CP-03 — Savings withdrawal + force-withdrawal guards (REQ-001-03, AC-03, D2)

- **D1:** `withdrawal` `:354`; `createAndPersistPaymentDetail` `:368`; `assembleFrom` `:372`; `checkClientOrGroupActive` `:377`; `handleWithdrawal` `:388`; `save` `:391`. **Force variant is a separate method** `forceWithdrawal` `:419` (not an alias) with the same order (`:433/:437/:442/:454/:457`) → **both must be guarded** (D2 "force withdrawal variants").
- **D2:** DDL unchanged.
- **D3:** same dedicated mapper.
- **D4:** same injection point.
- **D5:** import `SavingsTransactionImportHandler.java:137-138` builds `savingsAccountWithdrawal` → reaches `withdrawal` → must be exempt (CP-08). Fixed-deposit funding withdrawal arrives via gateway `SavingsController.java:135-147` (also via `withdrawal`) → **must be blocked** (customer-initiated) and surface the right contract (CP-10).
- **D6/D7/D8:** as CP-02; plus O1 ordering note (`:368` before `:372`).

### CP-04 — Loan repayment guard (REQ-001-04, AC-04, D4)

- **D1:** `makeLoanRepayment` `:982-986` delegates to `makeLoanRepaymentWithChargeRefundChargeType` `:1121`; `validateRepaymentTransactionType`/`validateNewRepaymentTransaction` `:1124-1125`; `assembleFrom` `:1145`; `createAndPersistPaymentDetail` `:1146`; `makeRepayment` `:1151-1153`. Guard after `:1145`, before `:1146`. Predicate (D4): `repaymentTransactionType==REPAYMENT && !isRecoveryRepayment && chargeRefundChargeType==null`.
- **D1 callers (predicate siblings):** `LoanRepaymentCommandHandler` (REPAYMENT,false → block), `LoanRecoveryPaymentCommandHandler` (recovery → exempt), `LoanChargeWritePlatformServiceImpl:337-339` (CHARGE_REFUND + "F"/"P" → exempt), `LoanGoodwillCreditCommandHandler` (GOODWILL_CREDIT → exempt), `LoanDownPaymentCommandHandler` (DOWN_PAYMENT → exempt), `makeGLIMLoanRepayment` self-invoke `:975` (REPAYMENT,false → block).
- **D2:** no schema change; blocked path must not reach `makeRepayment`.
- **D3/D4/D6/D7:** as above.
- **D5:** `LoanRepaymentImportHandler.java:128-132` `loanRepaymentTransaction` → reaches guard → exempt via origin (CP-08).
- **D8:** V5.

### CP-05 — Customer account-transfer guard (REQ-001-05, AC-05, D5)

- **D1:** `create` `:102`; `createAndPersistPaymentDetail` `:120`; source assembly inside branches (`:132` savings, `:159` savings, `:190` loan); `transferFunds` `:285` is the shared writer called by HTTP (`create`) **and** many system schedulers/tasklets. Guard **`create`** (customer command path) so system tasklets that call `transferFunds` directly are structurally bypassed.
- **D5 predicate:** evaluate **source debit account** owner; exempt `fromAccountType==LOAN` (loan→savings refund). Destination-owner never decides.
- **D2:** `m_account_transfer*` untouched on block.
- **D4:** same.
- **D5 bypass enumeration:** system `transferFunds` callers (exempt, not through `create`): `TransferInterestToSavingsTasklet.java:50`, `ExecuteStandingInstructionsTasklet.java:136`, `TransferFeeChargeForLoansTasklet.java:119`, `DepositAccountDomainServiceJpa.java:227,304,389,477,533`, `DepositAccountWritePlatformServiceJpaRepositoryImpl.java:177,281`, `GuarantorDomainServiceImpl.java:275`, `LoanChargeWritePlatformServiceImpl.java:690`, `LoanWritePlatformServiceJpaRepositoryImpl.java:467,509,862,1756`.
- **D6:** `/batch` transfer `CreateAccountTransferCommandStrategy.java` → reaches `create` → must be exempt (CP-08).
- **D8:** V6.

### CP-06 — Dedicated exception + top-level error mapper (REQ-001-08, AC-08, D8)

- **D3 (core of this CP):** generic path `PlatformDomainRuleExceptionMapper.toResponse` `:36-47` calls `ApiGlobalErrorResponse.domainRuleViolation`, which hard-codes the **top-level** code `"validation.msg.domain.rule.violation"` (`ApiGlobalErrorResponse.java:139`) with 403. A dedicated exception + dedicated registered mapper (`@Provider @Component`, same pattern `:30-33`) must emit top-level `error.msg.client.credential.expired`, keep 403, generic message, no `documentKey`/expiry/type/issuer (AC-08.3), no stack/SQL/class names (AC-08.2). Other exceptions stay on the legacy mapper.
- **D1:** throw site is the guard (CP-02..05); must be before any business write.
- **D2:** error path may still persist command-audit row (D15); no business row.
- **D4:** exception class lives in `fineract-core` (provider depends on core) or custom module; mapper registered as a JAX-RS provider.
- **D5:** n/a (contract, not bypass).
- **D6:** none.
- **D7:** mapper has no module exemption (not `:custom:acme:`).
- **D8:** V11 asserts top-level placement and no PII.

### CP-07 — Config surface + auto-config wiring (REQ-001-07, AC-07, D7)

- **D6 (core of this CP):** `@ConfigurationProperties` keys `abnk.credential-expiry.enabled` (default true), `.grace-days` (0), `.document-types` (empty); independent gating; fail-fast validation naming property+value. Existing precedent `@ConditionalOnProperty("abnk.localization.enabled")` at `AbnkLocalizationAutoConfiguration.java:27-28`; registration file `...AutoConfiguration.imports:1`. `@Bean` ripple: check no manual `new` of the guarded services (they are Spring beans; grep of service class names in `*Configuration` — none in `custom/abnk` today).
- **D4:** new bean wiring in `custom:abnk:localization:identity`; add deps to `identity/dependencies.gradle:20` (currently empty), register via `starter`.
- **D1:** disabled path must be a true zero-lookup short-circuit (D12) before any repository call.
- **D2:** no DB `c_configuration` seed (D7) → no table change.
- **D3/D5/D7/D8:** config tests V9/V10; D16 build gates.

### CP-08 — Import / batch / system-origin exemption carrier (D6, D3; AC-06)

- **D5 (core of this CP):** origin carrier must be a thread-local set at entry and cleared in `finally`. Existing precedent for init/finally cleanup: `BulkImportEventListener.onApplicationEvent` `:51-104` (`ThreadLocalContextUtil.init(...)` `:53`, `finally { ThreadLocalContextUtil.reset(); }` `:103-104`). `ActionContext`/`ThreadLocalContextUtil` already model a thread-local "action context" with `DEFAULT` vs `COB` and `getActionContext()` (`ThreadLocalContextUtil.java:94-107`; `ActionContext.java:22-30`) — natural carrier. Set origin at import entry (`BulkImportEventListener:51`) and `/batch` entry (`BatchApiResource.java:97-106`); must cover both without-enclosing and enclosing-transaction batch paths (`:105-106`).
- **D5 exempt flows (must not block):** interest posting `SavingsAccountPostInterestServiceImpl.postInterest` `:46-70` (does not call guarded methods); charge payment `LoanAccountDomainServiceJpa.makeChargePayment` `:386`; system `transferFunds` callers (list under CP-05); COB tasklets.
- **D1:** pooled-thread leak prevention is the risk; `finally` clear is mandatory.
- **D2:** no rows written by exemption mechanism itself.
- **D3/D4/D6/D7/D8:** n/a beyond wiring/tests; V7/V8.

### CP-09 — Gateway transfer error-contract passthrough (REQ-001-05/08)

- **D3 (core):** `TransferService.executeTransfer` `:144-157` converts a downstream non-5xx to gateway **400** via `badRequest(...)` `:153-154` using `LoanController.downstreamMessage` (`LoanController.java:252-262`) — this drops the top-level code and yields 400 not 403. Must special-case `error.msg.client.credential.expired` and return 403 with that code (`:227-230` builder). `TransferController` otherwise forces a customer-context 403 (`:52-55`) and input 400s (`:56-61`).
- **D1:** gateway calls Fineract withdrawal first (`:146`); if blocked, deposit leg never issued → both legs not posted (D5).
- **D2:** gateway keeps its idempotency cache (`TransferService.java:78-82`); a blocked attempt must not poison the key such that a corrected retry fails (D15).
- **D4:** gateway is a separate repo (no fineract module edge).
- **D5:** gateway transfer is customer-initiated → must be blocked; loan→savings refund not exposed here.
- **D6:** gateway has no credential-expiry switch; it inherits Fineract's enabled flag by behaviour. Keep gateway switch-free to avoid a second source of truth (D7 is Fineract-side).
- **D7:** gateway module `build.gradle:63-64` defines only the `test` task (no checkstyle/spotbugs) → minimal gate obligation.
- **D8:** V6; existing `TransferControllerTest.insufficientBalanceYields400WithDownstreamMessage` `:247-260` documents the current 403→400 conversion that must be split.

### CP-10 — Gateway fixed-deposit funding withdrawal error-contract (REQ-001-03/08)

- **D3 (core):** `SavingsController.withdrawFromSource` `:135-147` maps a non-2xx withdrawal to `IllegalStateException` `:145-146`, which `CustomerChannelAdvice.downstreamFailure` `:16-21` turns into **502 Bad Gateway** → violates AC-08.1 "never 5xx" and AC-03.1. Must surface 403 + `error.msg.client.credential.expired` for this case.
- **D1:** source withdrawal is `command=withdrawal` on `/savingsaccounts/{id}/transactions` `:139-147` → reaches CP-03 guard.
- **D2:** gateway orchestration (`:124-133`) already activated the FD account before withdrawal; on block it must not leave an activated FD with no funding — **compensation/ordering watch-item** (relates to D13? no; relates to D15/tx). Flagged in §6.
- **D4/D5/D6/D7/D8:** as CP-09; V4.

---

## Appendix B — Completed `spec/s3-regression-checklist.md` (CK-01…CK-16)

Mode: **use-aos=off**. Evidence cells cite `rg`/`grep` pattern or `file:line` — no ontology ids (per checklist rule 8/15).

| ID | Category | Result | use-aos=off evidence |
|----|----------|--------|----------------------|
| CK-01 | Evaluator determinism & business-date semantics | **PASS** | Business date via `DateUtils.getBusinessLocalDate()` → `ThreadLocalContextUtil.getBusinessDate()` (`fineract-core/.../DateUtils.java:238-239`; `ThreadLocalContextUtil.java:94-96`). AC-01.1/01.2/01.3 boundary (strictly-before blocks, equal allows, null allows) = D1. `rg -n "getBusinessLocalDate\|LocalDate\.now\|plusDays"` over fineract shows no `LocalDate.now()` on the authoritative path. Side-effect-free: evaluator is read-only (no repo save); proven by design + V2. |
| CK-02 | Repository read path / getters / projection / PII | **PASS** | `ClientIdentifier` exposes only `documentKey()`/`documentTypeId()` (`ClientIdentifier.java:149,153`) — no expiry/status getter; `ClientIdentifierRepository.java:23` has no finder → a **projection** is required (D10). Active status = code `200` (`ClientIdentifierStatus.java:30`, D17). Projection selects only id/documentType/expiry/status (no `document_key`). Existing `ClientIdentifierData` (`fineract-provider/.../client/data/ClientIdentifierData.java:42`) exposes `documentKey` → **not** reused (D10). |
| CK-03 | Module dependency direction / SPI / cycles | **PASS** (source-only both modes) | `fineract-provider/dependencies.gradle:27` (core), `:47-48` (`:custom:abnk:localization:starter`); `starter/dependencies.gradle:21` (`:custom:abnk:localization:identity`). Provider may depend on custom starter; custom identity may depend on core (add to `identity/dependencies.gradle:20`). `fineract-core` does not depend on custom → no cycle (D9). |
| CK-04 | Write-flow interception point / predicate / anchors | **PASS** | Per-flow rows (service/assembly/guard/first-write): deposit `:281/:289/:295→:307/:310`; withdrawal `:354/:372/:377→:368/:388`; forceWithdrawal `:419/:437/:442→:433/:454` (**separate method**, D2); loan `:1121/:1145/:1146→/:1151` (predicate D4); transfer `create` `:102/:132,159,190/:120→/:285` (predicate D5). All anchors re-verified with `grep -n` against `7b896ad631`. |
| CK-05 | Config surface & fail-fast validation | **PASS** | Precedent `@ConditionalOnProperty("abnk.localization.enabled")` (`AbnkLocalizationAutoConfiguration.java:27-28`). Plan: `@ConfigurationProperties` prefix `abnk.credential-expiry` keys enabled/grace-days/document-types, defaults true/0/empty (D7); disabled = short-circuit before any read (D12). `rg -n "@ConfigurationProperties\|@ConditionalOn"` over `custom/abnk` yields only the starter conditional today (no existing properties class) → new class required. |
| CK-06 | Auto-config registration & `@Bean` ripple | **PASS** | `...AutoConfiguration.imports:1` registers `AbnkLocalizationAutoConfiguration`; starter depends on identity (`starter/dependencies.gradle:21`). No manual `new`/`@Bean` construction of `SavingsAccountWritePlatformServiceJpaRepositoryImpl`/`LoanWritePlatformServiceJpaRepositoryImpl`/`AccountTransfersWritePlatformServiceImpl` (Spring `@Service`/constructor injection) — grep of class names in `*Configuration.java` returns none. New module deps to add at `identity/dependencies.gradle:20`. |
| CK-07 | Bulk-import / system-origin bypass | **PASS** (source-only both modes; full caller list present) | Import reaches guards: `SavingsTransactionImportHandler.java:137-148` (withdrawal/deposit), `LoanRepaymentImportHandler.java:128-132` (loan repayment). Carrier precedent: `BulkImportEventListener.java:51-104` (`init` `:53`, `finally reset()` `:103-104`). `/batch`: `BatchApiResource.java:97-106` + `SavingsAccountTransactionCommandStrategy.java:44-57`. Full caller list = false-block table (Appendix D). D6. |
| CK-08 | Dedicated exception + top-level error mapper | **PASS** (source-only both modes) | Generic path hard-codes top-level `validation.msg.domain.rule.violation` at `ApiGlobalErrorResponse.java:139` via `PlatformDomainRuleExceptionMapper.java:36-47` (403). AC-08 requires top-level `error.msg.client.credential.expired` (D8) → dedicated exception + dedicated `@Provider @Component` mapper required; other exceptions stay on legacy mapper. Test point V11. |
| CK-09 | Documentation & externalized defaults | **PASS** | D7 keys must be documented with type/default/allowed values/env mapping/rollout+rollback (AC-07.3). Planned doc path recorded for S4; `rg -n "@ConfigurationProperties\|\.properties"` in `custom/abnk` shows no shipped property file today → doc+defaults are net-new deliverables. |
| CK-10 | Test coverage: existing gaps + new AC cases | **PASS** | Existing: `fineract-provider/src/test/.../savings/service/SavingsAccountWritePlatformServiceJpaRepositoryImplTest.java` (savings write) and `.../loanaccount/service/LoanWritePlatformServiceJpaRepositoryImplTest.java` (loan write) exist; gateway `TransferControllerTest.java` (e.g. `:247-260` asserts 403→400 today). AC→case map in §7. Gaps: no credential-expiry tests, no top-level-code assertion, no import-vs-API test, no feature-off test — all net-new (V1–V12). |
| CK-11 | Build quality gates | **PASS** (source-only both modes) | `build.gradle:462-464` applies checkstyle/spotbugs; `:603` disables Checkstyle only for `:custom:acme:`; `:827` disables SpotBugs only for `:custom:acme:`; Spotless + license header at `:531-568` (`licenseHeader(...)`). `custom/abnk` is **not** exempt → D16 obligations apply. Gateway `channels/gateway/build.gradle:63-64` only configures `test` (no checkstyle/spotbugs). |
| CK-12 | Group/GL (`clientId == null`) & unknown-client fail-open | **PASS** | Existing null-aware client/group check `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:997-1010`; client id source `SavingsAccount.clientId()`/`getClient()` `:1965,2158`; loan `Loan.getClientId()` `fineract-loan/.../loanaccount/domain/Loan.java:1128` (used in result builders, e.g. `LoanWritePlatformServiceJpaRepositoryImpl.java:945`). Guard must skip when null/unresolved (D13); test V12. |
| CK-13 | Read-replica / isolation / transaction visibility | **PASS** | Guard read is inside the `@Transactional` guarded method (e.g. `deposit` annotation `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:279`; loan `:1119`; transfer `:100`). No read-replica routing evidence found (`rg -n "@Transactional\|readOnly\|@Qualifier\|DataSource"` over the guarded services shows default single-datasource JPA); a blocked throw rolls back the write transaction. Isolation/rollback statement tied to AC-02..05. |
| CK-14 | Idempotency / retry / audit persistence on error path | **PASS** (with watch-item O2) | Pipeline: idempotency check `SynchronousCommandProcessingService.java:133`→`exceptionWhenTheRequestAlreadyProcessed :241-260`; initial save `:138-140`; error persist `persistFinalErrorResult :213-233` (audit row allowed by D15, business rows absent). Guard runs inside handler (after `saveInitial`) → D15 requires corrected-retry not poisoned; O2 tracks the ERROR-state retry risk. |
| CK-15 | Out-of-scope flow list (explicit non-impacts) | **PASS** | Interest posting `SavingsAccountPostInterestServiceImpl.postInterest:46-70` does not call guarded methods → does not reach. Charge payment `LoanAccountDomainServiceJpa.makeChargePayment:386`. System transfers `transferFunds` callers (list CP-05) bypass `create`. Read-only login/statements untouched (no guard). D3/D14. |
| CK-16 | Reverse enumeration of ALL callers (false-block table) | **PASS** | See Appendix D (one row per caller, blocked/exempt, `file:line`, deciding D#). `rg` cross-check patterns: `rg -n "\.deposit\(|\.withdrawal\(|forceWithdrawal|makeLoanRepayment|makeLoanRepaymentWithChargeRefundChargeType|\.transferFunds\(" --glob '*.java'`. Overload note: `deposit`/`withdrawal` appear as both `SavingsAccountWritePlatformService` methods and `SavingsAccount.deposit/withdrawal` domain helpers — attributed by receiver type in the table. |

Checklist summary: **CK-01..CK-16 all PASS**; 0 N/A; 0 blank.

---

## Appendix C — Cross-cutting matrix (rows D1–D8 × columns CP-01..CP-10)

| Dimension \ CP | CP-01 Evaluator | CP-02 Deposit | CP-03 Withdraw/Force | CP-04 Loan repay | CP-05 Transfer | CP-06 Error mapper | CP-07 Config | CP-08 Bypass carrier | CP-09 GW transfer | CP-10 GW FD-withdraw |
|---|---|---|---|---|---|---|---|---|---|---|
| **D1** Call-chain interception | evaluator called by guards; `DateUtils.java:238-239` | `:281/289/295→307/310` | `:354/372/377→368/388`; force `:419/437/442→433/454` | `:1121/1145/1146→1151` | `:102/132/120→285` | throw site = guard; mapper `PlatformDomainRuleExceptionMapper.java:36-47` | disabled short-circuit (D12) | import `SavingsTransactionImportHandler:137-148`; batch `BatchApiResource:97-106` | `TransferService:144-157`; blocked withdrawal before deposit | `SavingsController:135-147` → withdrawal |
| **D2** Data lines/FK/migrations | read `m_client_identifier` `ClientIdentifier:40-63`; `0248:27-28` | no schema; write at `:313` unreachable on block | write at `:391/:457` unreachable | write at `:1151` unreachable | writes `:285` unreachable | audit row allowed `SynchronousCommandProcessingService:213-233` (D15) | no DB seed (D7) | carrier writes no row | gateway idempotency cache `TransferService:78-82` | FD activation ordering watch-item O1/§6 |
| **D3** Interface + contract landing | N/A (no HTTP) | 403+top-level via CP-06 | same | same | same | **core**: `ApiGlobalErrorResponse:139` hard-code replaced; 403 | N/A | N/A | **core**: currently 400 `TransferService:153-154` → must 403+code | **core**: currently 502 `SavingsController:145`→`CustomerChannelAdvice:18` → must 403+code |
| **D4** Module dep/SPI | port in core/provided dep; impl `identity`; `provider/dependencies.gradle:27,48`; `starter/dependencies.gradle:21` | same | same | same | same | exception in core | add `identity/dependencies.gradle:20` | n/a | separate repo (no module edge) | separate repo |
| **D5** Bypass/exclusion | fail-open D13 | import exempt D6 | import + FD-funding customer-blocked | recovery/refund/down/goodwill exempt D4 | system `transferFunds` bypass; refund exempt D5 | n/a | disabled bypass D12 | carrier set/clear `BulkImportEventListener:51-104` | cache not poisoned D15 | FD ordering O1 |
| **D6** Config/wiring/auto-config | bean from auto-config | gated `enabled` (D7) | gated | gated | gated | n/a | `AbnkLocalizationAutoConfiguration:27-28`; `.imports:1` | origin carrier (thread-local) | no gateway switch | no gateway switch |
| **D7** Build gates + tests | custom/abnk not exempt `build.gradle:603,827,568` (D16) | extend savings unit test | extend savings unit test | extend loan unit test | integration transfer test | mapper unit test V11 | config fail-fast test V10 | import/batch test V8 | `TransferControllerTest:247-260` | gateway test |
| **D8** Verification plan (AC/D#) | V1/V2/V12 (AC-01, D1/D10/D13) | V3/V9 (AC-02) | V4 (AC-03) | V5 (AC-04/D4) | V6 (AC-05/D5) | V11 (AC-08/D8) | V9/V10 (AC-07/D7) | V7/V8 (AC-06/D6) | V6/V11 (AC-05/08) | V4/V11 (AC-03/08) |

No blank cell. Every cell is evidence or an explicit N/A with reason.

---

## Appendix D — Reverse-enumeration false-block risk table (one row per caller)

`rg` cross-check used: `rg -n "\.deposit\(|\.withdrawal\(|forceWithdrawal|makeLoanRepayment|makeLoanRepaymentWithChargeRefundChargeType|\.transferFunds\(" --glob '*.java'` (guarded-method names across the repo), then each hit classified. Overload note: `SavingsAccount.deposit/withdrawal` (domain helpers) are distinct from the `SavingsAccountWritePlatformService` methods; attributed by receiver.

| Caller (FQN / file) | Guarded method | Entry type | Reaches guard? | Blocked / exempt | Evidence (`file:line`) | Deciding D# |
|---|---|---|---|---|---|---|
| `SavingsAccountTransactionsApiResource.transaction` (command=deposit) | `deposit` | HTTP resource | yes | **blocked** | `SavingsAccountTransactionsApiResource.java:314,320`; `DepositSavingsAccountCommandHandler.java:40` | D2 |
| `DepositSavingsAccountCommandHandler` | `deposit` | command handler (HTTP) | yes | **blocked** | `DepositSavingsAccountCommandHandler.java:40` | D2 |
| `gsimDeposit` (self-invokes `deposit`) | `deposit` | HTTP command (group savings) | yes | **blocked** (customer-initiated deposit) | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:266-277` (`:273`) | D2 |
| `SavingsTransactionImportHandler` (Deposit rows) | `deposit` | bulk import | yes | **exempt** (origin carrier) | `SavingsTransactionImportHandler.java:143-148`; `BulkImportEventListener.java:51-104` | D6 |
| `/batch` `SavingsAccountTransactionCommandStrategy` (deposit) | `deposit` | batch | yes | **exempt** (origin carrier) | `SavingsAccountTransactionCommandStrategy.java:44-57`; `BatchApiResource.java:97-106` | D6 |
| `SavingsAccountTransactionsApiResource.transaction` (command=withdrawal) | `withdrawal` | HTTP resource | yes | **blocked** | `SavingsAccountTransactionsApiResource.java:316,320` | D2 |
| `WithdrawSavingsAccountCommandHandler` | `withdrawal` | command handler | yes | **blocked** | `WithdrawSavingsAccountCommandHandler.java:40` | D2 |
| `SavingsController.withdrawFromSource` (FD funding) | `withdrawal` (command) | gateway HTTP orchestration | yes | **blocked** (customer-initiated) | `SavingsController.java:135-147` | D2, D8 |
| `TransferService.postTransaction(command=withdrawal)` | `withdrawal` (command) | gateway HTTP orchestration | yes | **blocked** (debit leg) | `TransferService.java:146-157,210-224` | D2, D5 |
| `SavingsTransactionImportHandler` (Withdrawal rows) | `withdrawal` | bulk import | yes | **exempt** | `SavingsTransactionImportHandler.java:137-142` | D6 |
| `SavingsAccountTransactionsApiResource.transaction` (command=force-withdrawal) | `forceWithdrawal` | HTTP resource | yes | **blocked** | `SavingsAccountTransactionsApiResource.java:317`; `ForceWithdrawalSavingsAccountCommandHandler.java:40` | D2 (force variant) |
| `LoanRepaymentCommandHandler` | `makeLoanRepayment`/`...ChargeRefundChargeType` | command handler (HTTP) | yes | **blocked** | `LoanRepaymentCommandHandler.java:44-48` | D4 |
| `makeGLIMLoanRepayment` (self-invoke) | `makeLoanRepayment` | HTTP command (group loan) | yes | **blocked** (REPAYMENT, not recovery) | `LoanWritePlatformServiceJpaRepositoryImpl.java:975` | D2, D4 |
| `LoanRecoveryPaymentCommandHandler` | `makeLoanRepayment` | command handler | yes | **exempt** (recovery) | `LoanRecoveryPaymentCommandHandler.java:40` (`isRecoveryRepayment=true`) | D4 |
| `LoanGoodwillCreditCommandHandler` | `makeLoanRepayment` | command handler | yes | **exempt** (GOODWILL_CREDIT) | `LoanGoodwillCreditCommandHandler.java:47` | D4 |
| `LoanDownPaymentCommandHandler` | `makeLoanRepayment` | command handler | yes | **exempt** (DOWN_PAYMENT) | `LoanDownPaymentCommandHandler.java:45` | D4 |
| `LoanChargeWritePlatformServiceImpl` (refund) | `makeLoanRepaymentWithChargeRefundChargeType` | internal service | yes | **exempt** (CHARGE_REFUND + "F"/"P") | `LoanChargeWritePlatformServiceImpl.java:337-339` | D4 |
| `LoanRepaymentImportHandler` | `makeLoanRepayment` | bulk import | yes | **exempt** (origin carrier) | `LoanRepaymentImportHandler.java:128-132` | D6 |
| `/batch` loan repayment (CreateTransactionLoan strategy → resource) | `makeLoanRepayment` | batch | yes | **exempt** (origin carrier) | `BatchApiResource.java:97-106`; `CreateTransactionLoanCommandStrategy.java` | D6 |
| `AccountTransfersApiResource.create` | `create` | HTTP resource | yes | **blocked** (Converted to `create` guard) | `AccountTransfersApiResource.java:92-96`; `CreateAccountTransferCommandHandler.java:42` | D2, D5 |
| `/batch` `CreateAccountTransferCommandStrategy` | `create` | batch | yes | **exempt** (origin carrier) | `CreateAccountTransferCommandStrategy.java`; `BatchApiResource.java:97-106` | D6 |
| `create` (savings→savings / savings→loan branch) | `create` | customer transfer | yes | **blocked** (source savings owner) | `AccountTransfersWritePlatformServiceImpl.java:132,159` | D5 |
| `create` (loan→savings branch) | `create` | refund transfer | yes | **exempt** | `AccountTransfersWritePlatformServiceImpl.java:190` | D5 |
| `TransferInterestToSavingsTasklet` | `transferFunds` (not `create`) | scheduler/COB | no (direct `transferFunds`, guard on `create`) | **exempt** | `TransferInterestToSavingsTasklet.java:50` | D3 |
| `ExecuteStandingInstructionsTasklet` | `transferFunds` | scheduler/standing instruction | no | **exempt** | `ExecuteStandingInstructionsTasklet.java:136` | D3 |
| `TransferFeeChargeForLoansTasklet` | `transferFunds` | scheduler/COB | no | **exempt** | `TransferFeeChargeForLoansTasklet.java:119` | D3 |
| `DepositAccountDomainServiceJpa` (maturity/disbursement) | `transferFunds` | internal/system | no | **exempt** | `DepositAccountDomainServiceJpa.java:227,304,389,477,533` | D3 |
| `DepositAccountWritePlatformServiceJpaRepositoryImpl` | `transferFunds` | internal/system | no | **exempt** | `DepositAccountWritePlatformServiceJpaRepositoryImpl.java:177,281` | D3 |
| `GuarantorDomainServiceImpl` | `transferFunds` | internal/system | no | **exempt** | `GuarantorDomainServiceImpl.java:275` | D3 |
| `LoanChargeWritePlatformServiceImpl` (transfer) | `transferFunds` | internal/system | no | **exempt** | `LoanChargeWritePlatformServiceImpl.java:690` | D3 |
| `LoanWritePlatformServiceJpaRepositoryImpl` (internal transfers) | `transferFunds` | internal/system | no | **exempt** | `LoanWritePlatformServiceJpaRepositoryImpl.java:467,509,862,1756` | D3 |
| Existing tests (`SavingsAccountWritePlatformServiceJpaRepositoryImplTest`, `LoanWritePlatformServiceJpaRepositoryImplTest`, `TransferControllerTest`) | — | test | n/a | **n/a (baseline)** | files cited in CK-10 | — |

No caller reaches a guard with no exemption while being system/non-customer; no customer-initiated caller is missing from the blocked set. (Watch: `gsimDeposit` and FD-funding/transfer are classified customer-initiated → blocked, consistent with D2.)

---

## Appendix E — Per-change-point D# mapping

| CP | Implements | Notes |
|---|---|---|
| CP-01 Evaluator/projection/port | **D1, D7, D10, D13, D17** (+ D9 for SPI) | predicate, business date, active status 200, fail-open, projection |
| CP-02 Deposit guard | **D2, D11, D12, D13, D15** | deposit in scope; before first write; feature-off bypass; fail-open; no partial business rows |
| CP-03 Withdrawal + force guard | **D2, D11, D12, D13, D15** | force variant explicitly in scope |
| CP-04 Loan repayment guard | **D4, D11, D12, D15** | REPAYMENT-only, recovery/refund exempt |
| CP-05 Transfer guard | **D2, D5, D11, D13, D15** | source-owner; refund exempt |
| CP-06 Exception + mapper | **D8** (+ D3 non-leak) | top-level `error.msg.client.credential.expired`, 403 |
| CP-07 Config + wiring | **D7, D9, D12, D16** | properties-only, independent gating, true bypass, build gates |
| CP-08 Bypass carrier | **D6, D3** | import/batch/system exemption, finally-clear |
| CP-09 Gateway transfer contract | **D5, D8, D15** | 403+code passthrough; idempotency not poisoned |
| CP-10 Gateway FD-withdraw contract | **D2, D8** | 403+code, never 5xx |

No CP contradicts any D#.

---

## Appendix F — Self-check record (content first, form second)

### (i) Content
- Every checklist row CK-01..CK-16 is **PASS** with evidence or N/A-with-reason: **all 16 PASS, 0 N/A, 0 blank**.
- Every cross-cutting matrix cell (D1–D8 × CP-01..CP-10) contains evidence or an explicit "N/A because …": **80/80 filled**.
- **Red-team question — "Which known key-point category did I not even look for?"**
  - I explicitly checked each category: determinism/business-date (CK-01), read path/PII (CK-02), module direction/SPI (CK-03), per-flow interception+predicate (CK-04), config fail-fast (CK-05), auto-config/`@Bean` ripple (CK-06), import/batch bypass (CK-07), dedicated mapper/top-level code (CK-08), docs/defaults (CK-09), test coverage (CK-10), build gates (CK-11), group/GL fail-open (CK-12), replica/isolation (CK-13), idempotency/audit (CK-14), exclusion list (CK-15), reverse caller enumeration (CK-16).
  - The category I initially under-weighted and then covered: **the gateway channel's error-contract conversion (CP-09/CP-10)** — the four mandatory flows are guarded in Fineract, but the gateway currently turns a blocked withdrawal into **400** (transfer) or **502** (FD funding), which breaks AC-03.1/05.1/08.1 if not fixed. I also flagged the **pre-assembly `m_payment_detail` write** (CK-04/D11) and the **idempotency ERROR-state retry** (CK-14/D15) as watch-items rather than assuming they are benign.
  - Residual blind spot honestly stated: pure static search can miss purely reflective/dynamic dispatch and Spring AOP; no reflective caller of the four guarded methods was found by `rg` in this checkout, but that is a limitation of the mode, not a proof of absence.

### (ii) Form
- Every CP maps to a code location (`file:line`) and to at least one `D#` (Appendix E). No ontology ids are cited (invalid in `use-aos=off`).
- Every `file:line` was re-verified against the current checkout at `7b896ad631` with `grep -n`/`sed -n` (e.g. `:281/:354/:419/:997`, `:982/:1121`, `:102/:285`, `:139`, `:238-239`, `:603/:827/:568`).
- Unsupported/speculative points are not asserted as facts; they are placed in §6 as watch-items mapped to an existing D#.

### (iii) Decisions
- Every CP names the `D#` it implements (Appendix E); no CP contradicts a binding decision; all §6 items are resolvable under an existing D#. **No new blocking clarification was raised** (none needed).

---

## Appendix G — Token accounting (D18)

Mode-required real usage was measured, not estimated:

```
$ bash /root/.config/opencode/skills/amazingbank-harness/scripts/token_usage.sh e268b800-a649-4668-acf2-9a93ee7b296d
TASK                                      INPUT    OUTPUT   THOUGHT      TOTAL  NOTE
e268b800-a649-4668-acf2-9a93ee7b296d          -         -         -          -  NO_USAGE_RECORD
```

- Task id checked: `e268b800-a649-4668-acf2-9a93ee7b296d` (this Worker B task, derived from `PWD`).
- Log glob: `/root/.alink/daemon-*.log`; log date checked: **2026-12-16**.
- Result: `NO_USAGE_RECORD` → per D18, `N/A` is permitted and is recorded here with the cited task id and log date. (The runtime logs one terminal-turn record per task; at the time of this report the terminal turn had not yet been flushed, so no record existed.)

---

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | Worker B (pure-AI baseline) | Initial B report generated at `7b896ad631` / `ad5f828f14b6`; awaiting developer review (human sign-off is owned by the PM and is not written here). |
