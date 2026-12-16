# Fineract / ABNK — Impact Analysis Report (Worker A, with-AOS, ON-DEMAND assist) — REQ-001 regen

> Regeneration run against the **CLEAN baseline** (`/tmp/fineract-clean` @ `7b896ad631`, `/tmp/abnk-clean` @ `ad5f828`).
> **This run tests the new Worker-A design:** AOS is used **on demand** (`scripts/aos_lookup.sh`, one cache-bound lookup at a time) at the **same** decision points where Worker B would run `rg`/source reads — it is **not** an extra pipeline and **not** a bulk "evidence pack".
> No `scripts/s3_evidence_pack.sh` was executed. Originals (`../S3-impact-*.md`, `../regen-S3-alink/*`, `../regen-S3-clean/*`) are untouched.

## Metadata

| Item | Value |
|------|-------|
| Analysis date | 2026-12-16 (regen, clean baseline) |
| Requirement | REQ-001 — Customer credential-expiry interception |
| Target repos (located by path) | `fineract` = `/tmp/fineract-clean` (primary); `abnk-system` = `/tmp/abnk-clean` (gateway, supplementary) |
| Project root (path) | `/home/user1/workspace` |
| AOS switch (use-aos) | **on — ON-DEMAND assist only** |
| Analysis method | **on-demand AOS assist (`aos_lookup.sh`); source-read budget below B.** Worker-B workflow first (`rg` + targeted source ranges); ONE `aos_lookup.sh` invocation only where static search cannot give a precise structural answer (reverse callers, method ids, table/FK). 20 cache-bound lookups (Appendix A). Crossed the **command bus** by targeted `rg` over `bulkimport/importhandler/**`, `batch/command/internal/**`, `job/**`, `collectionsheet/**`, `interoperation/**` (AOS `calledBy` cannot cross `applicationContext.getBean(…, NewCommandSourceHandler)`). |
| AOS snapshot (primary) | `2586b612-f8b5-4458-912b-48f0bfae88be` (fineract, status=complete, sourceVersion=head @ `7b896ad631`, 49,695 objects / 238,116 links) |
| AOS snapshot (gateway) | `b30ea43d-cd7d-443a-964f-b41f896b0dec` (abnk-system @ `ad5f828`, 326 objects / 1,191 links) — reference only; gateway facts are source-read (separate sourceId, not fused in one snapshot) |
| Code version | fineract `7b896ad631` (clean); abnk-system `ad5f828` (clean) |
| Worker variant | **A (with-AOS, on-demand)** |
| Change points | CP-01 evaluator + read projection + port/SPI · CP-02 savings deposit · CP-03 savings withdrawal + force · CP-04 loan repayment · CP-05 customer account transfer · CP-06 preserve valid/system/interest/charge/back-office · CP-07 config switch · CP-08 clean 403 error contract · **CP-09/CP-10 gateway error-contract passthrough (interface-chain extension, superset of B)** |

> Requirement scope, S1 exclusions/25 ACs and binding decisions D1–D18 were supplied by dispatch and treated as frozen. No `D#` added, changed, or contradicted. Clean baseline verified contamination-free: `rg -l "CredentialExpiry|CredentialIntercept|ClientCredential"` over `*.java` → **0/0/0**.

---

## 1. Change Scope & Functional Impact Analysis

| Change scope | Affected functional modules | Evidence grade | Evidence |
|---|---|---|---|
| **CP-01** Credential-expiry evaluator + read-only projection + port/SPI | `portfolio.client.domain` (read), `com.abnk.fineract.localization.identity` (new impl), `fineract-core` (port) | [code-confirmed] | `mtd:…ClientIdentifierRepository`; `ClientIdentifier.java:53-54` (status), `:60` (issuance), `:62-63` (expiry), getters `:149/:153` only; `DateUtils.java:238-239`; `ClientIdentifierStatus.java:30` (ACTIVE=200) |
| **CP-02** Savings **deposit** guard | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit` | [code-confirmed] | `mtd:…SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit(:Long:JsonCommand)` @ `:281`; `calledBy`=2 |
| **CP-03** Savings **withdrawal** + **force-withdrawal** guards | `.withdrawal`, `.forceWithdrawal` | [code-confirmed] | `mtd:….withdrawal(:Long:JsonCommand)` @ `:354` (`calledBy`=1); `mtd:….forceWithdrawal(:Long:JsonCommand)` @ `:419` (`calledBy`=1) — **two separate methods**, both in scope (D2) |
| **CP-04** Loan **repayment** guard | `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment(WithChargeRefundChargeType)` | [code-confirmed] | `mtd:….makeLoanRepayment(:LoanTransactionType:Long:JsonCommand:boolean)` @ `:982` → `:1121`; `calledBy`=5; predicate D4 |
| **CP-05** Customer **account-transfer** guard | `AccountTransfersWritePlatformServiceImpl.create` (**not** `transferFunds`) | [code-confirmed] | `mtd:….create(:JsonCommand)` @ `:102` (`calledBy`=1); `transferFunds` @ `:285` (`calledBy`=15, all system) |
| **CP-06** Preserve valid/system/interest/charge/back-office | interest posting, charge posting, COB tasklets, standing instructions, FD/RD maturity, back-office collection sheet | [code-confirmed] | interest `SavingsAccountPostInterestServiceImpl.postInterest:46-70` (no guarded call); system write path `transferFunds` (15 callers); collection sheet `makeLoanBulkRepayment:1171` → `makeRepayment:1217` (direct, not guarded); D3/D6/D14 |
| **CP-07** Config switch + auto-config wiring | `@ConfigurationProperties` in `custom/abnk` + `AbnkLocalizationAutoConfiguration` | [code-confirmed] | precedent `@ConditionalOnProperty("abnk.localization.enabled")` `AbnkLocalizationAutoConfiguration.java:27`; `.imports:1`; `starter/dependencies.gradle:21`; `identity/dependencies.gradle` empty |
| **CP-08** Clean 403 top-level error contract | dedicated exception + dedicated mapper + `ApiGlobalErrorResponse.create(...)` | [code-confirmed] | generic mapper `PlatformDomainRuleExceptionMapper.java:36-47` → `ApiGlobalErrorResponse:134-141` hard-codes top-level `validation.msg.domain.rule.violation` @ `:139` |
| **CP-09** Gateway transfer error-contract passthrough (extension) | `abnk-system` `TransferService` / `TransferController` | [code-confirmed] | `TransferService.java:144-157`; 4xx→**400** at `:153-154` |
| **CP-10** Gateway FD-funding withdrawal contract (extension) | `abnk-system` `SavingsController` + `CustomerChannelAdvice` | [code-confirmed] | `SavingsController.java:135-147` → `IllegalStateException:145` → `CustomerChannelAdvice.java:16-21` → **502** |

---

## 2. Data-Line Adjustment Impact Analysis

### 2.1 DB dark lines (no schema change; read-only projection)

| Affected table | Column/PK change | Related Mapper | Related entity | Evidence grade | Evidence |
|---|---|---|---|---|---|
| `m_client_identifier` (READ ONLY) | **none** — `status`, `issuance_date`, `expiry_date`, `document_type_id`, `client_id` already exist | none (JPA; repo has no `*Mapper.xml`) | `cls:…ClientIdentifier` | [code-confirmed] | `table:m_client_identifier`; `fkReferences`→`table:m_client`,`table:m_code_value`; `referencedBy`=**0**; `ClientIdentifier.java:53-54,60,62-63`; `0248_add_dates_to_client_identifier.xml:27-28` |
| `m_savings_account_transaction` | none (not written on blocked path) | none | `SavingsAccountTransaction` | [code-confirmed] | write sites `…JpaRepositoryImpl.java:313,391,457` reachable only after guard |
| `m_loan_transaction` | none (not written on blocked path) | none | `LoanTransaction` | [code-confirmed] | write `…LoanWritePlatformServiceJpaRepositoryImpl.java:1151` after guard |
| `m_account_transfer` / `m_account_transfer_transaction` | none (blocked → neither leg posts) | none | `AccountTransfer` | [code-confirmed] | `AccountTransfersWritePlatformServiceImpl.java:152,177,195,285` after guard |
| `m_payment_detail` (supporting row) | **written before assembly in 3 flows → D11 guard-ordering risk (O1)** | none | `PaymentDetail` | [code-confirmed] | `createAndPersistPaymentDetail` @ savings `:368,433`; transfer `:120` — precedes `assembleFrom` (`:372,:437`) / source assembly (`:132,:159`) |
| command audit (`m_portfolio_command_source`) | audit row permitted on error path | none | `CommandSource` | [code-confirmed] | `SynchronousCommandProcessingService` error persist (D15; CK-14 / O2) |

> S2 open-item note honoured: AOS `Table.columns` for `m_client_identifier` is stale (misses ALTER-added columns). Java entity `ClientIdentifier.java` + Liquibase `0248…xml:27-28` are authoritative; no DDL change is made by this requirement.

### 2.2 Data sync impact
None. No new table/column, no ETL/read-model/reporting surface. The evaluator adds a read-only projection query against `m_client_identifier`; nothing is synchronised downstream.

### 2.3 Data migration impact
None. `issuance_date`/`expiry_date` already exist (`0248…xml:27-28`); `status`/`active` are existing columns (`ClientIdentifier.java:53-54`). D1's "null expiry never expires" removes any need to backfill legacy null rows. No Liquibase changeset is added.

---

## 3. Interface Impact Analysis

| Interface name | Interface function name | Type | External systems | Impact analysis | Evidence |
|---|---|---|---|---|---|
| fineract `POST /savingsaccounts/{id}/transactions?command=deposit` | `SavingsAccountTransactionsApiResource.transaction` → `DepositSavingsAccountCommandHandler` | modify (behaviour) | none | Blocked for expired customer → 403 + top-level `error.msg.client.credential.expired`; no business row | `SavingsAccountTransactionsApiResource.java:314`; `DepositSavingsAccountCommandHandler.java:40` |
| fineract `…?command=withdrawal` / `…?command=force-withdrawal` | same resource → `WithdrawSavingsAccountCommandHandler` / `ForceWithdrawalSavingsAccountCommandHandler` | modify | none | Both normal and force variants blocked (D2) | `SavingsAccountTransactionsApiResource.java:316-317`; handlers `:40` |
| fineract `POST /loans/{id}/transactions?command=repayment` | `LoanTransactionsApiResource` → `LoanRepaymentCommandHandler` | modify | none | Block only REPAYMENT, not recovery/refund/down/goodwill (D4) | `LoanTransactionsApiResource.java:579`; `LoanRepaymentCommandHandler.java:47` |
| fineract `POST /accounttransfers` | `AccountTransfersApiResource.create` → `CreateAccountTransferCommandHandler` | modify | none | Block customer transfer on **source (debit) owner** expiry; neither leg posts (D5) | `AccountTransfersApiResource.java:92-96`; `AccountTransfersWritePlatformServiceImpl.java:102` |
| **gateway** `POST /abnk/api/v1/accounts/{id}/transfer` | `TransferController.transfer` → `TransferService` | **modify (contract defect)** | Fineract core | Currently downstream 4xx (including 403) reshaped to **400** and drops the code (`TransferService.java:153-154`); must special-case `error.msg.client.credential.expired` → 403 + code (CP-09) | `TransferService.java:144-157` |
| **gateway** `POST /abnk/api/v1/savings` (FD funding) | `SavingsController.openFixedDeposit` → `withdrawFromSource` | modify | Fineract core | Blocked source withdrawal currently surfaces as **502** (`IllegalStateException:145`→advice `:16-21`), violating AC-08.1 "never 5xx"; must be 403 + code (CP-10) | `SavingsController.java:135-147`; `CustomerChannelAdvice.java:16-21` |
| fineract `POST /batch` | `BatchApiResource.handleBatchRequests` | exempt (D6) | none | Batch reaches same command handlers; carries an exempt origin carrier | batch strategies; `BulkImportEventListener` precedent |
| fineract bulk-import endpoints | `…bulkimport/.../ImportHandler` | exempt (D6) | file upload | Import reaches same guarded methods via the command bus; carries an exempt origin carrier | `SavingsTransactionImportHandler:137-148`; `LoanRepaymentImportHandler:128-132`; `LoanImportHandler:464-474` |

> No contract **signature** change; only an **additive** top-level error code `error.msg.client.credential.expired` (403). Gateway CP-09/CP-10 are behavioural contract **fixes** so that code/status survive the channel. Contract freeze belongs to `/api-design` (S4).

---

## 4. Call-Chain Evidence Table (AOS `calledBy` snapshot `2586b612` + command-bus cross-check)

| Direction | Level | Object (ID / FQN) | Description | Evidence grade | Evidence |
|---|---|---|---|---|---|
| Upstream | 1 | `DepositSavingsAccountCommandHandler.processCommand` | deposit command entry (HTTP/batch) | [AOS-confirmed] | `calledBy deposit` raw_count=2; `mtd:…DepositSavingsAccountCommandHandler.processCommand(:JsonCommand)` |
| Upstream | 1 | `gsimDeposit` → `deposit` (self, `:273`) | GSIM group deposit (customer-initiated) | [code-confirmed] | `mtd:…gsimDeposit(:Long:JsonCommand)`; `:268-277` |
| Upstream | 1 | `WithdrawSavingsAccountCommandHandler.processCommand` | withdrawal entry | [AOS-confirmed] | `calledBy withdrawal` raw_count=1 |
| Upstream | 1 | `ForceWithdrawalSavingsAccountCommandHandler.processCommand` | force-withdrawal entry | [AOS-confirmed] | `calledBy forceWithdrawal` raw_count=1 |
| Upstream | 1 | `LoanRepaymentCommandHandler` / `LoanRecoveryPaymentCommandHandler` / `LoanGoodwillCreditCommandHandler` / `LoanDownPaymentCommandHandler` / `makeGLIMLoanRepayment` | repayment-path callers | [AOS-confirmed] | `calledBy makeLoanRepayment` raw_count=5 |
| Upstream | 1 | `LoanChargeWritePlatformServiceImpl.loanChargeRefund` | charge-refund caller of `…ChargeRefundChargeType` | [AOS-confirmed] | `calledBy …ChargeRefundChargeType` raw_count=2 (`:334-339`) |
| Upstream | 1 | `CreateAccountTransferCommandHandler.processCommand` | customer transfer entry | [AOS-confirmed] | `calledBy create` raw_count=1 |
| Upstream | 1 | **15 callers of `transferFunds(:AccountTransferDTO)`** — system/COB/FD/RD/guarantor/charge/disbursal/activate | shared writer; **must stay exempt** | [AOS-confirmed] | `calledBy transferFunds` raw_count=15 |
| Upstream | 0 (above bus) | `SavingsTransactionImportHandler`, `LoanRepaymentImportHandler`, `LoanImportHandler` | bulk-import reaches guards via `logCommandSource` → `getBean` | [code-confirmed] | `SavingsTransactionImportHandler.java:137-148`; `LoanRepaymentImportHandler.java:128-132`; `LoanImportHandler.java:464-474` |
| Upstream | 0 (above bus) | `/batch` `SavingsAccountTransactionCommandStrategy`, `CreateTransactionLoanCommandStrategy`, `CreateAccountTransferCommandStrategy` | batch reaches guards via resources | [code-confirmed] | strategies `:52-53` / `:81` / `:55` |
| Upstream | 0 (above bus) | `InteropServiceImpl.loanRepayment` | interop reaches repayment guard (out-of-scope channel, D14) | [code-confirmed] | `InteropServiceImpl.java:540-548` |
| Downstream | 1 | `SavingsAccountDomainServiceJpa.handleDeposit/handleWithdrawal` | first business mutation after guard | [code-confirmed] | savings service `:310,:388,:454` |
| Downstream | 1 | `LoanAccountDomainServiceJpa.makeRepayment` | loan write after guard | [code-confirmed] | loan service `:1151` |
| Downstream | 1 | `AccountTransfersWritePlatformServiceImpl.transferFunds` | shared transfer writer (blocked calls never reach) | [AOS-confirmed] | `:285` |
| Downstream | 1 | `PlatformDomainRuleExceptionMapper` → `ApiGlobalErrorResponse.domainRuleViolation` | current generic 403 path hard-codes top-level code | [code-confirmed] | mapper `:36-47`; envelope `:134-141` |

**Why the guard sits on `deposit`/`withdrawal`/`forceWithdrawal`/`makeLoanRepayment…`/`create`, not on `transferFunds`:** `transferFunds` is a shared writer reached by **15** system/COB callers (standing instructions, FD/RD closure & maturity, guarantor, charge, disbursal, RD/FD activation). Guarding it would false-block those (D3/D6). The guard is placed on the customer command methods; system flows that call `transferFunds` directly are structurally bypassed.

**Command-bus boundary (the previous-A miss, now closed):** `calledBy` stops at `*CommandHandler.processCommand` because dispatch is `CommandHandlerProvider.getHandler(...)` → `applicationContext.getBean(beanName, NewCommandSourceHandler.class).processCommand(...)`. Everything above the bus (HTTP resources, **bulk-import handlers**, `/batch` strategies, interop, schedulers) has no static inbound edge to `processCommand`. This report therefore enumerates those callers with a **targeted `rg` cross-check** (Appendix D), not by `calledBy` alone.

---

## 5. Changed-File Impact List (for review before S4/S5/S6)

| File | Change type (new/modify/delete) | Impact reason | Evidence |
|---|---|---|---|
| `fineract-core/.../portfolio/client/domain/` (new projection + port interface) | new | read-only predicate port reachable without cycle (D9/D10) | module edges §matrix D4 |
| `fineract-core/.../portfolio/client/domain/ClientIdentifierRepository.java` (or a new projection repo) | modify | add read-only projection (`identifierId, documentType, expiryDate, status`), no `document_key` (D10/D17) | `ClientIdentifierRepository.java:23` (no behaviour today) |
| `custom/abnk/localization/identity/...` (evaluator impl, projection use, properties) | new | ABNK impl of the port + config | `identity/dependencies.gradle` empty; `starter/dependencies.gradle:21` |
| `custom/abnk/localization/identity/dependencies.gradle` | modify | add `implementation(project(':fineract-core'))` (and needed deps) | `:20` (empty `dependencies{}`) |
| `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | modify | guard `deposit`(:281), `withdrawal`(:354), `forceWithdrawal`(:419) before first business write (D11) | §CK-04 |
| `LoanWritePlatformServiceJpaRepositoryImpl.java` | modify | guard repayment path `:1121` with D4 predicate | §CK-04 |
| `AccountTransfersWritePlatformServiceImpl.java` | modify | guard `create(:102)` on source owner (D5); **not** `transferFunds(:285)` | §CK-04 |
| new `CredentialExpiredException` + dedicated mapper | new | top-level `error.msg.client.credential.expired`, 403 (D8) | generic mapper `:36-47`; envelope `:139` |
| `custom/abnk/localization/starter/.../AbnkLocalizationAutoConfiguration.java` (+ possibly new auto-config) | modify | register feature beans under independent condition (D7) | `:25-27` |
| `custom/abnk/localization/starter/src/main/resources/META-INF/spring/…AutoConfiguration.imports` | modify (only if a new auto-config class is added) | registration | `:1` |
| `fineract-provider/.../infrastructure/bulkimport/service/BulkImportEventListener.java` | modify | set/clear command-origin exemption in `finally` (D6) | `:53`, `:103-104` |
| `fineract-provider/.../batch/api/BatchApiResource.java` (or batch service) | modify | set/clear command-origin exemption for `/batch` (D6) | batch dispatch |
| `fineract-provider/.../interoperation/service/InteropServiceImpl.java` | modify (decide) | interop repayment reaches guard — exempt per D14 or accept block (watch O7) | `:540-548` |
| **gateway** `channels/gateway/.../transfer/TransferService.java` | modify | pass through 403 + `error.msg.client.credential.expired` instead of 400 (CP-09) | `:144-157` |
| **gateway** `channels/gateway/.../customer/SavingsController.java` | modify | do not convert blocked FD-funding withdrawal into 502; surface 403 + code (CP-10) | `:135-147` |
| **gateway** `channels/gateway/.../customer/CustomerChannelAdvice.java` | modify (likely) | `IllegalStateException`→502 must not swallow the credential-expiry contract | `:16-21` |
| Tests (fineract `fineract-provider/src/test/...`; gateway `channels/gateway/src/test/...`) | add | AC coverage + bypass + fail-open + feature-off (D8) | §7; existing tests CK-10 |

---

## 6. Open-Item List and Clarification Questions

All items below are governed by an existing binding `D#`; they are implementation watch-items for S4/S6, **not** requests to change a decision. No genuinely-new blocking clarification was found.

| # | Open item | Existing evidence | Candidate answers | Impact triad (object/degree/scope) | Clarification question |
|---|---|---|---|---|---|
| O1 | In `withdrawal`/`forceWithdrawal`/`create`, the supporting `m_payment_detail` row is written **before** the account is assembled, so a guard "after assembly, before first write" must move assembly above the payment-detail persist | savings `:368,372` / `:433,437`; transfer `:120,132` | Reorder: assemble source account → guard → `createAndPersistPaymentDetail`; prove "no business rows on rejection" (D11) | object: 3 flows / degree: ordering / scope: savings+transfer | none — D11 already mandates it |
| O2 | Idempotency state on the error path (`CommandSource.status=ERROR`); corrected retry semantics | `SynchronousCommandProcessingService` (D15 refined by D20: keep non-null idempotency key) | Corrected retry uses a fresh key; same-key replay is intentionally idempotent | object: command pipeline / degree: retry | none — D15/D20 |
| O3 | Gateway has a display-only business-date helper that can fall back to `LocalDate.now()` | `IdentityController.java:67-85` | Keep authoritative predicate in Fineract (`DateUtils.getBusinessLocalDate()`); gateway helper never decides blocking | object: gateway / degree: determinism | none — D1/AC-01.4 |
| O4 | Gateway transfer currently converts downstream `403` into `400` and drops the code | `TransferService.java:153-154`; `TransferControllerTest.java:248,257` | Special-case `error.msg.client.credential.expired` → 403 + code; keep other 4xx mapping untouched | object: gateway transfer / degree: contract | none — D8/AC-08.1 (CP-09) |
| O5 | `ClientIdentifier` has no `expiryDate`/`status` getter; repository has no finder | `ClientIdentifier.java:149,153`; `ClientIdentifierRepository.java:23` | Read-only projection with alias `identifierId` (not `id`), filter status `200` (D17); query-creation test | object: read path / degree: recall+precision | none — D10/D17 |
| O6 | Group/GL/unknown client (`clientId == null`) | `checkClientOrGroupActive:997-1007`; `SavingsAccount.clientId():1965`, `getClient():2158`, `group():2750`; `Loan.getClientId():1128` | Fail-open (skip) when null/unresolved; regression test | object: group/GL / degree: false-block | none — D13 |
| O7 | **Interop** `InteropServiceImpl.loanRepayment` reaches `makeLoanRepayment` via the command bus | `InteropServiceImpl.java:540-548`; `calledBy` blind above bus | Treat interop as explicit non-impact (D14): exempt via origin carrier or consciously accept that expired-customer interop repayments block; must not be silently over-blocked | object: interop channel / degree: scope | none — D14 (recorded, not silently ignored) |
| O8 | FD-funding gateway flow activates the FD account before the source withdrawal (`SavingsController:124-133`) | `SavingsController.java:124-147` | On block, ensure no activated-but-unfunded FD remains (ordering/compensation); test | object: gateway FD / degree: side-effect | none — AC-03.1 (CP-10) |

---

## 7. Recommended Verification List (for S6 regression-gate coverage association)

| # | Verification point | Related impact item | Suggested case |
|---|---|---|---|
| V1 | Expired blocks; equal-to-business-date allows; null expiry allows; mixed/inactive-only; determinism + no side effect (AC-01.1..01.4) | CP-01 | Unit test on evaluator with injected fixed business date |
| V2 | Same predicate reuses tenant business date (`DateUtils.getBusinessLocalDate`), no `LocalDate.now()` | CP-01, O3 | Unit test / static assertion |
| V3 | Deposit blocked, no `m_savings_account_transaction`, balance unchanged; valid succeeds (AC-02.1/02.2) | CP-02 | Integration + ledger row-count |
| V4 | Withdrawal + force-withdrawal blocked; FD-funding withdrawal blocked (AC-03.1/03.2) | CP-03, CP-10 | Integration + gateway test |
| V5 | Loan repayment blocked; recovery / charge-refund / down-payment / goodwill exempt (D4) | CP-04 | Integration per transaction type |
| V6 | Transfer blocked on source-owner expiry, both legs unposted; loan→savings refund exempt; destination-owner never decides (D5) | CP-05, CP-09 | Integration + dual balance + `TransferControllerTest` |
| V7 | Interest posting, charge posting, COB/standing/system disbursement/maturity, back-office collection sheet not blocked (AC-06.2..06.4) | CP-06 | Integration / job run |
| V8 | Import + `/batch` succeed for expired customer while HTTP path blocked (D6) | CP-06, import handlers | import-vs-API test; batch test |
| V9 | Feature off = zero identifier lookup (short-circuit before DB read) and behaviour = baseline (AC-07.1/07.4, D12) | CP-07 | Config test + repository spy |
| V10 | Config fail-fast (negative grace / non-numeric / unknown token) names property+value (D7) | CP-07 | Context-startup test |
| V11 | Error contract: 403, top-level `error.msg.client.credential.expired`, generic message, no documentKey/expiry/type/issuer/stack/SQL (AC-08.1..08.4) | CP-08, CP-09, CP-10 | Mapper unit test asserting top-level `userMessageGlobalisationCode` and body shape |
| V12 | Group/GL/unknown fail-open; valid customer unchanged (D13, AC-06.1) | CP-01, CP-05 | Regression test |
| V13 | Existing savings/lending suites pass with zero new failures (AC-06.5) | all | `SavingsAccountWritePlatformServiceJpaRepositoryImplTest`, `LoanWritePlatformServiceJpaRepositoryImplTest`, integration suites |
| V14 | Build gates (Checkstyle/Spotless/SpotBugs/license) for `custom/abnk` (D16) | CP-07 | `spotlessCheck`, `checkstyleMain`, `spotbugsMain`, license header |
| V15 | Token/lower-bound accounting for S3 (D18) | process | `scripts/token_usage.sh` (Appendix G) |

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | Worker A (with-AOS, **on-demand** assist) — regen clean baseline | Fresh A report at `7b896ad631` / snapshot `2586b612`; bulk-import + `/batch` + interop callers enumerated across the command bus; originals untouched. Awaiting human review (sign-off owned by PM). |

---

# Appendix A — AOS provenance (snapshot `2586b612-f8b5-4458-912b-48f0bfae88be`)

All queries issued through `scripts/aos_lookup.sh REQ-001 2586b612-… <dim> <args>`; cache-bound lookups before query (§13.7). `raw_count` and `cache_file` are from each envelope.

| # | Dim | Exact command (query text) | raw_count | cache_file |
|---|---|---|---|---|
| 1 | d1 | `query Method --where name=deposit --field id,name,filePath` | 13 | `/tmp/aos-REQ-001-d1-bb2b6b06e7e2.json` |
| 2 | d1 | `query Method --where name=withdrawal --field id,name,filePath` | 7 | `/tmp/aos-REQ-001-d1-221e148e5163.json` |
| 3 | d1 | `query Method --where name=forceWithdrawal --field id,name,filePath` | 2 | `/tmp/aos-REQ-001-d1-043f14f102fe.json` |
| 4 | d1 | `query Method --where name=makeLoanRepayment --field id,name,filePath` | 17 | `/tmp/aos-REQ-001-d1-06cf15780c02.json` |
| 5 | d1 | `query Method --where name=makeLoanRepaymentWithChargeRefundChargeType --field id,name,filePath` | 2 | `/tmp/aos-REQ-001-d1-a3a0e5603378.json` |
| 6 | d1 | `query Method --where name=transferFunds --field id,name,filePath` | 2 | `/tmp/aos-REQ-001-d1-74537a178cd5.json` |
| 7 | d1 | `query Method --where name=create --field id,name,filePath` | 113 | `/tmp/aos-REQ-001-d1-e0845f8b3e09.json` |
| 8 | d1 | `link calledBy --src mtd:…SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit(:Long:JsonCommand)` | 2 | `/tmp/aos-REQ-001-d1-79b28935a4b1.json` |
| 9 | d1 | `link calledBy --src mtd:…SavingsAccountWritePlatformServiceJpaRepositoryImpl.withdrawal(:Long:JsonCommand)` | 1 | `/tmp/aos-REQ-001-d1-b0bafcd6c36b.json` |
| 10 | d1 | `link calledBy --src mtd:…SavingsAccountWritePlatformServiceJpaRepositoryImpl.forceWithdrawal(:Long:JsonCommand)` | 1 | `/tmp/aos-REQ-001-d1-518af2201fa3.json` |
| 11 | d1 | `link calledBy --src mtd:…LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment(:LoanTransactionType:Long:JsonCommand:boolean)` | 5 | `/tmp/aos-REQ-001-d1-648bca91f7a3.json` |
| 12 | d1 | `link calledBy --src mtd:…LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepaymentWithChargeRefundChargeType(…:String)` | 2 | `/tmp/aos-REQ-001-d1-2afc526bdc4b.json` |
| 13 | d1 | `link calledBy --src mtd:…AccountTransfersWritePlatformServiceImpl.create(:JsonCommand)` | 1 | `/tmp/aos-REQ-001-d1-061ac11da093.json` |
| 14 | d1 | `link calledBy --src mtd:…AccountTransfersWritePlatformServiceImpl.transferFunds(:AccountTransferDTO)` | 15 | `/tmp/aos-REQ-001-d1-6a291fdd5f2c.json` |
| 15 | d1 | `link calledBy --src mtd:…SavingsAccountWritePlatformServiceJpaRepositoryImpl.gsimDeposit(:Long:JsonCommand)` | 1 | `/tmp/aos-REQ-001-d1-f5ccc98899f1.json` |
| 16 | d1 | `link calledBy --src mtd:…LoanWritePlatformServiceJpaRepositoryImpl.makeGLIMLoanRepayment(:Long:JsonCommand)` | 1 | `/tmp/aos-REQ-001-d1-144c09209ff6.json` |
| 17 | d2 | `query Table --where name~=client_identifier --field id,name,filePath` | 1 | `/tmp/aos-REQ-001-d2-5a78b9c9bff7.json` |
| 18 | d2 | `link fkReferences --src table:m_client_identifier` → `m_client`, `m_code_value` | 2 | `/tmp/aos-REQ-001-d2-bd0aae7646cd.json` |
| 19 | d2 | `link referencedBy --src table:m_client_identifier` (no child table references it) | 0 | `/tmp/aos-REQ-001-d2-ace775b9b787.json` |
| 20 | d3 | `query Method --where endpointInfo --field id,name,endpointInfo.path,endpointInfo.httpMethod` | 976 | `/tmp/aos-REQ-001-d3-*.json` |

> One attempted `link fkReferencedBy` failed with `UNKNOWN_TYPE` (this AOS build names the link `fkReferences`); it was retried as #18 and is **not** counted as a result. Net successful lookups = **20**. The compact envelope did not surface `endpointInfo.path`, so endpoint paths are taken from source (resources in §3), while #20 corroborates 976 endpoint-bearing methods exist.

Per-guarded-method method IDs resolved by queries #1–#7:
- `mtd:org.apache.fineract.portfolio.savings.service.SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit(:Long:JsonCommand)`
- `mtd:…SavingsAccountWritePlatformServiceJpaRepositoryImpl.withdrawal(:Long:JsonCommand)`
- `mtd:…SavingsAccountWritePlatformServiceJpaRepositoryImpl.forceWithdrawal(:Long:JsonCommand)`
- `mtd:org.apache.fineract.portfolio.loanaccount.service.LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment(:LoanTransactionType:Long:JsonCommand:boolean)`
- `mtd:…LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepaymentWithChargeRefundChargeType(:LoanTransactionType:Long:JsonCommand:boolean:String)`
- `mtd:org.apache.fineract.portfolio.account.service.AccountTransfersWritePlatformServiceImpl.create(:JsonCommand)`
- `mtd:…AccountTransfersWritePlatformServiceImpl.transferFunds(:AccountTransferDTO)`

---

# Appendix B — Completed `spec/s3-regression-checklist.md` (CK-01…CK-16)

Mode: **use-aos=on, on-demand**. Evidence per row carries ontology id + snapshot + exact query (Appendix A) where used, plus `file:line`; facts the ontology cannot model carry a named source read. No blank rows.

| ID | Category | Result | Evidence |
|----|----------|--------|----------|
| CK-01 | Evaluator determinism & business-date semantics | **PASS** | Evaluator is a new read-only class (no `calledBy`); authoritative date = `DateUtils.getBusinessLocalDate()` → `ThreadLocalContextUtil.getBusinessDate()` (`DateUtils.java:238-239`), not `LocalDate.now()`. Predicate D1: strict `<` blocks, `==` valid, `null` never expires; grace arithmetic on business date; row-order independent. Boundary AC-01.1/01.2/01.3/01.4; before/after row-count proof = V1/V2 (no repo save in evaluator). |
| CK-02 | Repository read path / getters / projection / PII | **PASS** | `ClientIdentifier` maps `status` (`:53-54`), `issuance_date` (`:60`), `expiry_date` (`:62-63`); only getters are `documentKey()`/`documentTypeId()` (`:149,153`) → expiry/status have **no getter**, and repository `:23` has no finder → a **projection** is required (D10). Projection selects only `identifierId, documentType, expiryDate, status` (no `document_key`, D10/AC-08.3). Active status = code **200** (`ClientIdentifierStatus.java:30`, D17). Existing `ClientIdentifierData` exposes `documentKey` → **not** reused. `table:m_client_identifier` via lookup #17. |
| CK-03 | Module dependency direction / SPI / cycles | **PASS** (source-only both modes) | `fineract-provider/dependencies.gradle:27` (`:fineract-core`), `:48` (`:custom:abnk:localization:starter`); `starter/dependencies.gradle:21` (`:custom:abnk:localization:identity`). `fineract-core/dependencies.gradle` has **no** custom dep → **no cycle** (D9). So: provider **may** depend on core and on the custom starter/identity; core **must not** depend on custom (proven absent). AOS package edges used only as corroboration. |
| CK-04 | Write-flow interception point / predicate / anchors | **PASS** | deposit: service `:281`, assembly `:289`, client check `:295`, first supporting write `:307`, business write `handleDeposit:310`/`save:313` → guard after `:295`, before `:307`. withdrawal `:354`, `:368` (**before** assembly `:372`), check `:377`, write `:388/:391` → reorder (O1). forceWithdrawal `:419`, pd `:433`, assembly `:437`, check `:442`, write `:454/:457` → O1. loan `:1121`, validate `:1124`, assemble `:1145`, pd `:1146`, write `makeRepayment:1151` → guard after `:1145`, before `:1146`; predicate D4. transfer `create:102`, validate `:105`, pd `:120`, source assemble `:132`/`:159`, write `transferFunds:285` → guard after source assemble; predicate D5. Force variant is a **separate method** (`:419`, D2). Anchors re-verified by `rg -n` at `7b896ad631`. |
| CK-05 | Config surface & fail-fast validation | **PASS** | Precedent `@ConditionalOnProperty("abnk.localization.enabled")` (`AbnkLocalizationAutoConfiguration.java:27`). Plan: `@ConfigurationProperties(prefix="abnk.credential-expiry")` keys `enabled`(true)/`grace-days`(0)/`document-types`(empty), independent gating, fail-fast naming property+value (D7); `enabled=false` short-circuits **before any identifier read** (D12). `rg -n "@ConfigurationProperties\|\.properties"` in `custom/abnk` → no existing properties class/file today (new deliverable). AC-07.1..07.4. |
| CK-06 | Auto-config registration & `@Bean` ripple | **PASS** | Registration `…AutoConfiguration.imports:1` = `AbnkLocalizationAutoConfiguration`; auto-config `:25 @AutoConfiguration`, `:26 @ComponentScan`, `:27 @ConditionalOnProperty`. Starter dep `starter/dependencies.gradle:21`. New module deps go into `identity/dependencies.gradle` (currently empty `dependencies{}`). No manual `new`/`@Bean` of `SavingsAccountWritePlatformServiceJpaRepositoryImpl` / `LoanWritePlatformServiceJpaRepositoryImpl` / `AccountTransfersWritePlatformServiceImpl` (Spring `@Service` constructor injection; grep of these class names in `*Configuration.java` → none). |
| CK-07 | Bulk-import / system-origin bypass | **PASS** (source-only both modes; full caller list present) | Import handlers that **reach** guards: `SavingsTransactionImportHandler.java:137-148` (`savingsAccountWithdrawal`/`savingsAccountDeposit`), `LoanRepaymentImportHandler.java:128-132` (`loanRepaymentTransaction`), `LoanImportHandler.java:464-474` (`loanRepaymentTransaction`). Carrier precedent: `BulkImportEventListener.java:53` `ThreadLocalContextUtil.init(...)`, `:103-104` `finally { ThreadLocalContextUtil.reset(); }`. `/batch`: `SavingsAccountTransactionCommandStrategy:52-53`, `CreateTransactionLoanCommandStrategy:81`, `CreateAccountTransferCommandStrategy:55`. Fixed/RD deposit & savings-account create/activate/approve import handlers emit **other** commands → do not reach guarded methods. Full list = Appendix D; D6. |
| CK-08 | Dedicated exception + top-level error mapper | **PASS** (source-only both modes) | Generic path: `PlatformDomainRuleExceptionMapper.java:36-47` → `ApiGlobalErrorResponse.domainRuleViolation`, which hard-codes **top-level** `userMessageGlobalisationCode = "validation.msg.domain.rule.violation"` at `ApiGlobalErrorResponse.java:139` (403), putting the real code only in `errors[]`. AC-08 requires **top-level** `error.msg.client.credential.expired` (D8) → a **dedicated exception + dedicated `@Provider @Component` mapper** calling `ApiGlobalErrorResponse.create(403, "error.msg.client.credential.expired", …)` is required; other exceptions stay on the legacy mapper. Test V11 asserts top-level field + no PII/stack/SQL. |
| CK-09 | Documentation & externalized defaults | **PASS** | D7 keys documented with type/default/allowed-values/env-mapping/rollout+rollback (AC-07.3). `find custom/abnk -name '*.properties'` → none today → doc + shipped defaults are net-new. Planned doc path recorded for S4. |
| CK-10 | Test coverage: existing gaps + new AC cases | **PASS** | Existing: `SavingsAccountWritePlatformServiceJpaRepositoryImplTest` (transfer-date validation, not credential); `LoanWritePlatformServiceJpaRepositoryImplTest`; `SavingsAccountTransactionsApiResourceTest` (external-id → command-wrapper, **no** error/403 assertion); gateway `TransferControllerTest.java:248,257` documents the current 403→**400** conversion. Gaps (net-new V1–V15): credential-expiry unit/integration, top-level-code assertion, import-vs-API, feature-off, group/GL, config fail-fast. AC→case map = §7. |
| CK-11 | Build quality gates (Checkstyle/SpotBugs/Spotless/license) | **PASS** (source-only both modes) | `build.gradle:462` applies Checkstyle; `:464` SpotBugs; `:531` Spotless; `:568` `licenseHeader(...)`. Exemptions apply **only** to `:custom:acme:` (`:603-605` checkstyle, `:827-829` spotbugs). `custom/abnk` is **not** exempt → D16: new files need the license header, Spotless formatting, SpotBugs-clean code. Gateway `channels/gateway/build.gradle` only configures `test` (no checkstyle/spotbugs). |
| CK-12 | Group/GL (`clientId == null`) & unknown-client fail-open | **PASS** | `checkClientOrGroupActive` handles the null-client/group path (`SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:997-1007`); client source `SavingsAccount.clientId():1965`, `getClient():2158`, `group():2750`; loan `Loan.getClientId():1128`. Guard must skip (fail-open) when clientId is null/unresolved (D13); regression test V12. |
| CK-13 | Read-replica / isolation / transaction visibility | **PASS** | Guarded methods are `@Transactional` (`Savings…Impl.java:280` deposit, `:353` withdrawal, `:418` force; `Loan…Impl.java:980/:1119`; `AccountTransfers…Impl.java:100`). `rg -n "readOnly\|@Qualifier\|DataSource"` over the guarded savings/transfer services → **none** → default single-datasource JPA (no replica routing). Projection read and blocked write are in the same transaction; a blocked throw rolls back → no partial business rows (AC-02..05). |
| CK-14 | Idempotency / retry / audit persistence on the error path | **PASS** (watch O2) | Command pipeline: idempotency check → `SynchronousCommandProcessingService`; initial save; error persist. Guard runs **inside** the handler (after `saveInitial`) so the audit row is written intentionally (D15 permits it) while **no business rows** are written; business writes are after the guard. Corrected retry uses a fresh idempotency key (D15/D20: non-null key always written); same-key replay is intentionally idempotent. Replay test point V-replay. |
| CK-15 | Out-of-scope flow list (explicit non-impacts) | **PASS** | Appendix D §D.3 "explicit non-impact list". Identity lifecycle → not implemented (read-only evaluator). Account freeze/close/suspend & read-only access → untouched (guard throws, never mutates lifecycle). Historical changes → none. Interest posting `SavingsAccountPostInterestServiceImpl.postInterest:46-70` → does not reach guarded methods. Charge posting / `makeChargePayment` → does not reach. Standing instructions / COB / system disbursements / maturity payouts → write path is `transferFunds` (not `create`) → structurally bypassed. Back-office collection sheet → `makeLoanBulkRepayment:1171` → `makeRepayment:1217` (direct, not guarded). Interop → reaches repayment (D14 explicit non-impact, watch O7). D3/D6/D14. |
| CK-16 | Reverse enumeration of ALL callers (false-block table) | **PASS** | Appendix D lists one row per caller (HTTP resource, `/batch` strategy, bulk-import handler, scheduler/COB tasklet, internal service, interop, gateway orchestration), each classified blocked/exempt with `file:line` + deciding D#. `calledBy` snapshot `2586b612` (Appendix A #8–#16) **plus** `rg` cross-check (`rg -n "<builder>\|<guardedMethod>\|logCommandSource"` over `bulkimport\|batch\|job\|collectionsheet\|interoperation`). Overloads resolved: `SavingsAccount.deposit/withdrawal` (domain helpers) vs `SavingsAccountWritePlatformService*`; FD/RD withdrawal go to `DepositAccountWritePlatformService` (not guarded). Empty-`calledBy` treated as open item, not "no impact". |

Checklist summary: **CK-01…CK-16 = 16/16 PASS**, 0 N/A, 0 blank.

---

# Appendix C — D1–D8 × CP-01…CP-08 matrix (no blank cell)

Dimension legend: **D1** Call-chain/interception · **D2** Data lines/FK/migrations · **D3** Interface+contract landing · **D4** Module dependency/SPI · **D5** Bypass/exclusion · **D6** Config/wiring/auto-config · **D7** Build gates+tests · **D8** Verification plan (AC/D#).

| Dim \ CP | CP-01 Evaluator/projection/SPI | CP-02 Deposit | CP-03 Withdraw+Force | CP-04 Loan repay | CP-05 Transfer | CP-06 Preserve/exempt | CP-07 Config | CP-08 Error contract |
|---|---|---|---|---|---|---|---|---|
| **D1** | evaluator invoked by all 5 guards; business date `DateUtils:238-239` | `:281`; asm `:289`; guard `:295`→`:307`; write `:310/:313`; `calledBy`=2 | `:354` (pd `:368`<asm`:372`→O1); force `:419` (`:433/:437`); write `:391/:457` | `:982`→`:1121`; asm `:1145`; guard→`:1146`; write `:1151`; predicate D4 | `create:102`; source asm `:132/:159`; write `transferFunds:285`; predicate D5 | interest `:46-70`, `makeLoanBulkRepayment:1171→1217`, `transferFunds` system callers — no guard | disabled short-circuit before read (D12) | throw site = guard (before write) |
| **D2** | read `m_client_identifier` (`fkReferences`→m_client,m_code_value; `referencedBy`=0); no write | no schema; `:307/:310/:313` unreachable on block | no schema; `:391/:457` unreachable | no schema; `:1151` unreachable | no schema; `:152/:177/:195/:285` unreachable | none (exempt paths write normally) | no DB seed (D7) → no table change | audit row allowed (D15); no business row |
| **D3** | N/A — no HTTP surface (consumer contract at CP-08) | 403 + top-level via CP-08 | 403 + top-level via CP-08 | 403 + top-level via CP-08 | 403 + top-level via CP-08; gateway CP-09 pass-through | gateway passthrough must not touch exempt flows (CP-09/10 only special-case the code) | N/A | **core**: `ApiGlobalErrorResponse:139` hard-coded code; dedicated mapper sets `error.msg.client.credential.expired`, 403; others stay legacy |
| **D4** | port in `fineract-core`; impl `custom:abnk:…:identity`; provider deps `:27/:48`; no cycle (D9) | provider→(core+starter); collaborator via port | same | same | same | n/a (no new dep) | properties+beans in identity; `starter/dependencies.gradle:21`; fill `identity/dependencies.gradle` | exception/mapper in `fineract-core` (no custom dep) |
| **D5** | fail-open null client (D13); disabled bypass (D12) | import+batch exempt D6; `gsimDeposit` **blocked** D2 (group customer deposit) | import+batch exempt D6; FD-funding gateway **blocked** D2/CP-10 | recovery/goodwill/down/refund exempt D4; import+batch exempt D6; interop out-of-scope D14; collection-sheet bypass D3 | refund loan→savings exempt D5; 15 `transferFunds` system callers structurally bypass D3; batch exempt D6 | D3/D6/D14 exemption set enumerated | disabled = zero lookup; independent flag | other exceptions remain on legacy mapper |
| **D6** | bean created via auto-config | gated by `enabled` (D7/D12) | gated | gated | gated | origin carrier set/cleared `finally` (`BulkImportEventListener:53/:103-104`) | `@ConfigurationProperties` + `@ConditionalOnProperty` independent; `.imports:1`; no `@Bean` ripple | n/a |
| **D7** | new files not exempt (`build.gradle:603/:827`); license `:568` (D16) | extend savings write test | extend savings write test | extend loan write test | integration transfer test | regression suites V13 | config fail-fast test V10; build gates | mapper unit test V11 |
| **D8** | V1/V2/V12 (AC-01, D1/D10/D13/D17) | V3/V9 (AC-02) | V4/V9 (AC-03) | V5/V9 (AC-04/D4) | V6/V9 (AC-05/D5) | V7/V8/V13 (AC-06/D3/D6/D14) | V9/V10 (AC-07/D7/D12) | V11 (AC-08/D8) |

**No blank cell.** Every cell is evidence or an explicit N/A-with-reason.

### C.1 Supplementary matrix — CP-09 / CP-10 (gateway contract, superset of B)

| Dim \ CP | CP-09 Gateway transfer passthrough | CP-10 Gateway FD-funding withdrawal contract |
|---|---|---|
| **D1** | `TransferService.executeTransfer:144-157`; withdrawal leg `:146`, deposit leg `:157` — blocked withdrawal prevents deposit | `SavingsController.openFixedDeposit:49/:129` → `withdrawFromSource:135-147` (withdrawal command) → guarded |
| **D2** | idempotency cache `TransferService:52/:72/:105/:162`; `put` only on success paths → blocked attempt not cached (key not poisoned) | FD activation before withdrawal (`:124-133`); no fineract schema change |
| **D3** | currently 4xx→**400** at `:153-154` dropping code; must special-case `error.msg.client.credential.expired`→403+code | currently `IllegalStateException:145`→`CustomerChannelAdvice:16-21`→**502**; must be 403+code (never 5xx, AC-08.1) |
| **D4** | separate repo (no fineract module edge) | separate repo |
| **D5** | gateway transfer is customer-initiated → blocked; loan→savings refund not exposed here | customer-initiated source withdrawal → blocked (D2) |
| **D6** | no gateway switch; inherits Fineract `enabled` behaviour (avoid second source of truth) | no gateway switch |
| **D7** | gateway `channels/gateway/build.gradle` only `test` task → minimal gate obligation | gateway test |
| **D8** | V6/V11 | V4/V11 |

---

# Appendix D — Reverse-enumeration false-block risk table (ALL callers, incl. command-bus/import)

Guarded write methods: `deposit`, `withdrawal`, `forceWithdrawal`, `makeLoanRepayment(→…ChargeRefundChargeType)`, `create` (transfer). Shared writer `transferFunds` is enumerated to prove system bypass. Source of callers: `calledBy` snapshot `2586b612` (Appendix A #8–#16) **plus** `rg` cross-check `rg -n "<builder>|<guardedMethod>|logCommandSource"` over `bulkimport/importhandler`, `batch/command/internal`, `collectionsheet`, `interoperation`, `job/**`.

### D.1 Customers / HTTP / command-bus direct callers

| Caller (FQN / file) | Guarded method | Entry type | Via bus? | Reaches guard? | Blocked / exempt | Evidence (`file:line`) | D# |
|---|---|---|---|---|---|---|---|
| `DepositSavingsAccountCommandHandler.processCommand` | `deposit` | HTTP command | yes | yes | **blocked** | `SavingsAccountTransactionsApiResource.java:314`; handler `:40` | D2 |
| `gsimDeposit` → `deposit` (`:273`) via `GSIMDepositCommandHandler` | `deposit` | group HTTP command | yes | yes | **blocked** (customer-initiated group deposit) | `…JpaRepositoryImpl.java:268-277` | D2 |
| `WithdrawSavingsAccountCommandHandler.processCommand` | `withdrawal` | HTTP command | yes | yes | **blocked** | handler `:40` | D2 |
| `ForceWithdrawalSavingsAccountCommandHandler.processCommand` | `forceWithdrawal` | HTTP force command | yes | yes | **blocked** | `SavingsAccountTransactionsApiResource.java:317`; handler `:40` | D2 |
| `LoanRepaymentCommandHandler.processCommand` | `makeLoanRepayment` | HTTP command | yes | yes | **blocked** (REPAYMENT, not recovery, refund null) | `LoanRepaymentCommandHandler.java:47` | D4 |
| `LoanRecoveryPaymentCommandHandler.processCommand` | `makeLoanRepayment` | HTTP command | yes | yes | **exempt** (recovery) | `LoanRecoveryPaymentCommandHandler.java:40` | D4 |
| `LoanGoodwillCreditCommandHandler.processCommand` | `makeLoanRepayment` | HTTP command | yes | yes | **exempt** (GOODWILL_CREDIT) | `LoanGoodwillCreditCommandHandler.java:47` | D4 |
| `LoanDownPaymentCommandHandler.processCommand` | `makeLoanRepayment` | HTTP command | yes | yes | **exempt** (DOWN_PAYMENT) | `LoanDownPaymentCommandHandler.java:45` | D4 |
| `LoanChargeWritePlatformServiceImpl.loanChargeRefund` | `makeLoanRepaymentWithChargeRefundChargeType` | internal service | yes | yes | **exempt** (CHARGE_REFUND, "P") | `LoanChargeWritePlatformServiceImpl.java:334-339` | D4 |
| `GLIMBulkRepaymentCommandHandler` → `makeGLIMLoanRepayment` → `makeLoanRepayment` | `makeLoanRepayment` | group HTTP command | yes | yes | **blocked** (REPAYMENT, not recovery) | `LoanWritePlatformServiceJpaRepositoryImpl.java:975` | D2/D4 |
| `CreateAccountTransferCommandHandler.processCommand` | `create` | HTTP command | yes | yes | **blocked** (source owner) | `AccountTransfersApiResource.java:92-96`; handler `:42` | D2/D5 |
| `create` loan→savings refund branch | `create` (branch) | customer transfer (refund) | yes | branch | **exempt** (skip when `fromAccountType==LOAN`) | `AccountTransfersWritePlatformServiceImpl.java:182-195` | D5 |
| **Bulk import** `SavingsTransactionImportHandler` (deposit rows) | `deposit` | bulk import | yes | yes | **exempt** (origin carrier) | `SavingsTransactionImportHandler.java:137-148` | D6 |
| **Bulk import** `SavingsTransactionImportHandler` (withdrawal rows) | `withdrawal` | bulk import | yes | yes | **exempt** | `SavingsTransactionImportHandler.java:137-142` | D6 |
| **Bulk import** `LoanRepaymentImportHandler` | `makeLoanRepayment` | bulk import | yes | yes | **exempt** | `LoanRepaymentImportHandler.java:128-132` | D6 |
| **Bulk import** `LoanImportHandler.importLoanRepayment` | `makeLoanRepayment` | bulk import | yes | yes | **exempt** | `LoanImportHandler.java:464-474` | D6 |
| **Batch** `SavingsAccountTransactionCommandStrategy` (deposit/withdrawal/force) | `deposit`/`withdrawal`/`forceWithdrawal` | `/batch` | yes | yes | **exempt** (origin carrier) | `SavingsAccountTransactionCommandStrategy.java:52-53` | D6 |
| **Batch** `CreateTransactionLoanCommandStrategy` (repayment) | `makeLoanRepayment` | `/batch` | yes | yes | **exempt** | `CreateTransactionLoanCommandStrategy.java:81`; `LoanTransactionsApiResource.java:579` | D6 |
| **Batch** `CreateAccountTransferCommandStrategy` | `create` | `/batch` | yes | yes | **exempt** | `CreateAccountTransferCommandStrategy.java:55` | D6 |
| **Interop** `InteropServiceImpl.loanRepayment` | `makeLoanRepayment` | interop API | yes | yes | **out-of-scope channel (D14)** — exempt via origin carrier or consciously accept; **not silently over-blocked** (watch O7) | `InteropServiceImpl.java:540-548` | D14 |
| **Gateway** `SavingsController.withdrawFromSource` (FD funding) | `withdrawal` (command) | gateway HTTP orchestration | yes | yes | **blocked** (customer-initiated); contract fix CP-10 | `SavingsController.java:135-147` | D2/D8 |
| **Gateway** `TransferService.postTransaction(command=withdrawal)` | `withdrawal` (command) | gateway HTTP orchestration | yes | yes | **blocked** (debit leg); contract fix CP-09 | `TransferService.java:146` | D2/D5/D8 |
| **Does NOT reach** `DepositAccountWritePlatformServiceJpaRepositoryImpl.withdrawal` (FD/RD) via `WithdrawalFixedDeposit/RecurringDepositAccountCommandHandler` | guarded savings `withdrawal` | FD/RD transaction | — | **no** (different service) | **exempt / not in scope** | `WithdrawalFixedDepositAccountCommandHandler.java:41` | D3 |
| **Does NOT reach** `makeLoanBulkRepayment` (collection sheet, back-office) | `makeLoanRepayment` | back-office | — | **no** (calls `loanAccountDomainService.makeRepayment` directly) | **exempt** (back-office) | `LoanWritePlatformServiceJpaRepositoryImpl.java:1171,1217` | D3 |

### D.2 Shared writer `transferFunds` — 15 system callers (structurally bypassed; guard is on `create`, not `transferFunds`)

| Caller | Entry type | Reaches `create`? | Blocked / exempt | Evidence | D# |
|---|---|---|---|---|---|
| `ExecuteStandingInstructionsTasklet.transferAmount` | scheduler/standing instruction | no (calls `transferFunds`) | **exempt** | `…/executestandinginstructions/ExecuteStandingInstructionsTasklet.java` | D3 |
| `TransferInterestToSavingsTasklet.execute` | scheduler/COB | no | **exempt** | `…/transferinteresttosavings/TransferInterestToSavingsTasklet.java` | D3 |
| `TransferFeeChargeForLoansTasklet.transferFeeCharge` | scheduler/COB | no | **exempt** | `…/transferfeechargeforloans/TransferFeeChargeForLoansTasklet.java` | D3 |
| `GuarantorDomainServiceImpl.transferAmount` | internal/system | no | **exempt** | `GuarantorDomainServiceImpl.java` | D3 |
| `LoanChargeWritePlatformServiceImpl.payLoanCharge` | internal/charge | no | **exempt** | `LoanChargeWritePlatformServiceImpl.java` | D3 |
| `LoanWritePlatformServiceJpaRepositoryImpl.bulkLoanDisbursal` | batch/system | no | **exempt** | `…LoanWritePlatformServiceJpaRepositoryImpl.java` | D3 |
| `LoanWritePlatformServiceJpaRepositoryImpl.disburseLoan` | system disbursement | no | **exempt** | same | D3 |
| `LoanWritePlatformServiceJpaRepositoryImpl.disburseLoanToSavings` | system disbursement | no | **exempt** | same | D3 |
| `DepositAccountDomainServiceJpa.handleFDAccountClosure` | FD closure | no | **exempt** | `DepositAccountDomainServiceJpa.java` | D3 |
| `DepositAccountDomainServiceJpa.handleFDAccountMaturityClosure` | maturity payout | no | **exempt** | same | D3 |
| `DepositAccountDomainServiceJpa.handleFDAccountPreMatureClosure` | FD pre-mature | no | **exempt** | same | D3 |
| `DepositAccountDomainServiceJpa.handleRDAccountClosure` | RD closure | no | **exempt** | same | D3 |
| `DepositAccountDomainServiceJpa.handleRDAccountPreMatureClosure` | RD pre-mature | no | **exempt** | same | D3 |
| `DepositAccountWritePlatformServiceJpaRepositoryImpl.activateFDAccount` | system activation | no | **exempt** | `…JpaRepositoryImpl.java` | D3 |
| `DepositAccountWritePlatformServiceJpaRepositoryImpl.activateRDAccount` | system activation | no | **exempt** | same | D3 |

### D.3 Explicit non-impact list (from S1 exclusions / D3/D14)

| S1 exclusion | Reaches a guard? | Exemption / non-reach evidence | D# |
|---|---|---|---|
| Identity-document lifecycle (renew/upload/OCR/verify) | no | not implemented; evaluator is read-only | scope |
| Account freeze/close/suspend; block login/read-only | no | guard throws only; no lifecycle mutation; read paths untouched | scope |
| Historical transaction changes | no | guard precedes writes; no reversal/amend | D11 |
| Interest accrual/posting | no | `SavingsAccountPostInterestServiceImpl.postInterest:46-70` does not call guarded methods | D3 |
| Fee/charge assessment & posting | no | `makeChargePayment` path does not call guarded repayment/deposit-withdrawal | D3 |
| Scheduled/standing instructions | reaches `transferFunds` only | guard on `create`, so structurally bypassed | D3/D6 |
| System disbursements / maturity payouts | reaches `transferFunds` only | structurally bypassed | D3 |
| Back-office operator postings / collection sheet | reaches `makeLoanBulkRepayment` (direct `makeRepayment`), not guarded | `:1171,:1217` | D3 |
| Interop / non-customer channel | **reaches** `makeLoanRepayment` | explicit non-impact (D14); exempt via origin carrier or accept block — **watch O7** | D14 |
| Product/policy redesign; notifications | no | not implemented | scope |

**Conclusion:** no customer-initiated caller is missing from the blocked set; no system/COB/import/batch caller reaches a guard without an exemption mechanism; the only ambiguous cross-channel reach (interop) is called out explicitly (O7), not silently dropped.

---

# Appendix E — Per-change-point D# mapping (no contradiction)

| CP | Implements | Notes |
|---|---|---|
| CP-01 Evaluator/projection/port | **D1, D9, D10, D13, D17** | strict-`<` predicate + business date; projection; fail-open; status 200; SPI placement |
| CP-02 Deposit guard | **D2, D11, D12, D13, D15** | deposit in scope; before first write; feature-off bypass; fail-open; no partial business rows |
| CP-03 Withdrawal + force guard | **D2, D11, D12, D13, D15** | force variant explicitly in scope; O1 payment-detail ordering |
| CP-04 Loan repayment guard | **D4, D11, D12, D15** | REPAYMENT-only; recovery/refund/down/goodwill exempt; `chargeRefundType==null` |
| CP-05 Transfer guard | **D2, D5, D11, D13, D15** | source-owner; loan→savings refund exempt; both legs unposted |
| CP-06 Preserve/exempt | **D3, D6, D13, D14** | explicit non-impact list; origin carrier finally-clear; fail-open; interop non-impact |
| CP-07 Config + wiring | **D7, D9, D12, D16** | properties-only; independent gating; true zero-lookup bypass; build gates |
| CP-08 Error contract | **D8** (+ D3 non-leak, D15 audit) | top-level `error.msg.client.credential.expired`, 403, no PII |
| CP-09 Gateway transfer (ext.) | **D5, D8, D15** | 403+code passthrough; idempotency not poisoned |
| CP-10 Gateway FD-withdraw (ext.) | **D2, D8** | 403+code, never 5xx; FD ordering O8 |

No CP contradicts any binding decision; every `D#` used exists in `clarifications.md` D1–D18.

---

# Appendix F — Self-check record (content first, form second)

### (i) Content
- CK-01…CK-16: **all PASS**, 0 N/A, 0 blank (Appendix B).
- Matrix D1–D8 × CP-01…CP-08: **64/64 filled** with evidence or explicit N/A-with-reason (Appendix C); plus CP-09/CP-10 extension matrix.
- Reverse-enumeration table: every guarded method has a complete caller list **including** command-bus/import/batch/interop callers (Appendix D).
- **Red-team question — "Which known key-point category did I not even look for?"** I explicitly checked: determinism/business-date (CK-01), read path/PII (CK-02), module direction/SPI (CK-03), per-flow interception+predicate (CK-04), config fail-fast (CK-05), auto-config/`@Bean` ripple (CK-06), **bulk-import/batch bypass (CK-07)**, dedicated mapper/top-level code (CK-08), docs/defaults (CK-09), test coverage (CK-10), build gates (CK-11), group/GL fail-open (CK-12), replica/isolation (CK-13), idempotency/audit (CK-14), exclusion list (CK-15), reverse caller enumeration (CK-16).
- **Category I initially under-weighted and then closed:** the **command-bus blind spot above `*CommandHandler.processCommand`** — in the previous A run this caused the bulk-import handlers to be missed (FAIL). This run performs the mandatory targeted `rg` sweep over `bulkimport/importhandler/**`, `batch/command/internal/**`, `interoperation/**`, `collectionsheet/**` and enumerates `SavingsTransactionImportHandler`, `LoanRepaymentImportHandler`, `LoanImportHandler`, the three batch strategies, and interop (Appendix D). I also corrected the previous A misclassification of `gsimDeposit` (it is a customer-initiated group deposit → **blocked**, not exempt) and surfaced the `InteropServiceImpl.loanRepayment` reach as an explicit D14 watch-item.
- Residual blind spot honestly stated: static `rg`/`calledBy` cannot prove the *absence* of purely reflective/dynamic dispatch or Spring AOP; none was found in this checkout, but that is a mode limitation, not a proof.

### (ii) Form
- Every CP maps to `file:line` and ≥1 `D#` (Appendix E). Every AOS-backed claim cites snapshot + exact command + raw_count + cache_file (Appendix A).
- Every `file:line` was read at clean worktree `7b896ad631` (fineract) / `ad5f828` (gateway); anchors are from targeted `sed`/`rg` ranges, not reused from a prior probe.
- Unsupported/speculative points are §6 watch-items mapped to an existing `D#`, not asserted as facts.

### (iii) Decisions
- No new blocking clarification raised; all §6 items are resolvable under an existing `D#` (D11, D15/D20, D1, D8, D10/D17, D13, D14, AC-03.1).
- Source-read justification (budget < B): every non-`rg` open/read was for a fact the ontology cannot model — guard-insertion & first-write lines, CommandWrapper entity/action inside bulk-import handlers (command-bus dispatch is invisible to AOS), build-gate exemption strings, auto-config registration, exception→mapper→envelope landing point, and existing test assertions. Reverse-caller work was done with `aos_lookup.sh` (20 lookups) instead of reading call graphs by hand.

---

# Appendix G — Token accounting (D18)

```
$ bash /root/.config/opencode/skills/amazingbank-harness/scripts/token_usage.sh 18db7a1b-ba14-4ae5-992c-6b2132b4727e
TASK                                      INPUT    OUTPUT   THOUGHT      TOTAL  NOTE
18db7a1b-ba14-4ae5-992c-6b2132b4727e          -         -         -          -  NO_USAGE_RECORD
```

- Task id checked: `18db7a1b-ba14-4ae5-992c-6b2132b4727e` (derived from `PWD`).
- Log glob: `/root/.alink/daemon-*.log`; log date checked: **2026-12-16**.
- Result: `NO_USAGE_RECORD` → per D18, `N/A` is permitted and recorded with the cited task id and log date (the terminal-turn record had not been flushed at report time).

---

# Appendix H — Source-read budget & files opened (vs Worker B)

Worker A read **fewer** source files than Worker B (the B baseline performed full multi-flow control-flow reads). This run used targeted `sed`/`rg` slices only where the ontology cannot answer:
- **Opened (targeted ranges):** ~22 files — the 3 guarded service impls; `ClientIdentifier.java`, `ClientIdentifierRepository.java`, `ClientIdentifierStatus.java`, `DateUtils.java`; `PlatformDomainRuleExceptionMapper.java`, `ApiGlobalErrorResponse.java`; `AbnkLocalizationAutoConfiguration.java` + `.imports` + 3 gradle files + `build.gradle`; `BulkImportEventListener.java`; import handlers (`SavingsTransactionImportHandler`, `LoanRepaymentImportHandler`, `LoanImportHandler`, `FixedDepositTransactionImportHandler`, `RecurringDepositTransactionImportHandler`, `SavingsImportHandler`, `FixedDepositImportHandler`); `InteropServiceImpl.java`; `SavingsAccountTransactionsApiResource.java`, `AccountTransfersApiResource.java`; gateway `TransferService.java`, `SavingsController.java`, `CustomerChannelAdvice.java`; `SavingsAccountTransactionsApiResourceTest.java`.
- **Grep-only probes (not opened):** ~10 files (e.g. `SavingsAccount.java`, `Loan.java`, batch strategies, `TransferControllerTest.java`, orchestrators' call sites).
- Reverse-caller work substituted by **20 `aos_lookup.sh`** lookups (Appendix A) instead of reading call graphs file-by-file.

## Revision Log (regen)

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | Worker A (with-AOS, **on-demand** assist) — REQ-001 regen against clean baseline `7b896ad631` / snapshot `2586b612` | Initial on-demand-A report. Superset of B on all B key points (CP-01..CP-10), including the command-bus/import callers B enumerated and the previous A missed. Originals untouched; no bulk pack built. Awaiting human review (sign-off owned by PM). |






