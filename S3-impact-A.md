# Fineract / ABNK Impact Analysis Report — REQ-001 (Worker A, with-AOS)

## Metadata

| Item | Value |
|------|-------|
| Analysis date | 2026-12-16 |
| Requirement | REQ-001 — Customer credential expiry interception |
| Target repos (located by path) | `fineract` (`/home/user1/workspace/fineract`), supplementary `abnk-system` (`/home/user1/workspace/abnk-system`) |
| Project root (path) | `/home/user1/workspace` |
| AOS switch (use-aos) | **on** |
| AOS snapshot (primary) | `2586b612-f8b5-4458-912b-48f0bfae88be` (fineract, status=complete, sourceVersion=head @ baseline commit `7b896ad631`, 49,695 objects / 238,116 links) |
| AOS snapshot (supplementary) | `b30ea43d-cd7d-443a-964f-b41f896b0dec` (abnk-system gateway, status=complete, 326 objects / 1,191 links) |
| Code version | fineract HEAD `7b896ad631c1b6d11530cf145b2cbcaa2d709dc0`, worktree clean (`git status --short` empty); abnk-system HEAD `ad5f828` |
| Change point | New configuration-gated credential-expiry guard + dedicated error contract + exemption carrier across savings deposit / savings withdrawal (incl. force) / loan repayment / account transfer |
| Analysis method | AOS ontology reverse call-chain recursion (`link calledBy`), endpoint ontology (`query Method --where "endpointInfo"`), entity/table/mapper queries, module/package queries — **plus** source reads for build scripts, mapper landing point, transaction/idempotency pipeline. All AOS results pinned to the snapshot ids above; read-only cache under `/tmp/aos-REQ-001-*.json` (Appendix G). |
| Worker variant | A (with-AOS) |
| Downstream consumers | S4 design, S5 controlled coding, S6 regression gate (Group A changed-file list = §5) |

> Requirement text, S1 explicit exclusions, all 25 ACs and binding decisions D1–D18 were supplied in the dispatch and are treated as frozen. No `D#` was added, reopened or contradicted. `clarifications.md` was frozen before dispatch (Stage S3 is `in_progress`, entered 2026-12-16T12:21:01Z; this report does not write any gate/sign-off field).

---

## 1. Change Scope & Functional Impact Analysis

Change-point taxonomy: **new** = capability absent from the baseline; **modify** = existing file/method changes. Nine change points (CP-01 … CP-09); CP-09 is in the supplementary `abnk-system` repo.

| Change scope | Affected functional modules | Evidence grade | Evidence |
|--------------|-----------------------------|----------------|----------|
| **CP-01** New credential-expiry evaluator + read-only projection (predicate D1, ACTIVE=200 D17, null-client fail-open D13, no PII D10) | `fineract-core` `portfolio.client.domain` / `portfolio.client.service`; read port consumed by `fineract-provider` guards | [code-confirmed] | `ClientIdentifier.java:53-66` (columns `status`,`issuance_date`,`expiry_date`,`active`; **no getters** for them — only `documentKey()`:149, `documentTypeId()`:153); `ClientIdentifierRepository.java:24-26` (empty repository, no finder); `ClientIdentifierStatus.java:29-31` (ACTIVE=200); `DateUtils.java:238-240` (`getBusinessLocalDate()` → tenant `ThreadLocalContextUtil.getBusinessDate()`); Liquibase `0248_add_dates_to_client_identifier.xml:26-29`. AOS: `table:m_client_identifier` (9 cols, stale — Appendix G D2) |
| **CP-02** Savings deposit guard (D2, D11, D13) | `fineract-provider` `portfolio.savings.service.SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit` | [code-confirmed] | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:281` (method), `:289` (assemble), `:295` (`checkClientOrGroupActive`), `:307` (first business write `createAndPersistPaymentDetail`), `:310` (`handleDeposit`), `:313` (save). AOS: `mtd:…deposit(:Long:JsonCommand)` calledBy = 2 (App. G) |
| **CP-03** Savings withdrawal guard, incl. force-withdrawal (D2, D11, D13) | `…SavingsAccountWritePlatformServiceJpaRepositoryImpl.withdrawal` + `.forceWithdrawal` | [code-confirmed] | `withdrawal` :354, `createAndPersistPaymentDetail` :368, `assembleFrom` :372, `checkClientOrGroupActive` :377, `handleWithdrawal` :388, save :391; `forceWithdrawal` :419, payment-detail :433, assemble :437, check :442, handleWithdrawal :454, save :457. AOS: each calledBy = 1 (App. G) |
| **CP-04** Loan repayment guard with REPAYMENT-only predicate (D4, D11, D13) | `fineract-provider` `portfolio.loanaccount.service.LoanWritePlatformServiceJpaRepositoryImpl` | [code-confirmed] | `makeLoanRepayment` :982-987 (delegates, `chargeRefundChargeType=null`); `makeLoanRepaymentWithChargeRefundChargeType` :1121, validate :1124-1125, assemble :1145, first write `createAndPersistPaymentDetail` :1146, `makeRepayment` :1151. AOS: calledBy = 5 / 2 (App. G) |
| **CP-05** Customer account-transfer guard on `create` only (D5, D11) | `fineract-provider` `portfolio.account.service.AccountTransfersWritePlatformServiceImpl.create` | [code-confirmed] | `create` :102, payment-detail :120, savings→savings assemble :132 / withdrawal :137 / deposit :143; savings→loan assemble :159 / withdrawal :164 / repayment :176; **loan→savings refund branch :185-204** (exempt); `transferFunds` :285 (system path, unguarded). AOS: `create` calledBy = 1; `transferFunds` calledBy = 15 (App. G) |
| **CP-06** Configuration surface `@ConfigurationProperties` + independent auto-config registration (D7, D12, D16) | new `CredentialExpiryProperties` + `@AutoConfiguration`/imports file; `custom/abnk` build files | [code-confirmed] | Precedent `AbnkLocalizationAutoConfiguration.java:25-27` (`@AutoConfiguration`, `@ConditionalOnProperty("abnk.localization.enabled")`), imports file `…/AutoConfiguration.imports:1`; `custom/abnk/localization/starter/dependencies.gradle:20-22`; `fineract-provider/dependencies.gradle:27,48` |
| **CP-07** Dedicated exception + dedicated registered mapper for **top-level** code (D8) | `fineract-core` `infrastructure.core.exception` + `infrastructure.core.exceptionmapper` | [code-confirmed] | `PlatformDomainRuleExceptionMapper.java:47-53` → `ApiGlobalErrorResponse.domainRuleViolation`; `ApiGlobalErrorResponse.java:134-140` hard-codes top-level `validation.msg.domain.rule.violation` at `:139` while the exception code lands only inside `errors[]` (`:70`, `:204-209`) |
| **CP-08** Command-origin/exemption carrier for `/batch`, bulk-import and listener paths (D6) | `fineract-core` command pipeline + bulk-import handlers + batch executor | [code-confirmed] | `SynchronousCommandProcessingService.java:131-159` (idempotency check → audit row → handler); `BatchApiResource.java:88-105` → `BatchApiServiceImpl.java:244,262`; `SavingsTransactionImportHandler.java:135-148`; `LoanRepaymentImportHandler.java:122-132`; `GLIMBulkRepaymentCommandHandler.java:42` |
| **CP-09** Gateway customer-channel error propagation (so a credential block is not turned into 502/generic 400) | `abnk-system` `gateway.transfer.TransferService`, `gateway.customer.SavingsController`, `CustomerChannelAdvice` | [code-confirmed] | `TransferService.java:139-167` (4xx→`badRequest(downstreamMessage)`, ≥5xx→`gateway502`), `:178-196`; `SavingsController.java:140-148` (non-OK → `IllegalStateException` → 502); `CustomerChannelAdvice.java:16-20`; `LoanController.java:252-262`; `MeController.java:25`. AOS snapshot `b30ea43d-…` (App. G) |

---

## 2. Data-Line Adjustment Impact Analysis

### 2.1 DB dark lines (mandatory, separate table)

| Affected table | Column/PK change | Related Mapper | Related entity | Evidence grade | Evidence |
|----------------|------------------|----------------|----------------|----------------|----------|
| `m_client_identifier` | **read-only** (`id`, `document_type_id`, `expiry_date`, `status`); no DDL change planned. AOS `Table.columns` is **stale** (missing `expiry_date`,`issuance_date`,`status`,`active`) | none (repo has 0 MyBatis mappers; S2 §5) | `cls:org.apache.fineract.portfolio.client.domain.ClientIdentifier` | [code-confirmed] | AOS `query Table name=m_client_identifier` raw=1 object, columns = `id,client_id,document_type_id,document_key,description,createdby_id,lastmodifiedby_id,created_date,lastmodified_date` (App. G D2); authoritative `ClientIdentifier.java:53-66`; `0248_…xml:26-29` |
| `m_savings_account_transaction` | none (guarded writes must **not** persist on block) | none | `SavingsAccountTransaction` | [code-confirmed] | AOS `query Table name=m_savings_account_transaction` raw=1; write sites `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:313,391,457` |
| `m_loan_transaction` | none (blocked repayment writes no row) | none | `LoanTransaction` | [code-confirmed] | AOS `query Table name=m_loan_transaction` raw=1; write site `LoanWritePlatformServiceJpaRepositoryImpl.java:1151` |
| `m_account_transfer` / `m_account_transfer_transaction` | none (both legs absent on block) | none | `AccountTransferDetails` / `AccountTransferTransaction` | [code-confirmed] | AOS `query Table name=m_account_transfer_transaction` raw=1; save sites `AccountTransfersWritePlatformServiceImpl.java:153,182,203` |
| `m_payment_detail` | none persisted for a blocked request (see D11 finding on withdrawal/transfer ordering) | none | `PaymentDetail` | [code-confirmed] | persist sites `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:368,433`; `LoanWritePlatformServiceJpaRepositoryImpl.java:1146`; `AccountTransfersWritePlatformServiceImpl.java:120` |
| `m_appuser` / command-audit (`m_command_source`-family) | audit row **allowed** on rejection (D15) | none | `CommandSource` | [code-confirmed] | `SynchronousCommandProcessingService.java:138-140` (audit source saved before handler), `:159` (handler) |

### 2.2 Data sync impact

None. No ETL/reporting/downstream sync consumes `expiry_date`/`status` as a changed contract; this requirement only **reads** the existing columns. No column is added, dropped or retyped. (AOS `table:m_client_identifier` object unchanged.)

### 2.3 Data migration impact

None. `expiry_date`/`issuance_date` already exist via Liquibase `0248_add_dates_to_client_identifier.xml:26-29`; no backfill, no new changeset (D7 forbids a Liquibase seed for the switch). The stale AOS `Table.columns` is a **documentation gap only** and is worked around by reading the JPA entity as authoritative (S2 open item 1).

---

## 3. Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis | Evidence |
|----------------|-------------------------|------|---------------------------|-----------------|----------|
| `POST /v1/savingsaccounts/{savingsId}/transactions?command=deposit` | `SavingsAccountTransactionsApiResource.transaction` | modify (new 403) | none | Same route; valid customers unchanged; expired customer now 403 `error.msg.client.credential.expired`. Contract change = **new error response only**. | `SavingsAccountTransactionsApiResource.java:283-325`; AOS endpoint (App. G D5) |
| `POST /v1/savingsaccounts/{savingsId}/transactions?command=withdrawal` / `force-withdrawal` | same | modify (behaviour) | none | Same; both command variants routed at `:316-317`. | `…:313-322` |
| `POST /v1/loans/{loanId}/transactions?command=repayment` | `LoanTransactionsApiResource.executeLoanTransaction` | modify (behaviour) | none | Only `repayment` path blocked; `recoverypayment`/`goodwillCredit`/`downPayment`/`chargeRefund` stay allowed (D4). | `LoanTransactionsApiResource.java:285-311,570,579`; `LoanRecoveryPaymentCommandHandler.java:39-40` |
| `POST /v1/accounttransfers` | `AccountTransfersApiResource.create` | modify (behaviour) | none | Customer transfer blocked when source (debit) owner expired; loan→savings refund exempt (D5). | `AccountTransfersApiResource.java:85-97`; `AccountTransfersWritePlatformServiceImpl.java:185-204` |
| `POST /v1/batches` | `BatchApiResource.handleBatchRequests` | modify (behaviour: exempt) | none | Batch commands carry system origin; must bypass the guard (D6). Otherwise a batch replay of a customer flow would be blocked (false-block). | `BatchApiResource.java:88-105`; `BatchApiServiceImpl.java:244,262` |
| `BulkImportApiResource` (savings txns / loan repayment) | import handlers | modify (behaviour: exempt) | none | Build the **same** `CommandWrapper`s → reach the same service; must bypass via carrier (D6). | `SavingsTransactionImportHandler.java:135-148`; `LoanRepaymentImportHandler.java:122-132` |
| Gateway `POST /abnk/api/v1/accounts/{id}/transfer` | `TransferController.transfer` → `TransferService.transfer` | modify (error contract) | fineract HTTP | Gateway orchestrates withdrawal→deposit; a blocked debit currently surfaces as gateway 400/502, losing the machine code/differing status. Needs propagation of 403 + `error.msg.client.credential.expired`. | `TransferController.java:53-77`; `TransferService.java:70-78,139-167`; snapshot `b30ea43d-…` |
| Gateway FD funding withdrawal | `SavingsController.withdrawFromSource` | modify (error contract) | fineract HTTP | Non-OK → `IllegalStateException` → `CustomerChannelAdvice` 502, violating AC-03.1/AC-08.1 (must be 4xx, never 5xx). | `SavingsController.java:133-149`; `CustomerChannelAdvice.java:16-20` |

> Contract change is limited to a **new error response** (403 + top-level code). No success payload shape changes. The gateway propagation in CP-09 is a behavioural contract fix so the customer-facing response matches AC-08.

---

## 4. Call-Chain Evidence Table

| Direction | Level | Object (ID / FQN) | Description | Evidence grade | Evidence |
|-----------|-------|-------------------|-------------|----------------|----------|
| Upstream | 1 | `mtd:…savings.handler.DepositSavingsAccountCommandHandler.processCommand` | Direct caller of `deposit` | [code-confirmed] | AOS `calledBy` raw=2 (handler + `gsimDeposit`), App. G D1 |
| Upstream | 2 | `SavingsAccountTransactionsApiResource.transaction` via `logCommandSource` | HTTP `?command=deposit` | [code-confirmed] | `SavingsAccountTransactionsApiResource.java:314,324`; ontology calledBy of the handler = `[]` (command-bus dispatch; use `rg`/source, CK-16) |
| Upstream | 1 | `LoanRepaymentCommandHandler.processCommand` | caller of `makeLoanRepayment` | [code-confirmed] | `LoanRepaymentCommandHandler.java:47`; AOS `calledBy` raw=5 |
| Upstream | 1 | `LoanRecoveryPaymentCommandHandler` / `LoanDownPaymentCommandHandler` / `LoanGoodwillCreditCommandHandler` | sibling callers that must stay exempt | [code-confirmed] | recovery `:39-40`; down/goodwill pass non-REPAYMENT types |
| Upstream | 1 | `GLIMBulkRepaymentCommandHandler.processCommand` | group bulk repayment → `makeGLIMLoanRepayment` → `makeLoanRepayment(REPAYMENT,…,false)` | [code-confirmed] | `GLIMBulkRepaymentCommandHandler.java:42`; `LoanWritePlatformServiceJpaRepositoryImpl.java:975` |
| Upstream | 1 | `CreateAccountTransferCommandHandler.processCommand` | caller of `create` | [code-confirmed] | `CreateAccountTransferCommandHandler.java:39-41`; AOS raw=1 |
| Upstream | 1 | 15 system callers of `transferFunds` | standing instructions / interest transfer / FD-RD closure / guarantor / fee-charge transfer / disbursal | [code-confirmed] | AOS `calledBy` raw=15 (App. G D1); e.g. `ExecuteStandingInstructionsTasklet.java:136`, `TransferInterestToSavingsTasklet.java:50`, `DepositAccountDomainServiceJpa.java:227,304,389,477,533` |
| Downstream | 1 | `savingsAccountAssembler.assembleFrom` → `SavingsAccount.clientId()` | source-account owner for D5 | [code-confirmed] | `SavingsAccount.java:1965`; `AccountTransfersWritePlatformServiceImpl.java:291-313` |
| Downstream | 1 | `DateUtils.getBusinessLocalDate()` | single business-date source (D1) | [code-confirmed] | `DateUtils.java:238-240` |
| Downstream | 1 | `PlatformDomainRuleExceptionMapper.toResponse` → `ApiGlobalErrorResponse.domainRuleViolation` | legacy error landing (must **not** be used for CP-07) | [code-confirmed] | `PlatformDomainRuleExceptionMapper.java:47-53`; `ApiGlobalErrorResponse.java:139` |
| Downstream | 1 | `IdempotencyKeyResolver.resolve` / `exceptionWhenTheRequestAlreadyProcessed` | idempotency position relative to guard (D15) | [code-confirmed] | `SynchronousCommandProcessingService.java:131-133` |

---

## 5. Changed-File Impact List (Group A — authoritative for S4/S5/S6)

Paths relative to `/home/user1/workspace`. `NEW` files do not exist at baseline; `MOD` files exist and are edited. This list is the Group A contract; S4 may refine names/placement but must not drop a listed impact without recording why.

| # | File | Change type | Change point | Impact reason | Evidence |
|---|------|-------------|--------------|---------------|----------|
| 1 | `fineract/fineract-core/src/main/java/org/apache/fineract/portfolio/client/domain/ClientIdentifierExpiryView.java` (proposed projection) | NEW | CP-01 | Read-only projection selecting `id, document_type_id, expiry_date, status` without widening entity or exposing `document_key` (D10) | `ClientIdentifier.java:149,153`; `ClientIdentifierRepository.java:24-26` |
| 2 | `fineract/fineract-core/src/main/java/org/apache/fineract/portfolio/client/domain/ClientIdentifierRepository.java` | MOD | CP-01 | Add `@Query` projection finder (status=200, non-null expiry) with alias `identifierId` (not `id`) (D10/D17) | same |
| 3 | `fineract/fineract-core/src/main/java/org/apache/fineract/portfolio/client/service/ClientCredentialExpiryEvaluator.java` (proposed) | NEW | CP-01 | Deterministic predicate over `getBusinessLocalDate()`, grace arithmetic, null-client fail-open (D1/D13) | `DateUtils.java:238-240`; `ClientIdentifierStatus.java:29-31` |
| 4 | `fineract/fineract-core/src/main/java/org/apache/fineract/infrastructure/core/exception/ClientCredentialExpiredException.java` | NEW | CP-07 | Dedicated exception (no PII in message/args) (D8) | `AbstractPlatformException.java:26-45` pattern |
| 5 | `fineract/fineract-core/src/main/java/org/apache/fineract/infrastructure/core/exceptionmapper/ClientCredentialExpiredExceptionMapper.java` | NEW | CP-07 | `@Provider` mapper setting **top-level** `error.msg.client.credential.expired`, HTTP 403; leaves `AbstractPlatformDomainRuleException` on legacy path (D8) | `PlatformDomainRuleExceptionMapper.java:44-55`; `ApiGlobalErrorResponse.java:74-90,134-140` |
| 6 | `fineract/fineract-core/src/main/java/org/apache/fineract/infrastructure/core/configuration/CredentialExpiryProperties.java` (proposed, `@ConfigurationProperties(prefix="abnk.credential-expiry")`) | NEW | CP-06 | Keys `enabled` (true), `grace-days` (0), `document-types` (empty=all), fail-fast validation (D7) | `AbnkLocalizationAutoConfiguration.java:25-27` precedent |
| 7 | `fineract/fineract-core/src/main/java/org/apache/fineract/portfolio/client/service/CredentialExpiryGuard.java` (port/SPI, default impl in `fineract-core`) | NEW | CP-01/CP-06 | SPI in a module `fineract-provider` already depends on; impl bean supplied by `custom/abnk` starter without a new provider→custom edge (D9) | `fineract-provider/dependencies.gradle:27,48`; `custom/abnk/localization/starter/dependencies.gradle:21` |
| 8 | `fineract/fineract-core/src/main/java/org/apache/fineract/infrastructure/core/context/CommandOriginContext.java` (thread-local carrier) | NEW | CP-08 | Explicit origin carrier set at entry, cleared in `finally` (D6) | `SynchronousCommandProcessingService.java:131-159` |
| 9 | `fineract/fineract-provider/src/main/java/org/apache/fineract/portfolio/savings/service/SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | MOD | CP-02/CP-03 | Guard in `deposit`, `withdrawal`, `forceWithdrawal` before first write; hoist `assembleFrom` above `createAndPersistPaymentDetail` for withdrawal/force (D2/D11/D13) | `:281-313`, `:354-391`, `:419-457` |
| 10 | `fineract/fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java` | MOD | CP-04 | Guard in `makeLoanRepaymentWithChargeRefundChargeType` after `assembleFrom` (`:1145`) before payment-detail (`:1146`) with D4 predicate | `:1121-1153` |
| 11 | `fineract/fineract-provider/src/main/java/org/apache/fineract/portfolio/account/service/AccountTransfersWritePlatformServiceImpl.java` | MOD | CP-05 | Guard only savings-source branches of `create`; exempt loan→savings; do **not** guard `transferFunds` | `:100-206`, `:285` |
| 12 | `fineract/fineract-provider/src/main/java/org/apache/fineract/portfolio/savings/handler/*` / `fineract-loan/.../handler/*` / `fineract-core/.../batch/service/BatchApiServiceImpl.java` / bulk-import handlers | MOD | CP-08 | Set/clear origin carrier for batch, bulk-import and listener entry points (D6) | `BatchApiServiceImpl.java:244,262`; `SavingsTransactionImportHandler.java:135-148`; `LoanRepaymentImportHandler.java:132`; `GLIMBulkRepaymentCommandHandler.java:42` |
| 13 | `fineract/custom/abnk/localization/identity/dependencies.gradle` | MOD | CP-06 | New code needs `implementation(project(':fineract-core'))` (currently empty body `:20-21`) (D9/D16) | `custom/abnk/localization/identity/dependencies.gradle:20-21` |
| 14 | `fineract/custom/abnk/localization/starter/src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` | MOD | CP-06 | Register credential-expiry auto-config with an **independent** conditional (not piggybacking `abnk.localization.enabled`) (D7) | imports file `:1`; `AbnkLocalizationAutoConfiguration.java:27` |
| 15 | `abnk-system/channels/gateway/src/main/java/ai/amazingbank/gateway/transfer/TransferService.java` | MOD | CP-09 | Propagate 403 + `error.msg.client.credential.expired` instead of generic 400/502 for a blocked debit; no reversal on a credential block | `TransferService.java:139-167` |
| 16 | `abnk-system/channels/gateway/src/main/java/ai/amazingbank/gateway/customer/SavingsController.java` | MOD | CP-09 | FD funding withdrawal block must surface as 4xx (not 502 via `IllegalStateException`) | `SavingsController.java:140-148`; `CustomerChannelAdvice.java:16-20` |

> Deleted files: none. Test files are listed in §7 / Appendix B (CK-10) and are intentionally not part of the production changed-file contract.

---

## 6. Open-Item List and Clarification Questions

No **blocking** open item: every functional question is covered by a frozen `D#`. The items below are implementation constraints that S4 must resolve **within** the frozen decisions (they are not clarifications and do not reopen any `D#`).

| # | Open item | Existing evidence | Candidate answers | Impact triad (object/degree/scope) | Disposition |
|---|-----------|-------------------|-------------------|-------------------------------------|-------------|
| 1 | Withdrawal/force-withdrawal/transfer persist `m_payment_detail` **before** the account is assembled, so a naive guard is too late for "no business rows" | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:368` before `:372`; `:433` before `:437`; `AccountTransfersWritePlatformServiceImpl.java:120` before `:132/:159` | (a) hoist `assembleFrom` above payment-detail creation (validation order unchanged); (b) lightweight `clientId` lookup before payment-detail; (c) treat payment-detail as audit-like | object: 3 methods; degree: partial-row risk; scope: AC-02/03/05 + D11/D15 | **Constraint carried to S4** (D11 already fixes "before first business write") |
| 2 | Gateway maps downstream non-2xx to its own envelope (400/502), losing the machine code | `TransferService.java:148-154`; `SavingsController.java:143-147`; `LoanController.java:252-262` | (a) pass through fineract 403 body; (b) map known code to 403 `ApiError`; (c) dedicated handler | object: 2 gateway classes; degree: contract mismatch; scope: AC-03.1/05.1/08.1/08.4 | **CP-09** recorded; D8 fixes code/status, gateway must preserve it |
| 3 | `abnk.localization.enabled` gates the only provider→custom auto-config; a credential bean placed there would silently vanish when localization is off | `AbnkLocalizationAutoConfiguration.java:27`; `fineract-provider/dependencies.gradle:48` | (a) separate `@AutoConfiguration` gated only on `abnk.credential-expiry.enabled`; (b) default impl in `fineract-core` | object: config wiring; degree: feature silently off; scope: AC-07.2 + D7/D9 | **Constraint carried to S4** (D7 independent gating) |
| 4 | GLIM bulk repayment reaches the repayment guard through `makeLoanRepayment(REPAYMENT, …, false)` | `LoanWritePlatformServiceJpaRepositoryImpl.java:955-977`; `GLIMBulkRepaymentCommandHandler.java:42` | exempt via carrier (back-office bulk) OR accept block | object: 1 handler path; degree: false-block; scope: D3/D4/D6 | **Constraint carried to S4** — classified EXEMPT in Appendix D |
| 5 | AOS `Table.columns` for `m_client_identifier` is stale | App. G D2; `ClientIdentifier.java:53-66`; `0248_…xml:26-29` | use Java entity/Liquibase as source of truth | object: ontology only; degree: doc gap; scope: D10/CK-02 | **Closed by S2 open item 1**; Java authoritative |

No `[open]` evidence grade was used for any change point; every change point is `[code-confirmed]`.

---

## 7. Recommended Verification List (for S6 regression-gate coverage)

| # | Verification point | Related impact item | Suggested case |
|---|--------------------|---------------------|----------------|
| 1 | D1 boundary matrix: expiry<businessDate→BLOCK; ==→ALLOW; >→ALLOW; null→ALLOW; no active doc→ALLOW; mixed→BLOCK; inactive-only→ALLOW; grace arithmetic on business date | CP-01 / AC-01.1–01.4 | unit test on evaluator with a fixed tenant business date (`DateUtils` seam), assert no repository write |
| 2 | Determinism & side effects: same inputs → same result; evaluating creates no transaction row | CP-01 / AC-01.4 | unit + DB row-count before/after |
| 3 | Date source is `getBusinessLocalDate()`, not `LocalDate.now()` | CP-01 / D1 | test with overridden business date |
| 4 | Deposits blocked (savings + GSIM variant), zero rows/balance unchanged; valid customer succeeds | CP-02 / AC-02.1-02.2 | integration `POST /v1/savingsaccounts/{id}/transactions?command=deposit` + balance check |
| 5 | Withdrawal & force-withdrawal blocked, incl. FD funding; zero rows | CP-03 / AC-03.1-03.2 | integration (force + normal) + gateway FD funding |
| 6 | Loan repayment blocked; recovery/goodwill/down-payment/charge-refund still succeed | CP-04 / AC-04.1-04.2, D4 | integration per command |
| 7 | Transfer blocked on both legs; loan→savings refund exempt; destination owner never decides | CP-05 / AC-05.1-05.2, D5 | integration `/v1/accounttransfers` + savings→savings/savings→loan/loan→savings |
| 8 | Interest posting, fee/charge, standing instructions, COB, back-office postings not intercepted | CP-02..05 / AC-06.2-06.4, D3 | job/tasklet integration on an expired customer |
| 9 | Feature off = zero identifier lookup (no DB read) and baseline behaviour | CP-06 / AC-07.1, D12 | config test + datasource/query spy |
| 10 | Config fail-fast on negative grace / non-numeric / unknown token, naming property+value; defaults documented | CP-06 / AC-07.3, D7 | `ApplicationContextRunner` startup-failure test |
| 11 | Batch / bulk-import / listener paths exempt and carrier cleared in `finally` (no pooled-thread leak) | CP-08 / D6 | import-vs-API test + sequential calls on same thread |
| 12 | 403 + top-level `error.msg.client.credential.expired`, no stack/PII/document data, same shape for all four flows | CP-07/CP-09 / AC-08.1-08.4, D8 | MockMvc/IT asserting JSON `userMessageGlobalisationCode` top-level and absence of `documentKey`/expiry/type |
| 13 | Null client (group/GL) / unknown client fail-open, no throw | CP-01/CP-05 / D13 | group-lending + GL regression test |
| 14 | Audit row allowed, no business rows, idempotency not poisoned (retry after correction succeeds) | CP-02..05 / D15 | integration replay test with same/different idempotency key |
| 15 | Existing savings/lending suites pass with zero new failures | CP-02..05 / AC-06.5 | run `SavingsAccountWritePlatformServiceJpaRepositoryImplTest`, `AccountTransferTest`, `SavingsAccountForceWithdrawalTest`, loan suites |
| 16 | Quality gates: Checkstyle/SpotBugs/Spotless/license on `custom/abnk` (not exempt) and `fineract-core`/`fineract-provider` | all / D16 | `./gradlew checkstyleMain spotbugsMain spotlessCheck` |

---

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | Worker A (`worker_de_ids.s3_impact_aos`) | Initial with-AOS impact analysis; pending developer review. No sign-off field written. |

---

# Appendix A — Per-change-point 8-dimension analysis (D1–D8)

Evidence notation: AOS quote = `snapshot / exact command / raw count / cache file`; `file:line` is against commit `7b896ad631`.

### CP-01 — Credential-expiry evaluator + read-only projection (new)

- **D1 Call-chain interception points:** Not a guarded write; it is the decision used by CP-02..05. Its callers are the four guard insertion lines (`Savings…Impl:307/368/433`, `Loan…Impl:1146`, `AccountTransfers…Impl:120-159`). Business-date source `DateUtils.java:238-240`. AOS: nearest existing domain class `cls:…ClientIdentifier` (`query Class tableName=m_client_identifier` raw=1, App. G D2). No endpoint of its own — `N/A because` it is an in-process predicate, not an entry point.
- **D2 Data lines / FK / migrations:** Reads `m_client_identifier` only. AOS `query Table name=m_client_identifier` raw=1 (App. G D2), columns stale; authoritative `ClientIdentifier.java:53-66` + `0248_…xml:26-29`. Read-only projection required (D10) because the entity has no getters (`:149,153`). This AOS build exposes `fkReferences` (not `fkReferencedBy`, which returns `UNKNOWN_TYPE`); FK direction is taken from entity mappings (`@JoinColumn client_id :43`, `document_type_id :47`).
- **D3 Interface + contract landing point:** `N/A because` CP-01 has no HTTP contract; its BLOCKED result becomes HTTP in CP-07.
- **D4 Module dependency / SPI:** SPI/default impl in `fineract-core`; `fineract-provider` already depends on core (`fineract-provider/dependencies.gradle:27`). No provider→custom inversion. AOS `query Package name=org.apache.fineract.portfolio.client.domain` raw=1 (App. G D6). Build-file authority cited; package names not used to infer direction.
- **D5 Bypass/exclusions:** `N/A because` a pure predicate has no bypass entry points; bypass classes are handled at CP-08 for the flows that call it.
- **D6 Config/wiring:** evaluator reads `CredentialExpiryProperties` (CP-06) and is only invoked when `enabled=true` (D12 short-circuit before any identifier read — caller checks the flag).
- **D7 Build gates + tests:** `custom/abnk`/`fineract-core` are **not** exempt from Checkstyle/SpotBugs/Spotless (`build.gradle:601-605` disables checkstyle only for `:custom:acme:`; `:826-829` likewise for SpotBugs; Spotless license header `:568`). New files need the Apache license header. Nearest existing tests: `ClientWritePlatformServiceJpaRepositoryImplTest`.
- **D8 Verification:** §7 rows #1-#3; AC-01.1–01.4 + D1/D10/D13/D17.

### CP-02 — Savings deposit guard

- **D1:** `deposit` (`SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:281`). Assembly `:289`; `checkClientOrGroupActive` `:295`; first write `:307`; `handleDeposit` `:310`; save `:313`. Guard insertion after `:295` and before `:307`. Upstream: `DepositSavingsAccountCommandHandler.java:39-45` (AOS calledBy raw=2: handler + `gsimDeposit`, App. G D1) and HTTP `SavingsAccountTransactionsApiResource.java:314,324`. Command-bus dispatch means AOS `calledBy` of the handler is `[]` (raw=0, App. G D1); `rg` + `@CommandType` compensate. Transaction boundary: `@Transactional` `:279`.
- **D2:** writes `m_payment_detail` (`:307`), `m_savings_account_transaction` (`:313`); zero business rows on block. `m_savings_account_transaction` AOS raw=1 (App. G D2).
- **D3:** `POST /v1/savingsaccounts/{savingsId}/transactions?command=deposit` (AOS endpoint, App. G D5). Error lands via CP-07; the legacy `PlatformDomainRuleExceptionMapper` would emit the wrong top-level code (`ApiGlobalErrorResponse.java:139`).
- **D4:** guard code in provider; evaluator port in fineract-core (`dependencies.gradle:27`). No new custom edge.
- **D5:** GSIM alias (`gsimDeposit` `:268-276` loops `deposit`) is a deposit variant; import (`SavingsTransactionImportHandler.java:135-148`) and `/batch` reach the same handler → exempt by carrier (CP-08). Full table in Appendix D.
- **D6:** `N/A for this CP` (no config of its own; reads CP-06 flag; feature-off short-circuits before the read per D12).
- **D7:** Checkstyle/SpotBugs/Spotless apply to provider (`build.gradle:601-605,826-829`); existing unit test `SavingsAccountWritePlatformServiceJpaRepositoryImplTest.java:95`.
- **D8:** §7 rows #4, #9, #12, #14; AC-02.1-02.2.

### CP-03 — Savings withdrawal + force-withdrawal guard

- **D1:** `withdrawal` `:354` (payment-detail `:368`, assemble `:372`, check `:377`, handleWithdrawal `:388`, save `:391`); `forceWithdrawal` `:419` (payment-detail `:433`, assemble `:437`, check `:442`, handleWithdrawal `:454`, save `:457`). **D11 finding:** payment-detail is persisted before assembly, so assembly must be hoisted or a pre-read added; the guard must sit before `:368`/`:433` (Open item 1). Upstream: `WithdrawSavingsAccountCommandHandler.java:40`, `ForceWithdrawalSavingsAccountCommandHandler.java:40` (AOS raw=1 each, App. G D1); HTTP commands `:316-317`.
- **D2:** zero `m_savings_account_transaction` + zero `m_payment_detail` rows on block.
- **D3:** same HTTP route; 403 via CP-07.
- **D4:** provider→core edge (`dependencies.gradle:27`).
- **D5:** force-withdrawal is customer intent (D2) → blocked; batch/import exempt (`SavingsTransactionImportHandler.java:137-142`). Gateway transfer debit and FD-funding withdrawal are customer paths → blocked at this guard (response contract in CP-09).
- **D6:** `N/A for this CP` (reads CP-06 flag).
- **D7:** gates apply; `SavingsAccountForceWithdrawalTest` existing IT.
- **D8:** §7 rows #5, #9, #12, #14; AC-03.1-03.2.

### CP-04 — Loan repayment guard (REPAYMENT only)

- **D1:** `makeLoanRepayment` `:982` delegates to `makeLoanRepaymentWithChargeRefundChargeType` `:1121`; assemble `:1145`; payment-detail `:1146`; `makeRepayment` `:1151`. Guard between `:1145` and `:1146`. AOS calledBy: `makeLoanRepayment` raw=5 (DownPayment, GoodwillCredit, RecoveryPayment, Repayment handler, GLIM), `makeLoanRepaymentWithChargeRefundChargeType` raw=2 (`makeLoanRepayment` + `LoanChargeWritePlatformServiceImpl.loanChargeRefund`) (App. G D1). Predicate D4 excludes recovery (`isRecoveryRepayment=true` at `LoanRecoveryPaymentCommandHandler.java:39-40`), non-REPAYMENT types (down payment/goodwill), and charge refund (`chargeRefundType != null` — the refund caller).
- **D2:** `m_loan_transaction` raw=1 (App. G D2); zero rows on block.
- **D3:** `POST /v1/loans/{loanId}/transactions?command=repayment` (`LoanTransactionsApiResource.java:285-311`, routing `:570,579`).
- **D4:** provider→core edge.
- **D5:** `makeLoanBulkRepayment` (`:1171,1217`) calls `loanAccountDomainService.makeRepayment` **directly**, bypassing the guarded method → does not reach (collection-sheet/staff, D3). `GLIMBulkRepaymentCommandHandler` does reach → must be exempt by carrier (Open item 4).
- **D6:** `N/A for this CP`.
- **D7:** gates apply; existing loan IT suites (`ClientLoan…Repayment…`).
- **D8:** §7 rows #6, #9, #12, #14; AC-04.1-04.2.

### CP-05 — Account-transfer guard (create only)

- **D1:** `create` `:102`; guard only savings-source branches after assembling source owner (`:132`, `:159`); payment-detail `:120` is the D11 constraint (Open item 1). `transferFunds` `:285` is the system path and must stay unguarded — AOS calledBy raw=15 (App. G D1). `create` calledBy raw=1 (`CreateAccountTransferCommandHandler.java:41`).
- **D2:** `m_account_transfer`/`m_account_transfer_transaction` raw=1; zero rows (both legs) on block; save sites `:153,182,203`.
- **D3:** `POST /v1/accounttransfers` (`AccountTransfersApiResource.java:85-97`).
- **D4:** provider→core edge.
- **D5:** loan→savings refund branch `:185-204` exempt (D5); destination owner never consulted (only source `:132/:159`). `transferFunds` callers are standing instructions/COB/interest/fee/guarantor/disbursal → exempt because the guard is not there (D3/D5); list in Appendix D.
- **D6:** `N/A for this CP`.
- **D7:** gates apply; `AccountTransferTest` + `AccountTransferWithdrawalFeeTest` + `AccountTransferOverdraftTest` existing ITs.
- **D8:** §7 rows #7, #9, #12, #14; AC-05.1-05.2.

### CP-06 — Configuration surface + auto-config

- **D1:** `N/A because` configuration is not on any call chain; it gates CP-01 (D12 short-circuit).
- **D2:** none (no `c_configuration` seeding, D7).
- **D3:** `N/A because` no HTTP.
- **D4:** properties/auto-config may live in `fineract-core`/`fineract-provider`; optional impl bean in `custom/abnk:localization:identity` reached via the existing `starter` edge (`starter/dependencies.gradle:21`; `fineract-provider/dependencies.gradle:48`). `identity/dependencies.gradle:20-21` must gain `implementation(project(':fineract-core'))`.
- **D5:** `N/A because` no bypass surface.
- **D6:** keys `abnk.credential-expiry.enabled` (default true), `grace-days` (0), `document-types` (empty=all); `@ConfigurationProperties` only; invalid value fails startup naming property+value; independent conditional (Open item 3). Registration precedent `AutoConfiguration.imports:1`.
- **D7:** gates apply to `custom/abnk` (not exempt, `build.gradle:601-605,826-829`); license header required `:568`.
- **D8:** §7 rows #9-#10; AC-07.1-07.4.

### CP-07 — Dedicated exception + top-level mapper

- **D1:** `N/A because` error mapping is not a call-chain entry; it is reached on throw from CP-02..05.
- **D2:** `N/A because` no table read/write.
- **D3:** **core finding** — legacy `PlatformDomainRuleExceptionMapper.toResponse` (`:47-53`) calls `ApiGlobalErrorResponse.domainRuleViolation`, which hard-codes the top-level `userMessageGlobalisationCode` `validation.msg.domain.rule.violation` (`ApiGlobalErrorResponse.java:139`, field `:63`), while the exception's own code only appears in `errors[].userMessageGlobalisationCode` (`:70,204`). Therefore a dedicated exception + dedicated `@Provider` mapper is required to land `error.msg.client.credential.expired` **top-level** at HTTP 403 (D8). New mapper must not log document data.
- **D4:** mapper/exception in `fineract-core` (`exceptionmapper` package); `fineract-provider` already depends on core (`dependencies.gradle:27`). AOS `query Class name~=ExceptionMapper` raw=43 (App. G D3).
- **D5:** `N/A because` error mapping is shared but stateless; no bypass.
- **D6:** mapper is a Spring `@Provider @Component` (pattern `PlatformDomainRuleExceptionMapper.java:40-44`); no property.
- **D7:** gates apply; test point asserts top-level code.
- **D8:** §7 row #12; AC-08.1-08.4.

### CP-08 — Command-origin / exemption carrier

- **D1:** pipeline `SynchronousCommandProcessingService.java:131-133` idempotency, `:138-140` audit source, `:159` handler dispatch. Carrier must be set before handler and cleared in `finally`. AOS batch/import class queries: `query Class name~=Batch` raw=40, `name~=Import` raw=38 (App. G D5).
- **D2:** `N/A because` carrier is in-memory; no table (audit row handled at CP-02..05/D15).
- **D3:** `POST /v1/batches` (`BatchApiResource.java:88-105`) → `BatchApiServiceImpl.java:244,262`; batch responses wrap per-request status, so exemption must be at the command origin, not the endpoint.
- **D4:** carrier in `fineract-core`; batch service in `fineract-core`; import handlers in `fineract-provider` (both already depend on core).
- **D5:** this CP **is** D5: import (`SavingsTransactionImportHandler.java:135-148`, `LoanRepaymentImportHandler.java:122-132`), `/batch`, listener paths (`BulkImportEventListener`), collection-sheet/GLIM. Carrier lives in `ThreadLocal`, cleared in `finally` (D6); tests must prove no leak across pooled threads.
- **D6:** `N/A because` the carrier is not a config property.
- **D7:** gates apply; test point = import-vs-API.
- **D8:** §7 row #11; AC-06.x + D6.

### CP-09 — Gateway error propagation (abnk-system)

- **D1:** `TransferService.transfer` `:70-78` → `ownershipThenExecute` `:129-142` → `executeTransfer` `:144-169`; the withdrawal (blocked) short-circuits before deposit, so no partial transfer, but the response is 400/502 (`:148-154`). `SavingsController.withdrawFromSource` `:140-148` throws `IllegalStateException` → `CustomerChannelAdvice.java:16-20` 502.
- **D2:** `N/A because` gateway is stateless orchestration; no DB writes of its own (uses fineract `externalId` idempotency, `TransferService.java:27-34`).
- **D3:** customer contract: AC-08 requires 4xx + top-level code, never 5xx. Current code violates for FD funding (502) and loses the code for transfer (400 generic). Must propagate fineract 403 body/code.
- **D4:** cross-repo boundary is HTTP; `N/A because` `abnk-system` has no Gradle dependency on `fineract`. AOS gateway snapshot `b30ea43d-…` returns the classes (raw=1 each, App. G GW).
- **D5:** `N/A because` gateway calls fineract HTTP, not internal service methods; exemption logic is entirely CP-08 in fineract.
- **D6:** `N/A because` no config key; uses `abnk.fineract.base` (`FineractClient.java:35`).
- **D7:** `abnk-system/channels/gateway/build.gradle` has **no** Checkstyle/SpotBugs/Spotless (only `test` at `:63-64`); existing `TransferControllerTest.java` asserts 502/400/403 semantics and needs a credential-block case.
- **D8:** §7 row #12 (customer-facing); AC-03.1/05.1/08.1/08.4.

---

# Appendix B — Completed `s3-regression-checklist.md` (CK-01 … CK-16)

Mode declaration: **use-aos=on**. Every row below is PASS; there are **0 N/A** rows. Evidence mixes ontology ids (with snapshot + exact command + raw count, Appendix G) and named source reads where the ontology cannot model the fact (build scripts, mapper landing point, bypass flows, tests) — as permitted by checklist rule 9.

| ID | Category | Dimension | Result | Evidence (use-aos=on) |
|----|----------|-----------|--------|----------------------|
| CK-01 | Evaluator determinism & business-date semantics | D1, D8 | **PASS** | Business date `DateUtils.java:238-240` (`getBusinessLocalDate()` → tenant, not `LocalDate.now()`); boundary rule D1; AC-01.1-01.4. AOS `cls:…ClientIdentifier` + `query Class tableName=m_client_identifier` raw=1 (App. G D2). Side-effect proof = projection-only read (no save in evaluator design) + §7 row #2. |
| CK-02 | Repository read path / getters / projection / PII | D2 | **PASS** | `ClientIdentifier.java` exposes **no** `expiryDate`/`status`/`documentType` getters (only `documentKey()`:149, `documentTypeId()`:153) → projection required (D10). `ClientIdentifierRepository.java:24-26` empty. Active status constant `ClientIdentifierStatus.java:29-31` = 200. AOS `table:m_client_identifier` raw=1 (stale columns, App. G D2). Existing read services not reused (would expose `document_key`), D10. |
| CK-03 | Module dependency direction, SPI/port, cycles | D4 | **PASS** | `fineract-provider` depends on `fineract-core` (`fineract-provider/dependencies.gradle:27`) and on `custom:abnk:localization:starter` (`:48`); starter depends on identity (`custom/abnk/localization/starter/dependencies.gradle:21`). Port may live in core; impl bean in custom reached via the **existing** edge (no new provider→custom edge, D9). AOS package query raw=1 (App. G D6) corroborates only. |
| CK-04 | Each write flow: interception point, predicate, anchor precision | D1 | **PASS** | Guard-before-write anchors: deposit `:307`, withdrawal `:368`, force `:433`, repayment `:1146`, transfer `:120`; predicates D2/D4/D5. Shared siblings stay exempt (recovery/down-payment/goodwill/charge-refund; loan→savings; `transferFunds`). AOS `calledBy` raw counts in App. G D1. D11 ordering finding recorded (Open item 1). |
| CK-05 | Config surface and fail-fast validation | D6, D8 | **PASS** | Keys/defaults per D7; `@ConfigurationProperties` only; independent conditional (precedent `AbnkLocalizationAutoConfiguration.java:25-27`); invalid → startup failure naming property+value; disabled path = zero lookup (D12, short-circuit before evaluator). AC-07.1-07.4. |
| CK-06 | Auto-config registration and `@Bean` constructor ripple | D6 | **PASS** | Registration file `…/AutoConfiguration.imports:1`; independent `@AutoConfiguration` (CP-06); constructor injection into the three services ripples only through Spring `@Service` beans — no manual `new` site found for these services (`rg` shows Spring wiring only). `custom/abnk/localization/identity/dependencies.gradle:20-21` must be filled. |
| CK-07 | Bulk-import / system-origin bypass | D5 | **PASS** | Import handlers build the same `CommandWrapper`: `SavingsTransactionImportHandler.java:135-148`, `LoanRepaymentImportHandler.java:122-132`; `/batch` `BatchApiResource.java:88-105` → `BatchApiServiceImpl.java:244,262`; carrier (CP-08) set/cleared in `finally`. Full caller list in Appendix D. Test point §7 #11. |
| CK-08 | Dedicated exception + top-level error mapper | D3 | **PASS** | Legacy mapper hard-codes top-level code `ApiGlobalErrorResponse.java:139` via `PlatformDomainRuleExceptionMapper.java:47-53`; dedicated exception + registered mapper required (D8) to set `error.msg.client.credential.expired` top-level at 403. Landing point is source-only, as required. AOS `name~=ExceptionMapper` raw=43 (App. G D3). |
| CK-09 | Documentation and externalized defaults | D7, D8 | **PASS** | Doc must list `abnk.credential-expiry.enabled` (true), `grace-days` (0), `document-types` (empty), env mapping + rollout/rollback (AC-07.3). Property names bound by the `@ConfigurationProperties` prefix; planned doc path recorded in S4. Not N/A — AC-07.3 explicitly requires documentation. |
| CK-10 | Test coverage: existing gaps + new cases | D7, D8 | **PASS** | Existing: `SavingsAccountWritePlatformServiceJpaRepositoryImplTest.java:95`; ITs `AccountTransferTest`, `AccountTransferWithdrawalFeeTest`, `AccountTransferOverdraftTest`, `SavingsAccountForceWithdrawalTest`, `BatchApiTest`; mapper 403 path `FeignErrors.java`/`FeignLoanTestBase.java`. Gaps: no evaluator/guard/credential tests, no gateway credential case (`TransferControllerTest.java` only 502/400/403). AC→case table in §7. |
| CK-11 | Build quality gates | D7 | **PASS** | `build.gradle:462-464` apply checkstyle/spotbugs; `:601-605` disables **only** `:custom:acme:`; `:826-829` spotbugs exemption only `:custom:acme:`; Spotless license header `:568`; license text `:388-392`. **`custom/abnk` is NOT exempt**; new files need the Apache header. Gateway has no static gates (`build.gradle:63-64` test only). |
| CK-12 | Group/GL (`clientId == null`) and unknown-client fail-open | D5 | **PASS** | Owner source: `SavingsAccount.clientId()`:1965, `Loan.getClientId()`:1128; transfer source owner `AccountTransfersWritePlatformServiceImpl.java:132/159`. Null/unknown short-circuit per D13 (no throw, no block). Regression tests: group-lending + GL suites in §7 #13. |
| CK-13 | Read-replica / isolation / transaction visibility | D2, D8 | **PASS** | Guarded methods are `@Transactional` (`Savings…:279,352,417`; `Loan…:1119`; `AccountTransfers…:100`). `RoutingDataSource.java:39-41` routes **per tenant**, not read/write replica; no lagging replica split. Evaluator read participates in the same transaction → sees the just-read state; blocked write rolls back (no partial rows). |
| CK-14 | Idempotency / retry / audit persistence | D1, D2 | **PASS** | Idempotency key resolved + duplicate check **before** handler (`SynchronousCommandProcessingService.java:131-133`); audit source saved `:138-140`; handler `:159`. A rejected request may keep the audit row (D15) but writes no business rows; a corrected retry must use a new key (documented). Test point §7 #14. |
| CK-15 | Out-of-scope flow list (explicit non-impacts) | D5 | **PASS** | Every S1 exclusion enumerated with entry + reach verdict in Appendix D (interest, fee/charge, standing instructions/COB, system disbursement, maturity payout, back-office, GL/internal). Each marked "does not reach" or "reaches but exempt". |
| CK-16 | Reverse enumeration of ALL callers | D1, D5 | **PASS** | AOS `calledBy` on all 9 guarded/related methods (App. G D1) **plus** `rg` cross-check (command-bus handlers invisible to ontology: handler calledBy raw=0). Full caller classification in Appendix D; overloads: method ids carry signatures; `LoanTransactionsApiResource.executeLoanTransaction` external-id overload (`:339`) funnels into the same private `executeTransaction`. |

**Checklist summary:** PASS = 16, N/A = 0, blank = 0.

---

# Appendix C — Cross-cutting matrix (rows = D1–D8, columns = CP-01…CP-09)

| Dimension \ Change point | CP-01 evaluator+read | CP-02 deposit | CP-03 withdrawal/force | CP-04 repayment | CP-05 transfer | CP-06 config/autoconfig | CP-07 exception+mapper | CP-08 origin carrier | CP-09 gateway error |
|---|---|---|---|---|---|---|---|---|---|
| **D1 Call-chain interception** | `query Class tableName=m_client_identifier` raw=1; `DateUtils.java:238-240`; predicate D1 | `calledBy` raw=2 (App. G D1); guard before `:307`; HTTP `:314,324` | `calledBy` raw=1 each; guard before `:368`/`:433` | `calledBy` raw=5/2; guard between `:1145/:1146` | `create` raw=1; `transferFunds` raw=15 (unguarded) | N/A because config is not on a call chain; gates evaluator (D12) | N/A because mapper is reached on throw, not an entry | pipeline `:131-159`; batch/import entries App. G D5 | `TransferService.java:70-167`; `SavingsController.java:140-148` |
| **D2 Data lines / FK / migrations** | `table:m_client_identifier` raw=1 (stale); `ClientIdentifier.java:53-66`; `0248_…xml:26-29` | zero rows: `m_payment_detail` `:307`, `m_savings_account_transaction` `:313` | zero rows: `:368/:391` and `:433/:457` | zero rows `m_loan_transaction` `:1146/:1151` | zero rows `m_account_transfer*` `:153/182/203` | N/A because no `c_configuration`/Liquibase seed (D7) | N/A because no table I/O | N/A because carrier is in-memory (audit row handled at flows via D15) | N/A because gateway has no DB writes (HTTP only) |
| **D3 Interface + contract landing** | N/A because predicate has no HTTP; contract owned by CP-07 | `POST /savingsaccounts/{id}/transactions?command=deposit`; 403 via CP-07 | same route `:316-317`; 403 via CP-07 | `POST /loans/{id}/transactions?command=repayment` `:285-311`; 403 via CP-07 | `POST /accounttransfers` `:85-97`; 403 via CP-07 | N/A because no interface | **core**: legacy top-level `validation.msg.domain.rule.violation` `ApiGlobalErrorResponse.java:139`; new mapper sets top-level `error.msg.client.credential.expired` @403 | batch envelope `BatchApiServiceImpl.java:244,262` (per-request status) | customer contract: must be 4xx+code, current 400/502 (`TransferService.java:148-167`; `CustomerChannelAdvice.java:16-20`) |
| **D4 Module dependency / SPI** | port in `fineract-core`; provider→core `dependencies.gradle:27`; pkg raw=1 | provider→core `:27` | provider→core `:27` | provider→core `:27` | provider→core `:27` | identity→core needed (`identity/dependencies.gradle:20-21`); starter→identity `:21`; provider→starter `:48` | core (`exceptionmapper`), provider→core `:27` | core + provider both depend on core | N/A because cross-repo HTTP; no Gradle edge |
| **D5 Bypass / exclusion entry points** | N/A because predicate has no entry points | GSIM alias + import + `/batch` → exempt (D6/D2); Appendix D | import + gateway debit; Appendix D | recovery/goodwill/down-payment exempt (D4); bulk repayment does not reach; GLIM carrier (Open item 4) | loan→savings exempt; `transferFunds` 15 system callers exempt; Appendix D | N/A because no bypass surface | N/A because stateless mapper | **this CP defines it**: import/`/batch`/listener set+clear in `finally` (D6) | N/A because gateway bypass surface is CP-08 in fineract |
| **D6 Config / wiring / auto-config** | reads `enabled` before read (D12) | N/A for this CP (uses CP-06) | N/A for this CP | N/A for this CP | N/A for this CP | keys/defaults D7; `@ConfigurationProperties`; independent conditional; imports `:1`; precedent `AbnkLocalizationAutoConfiguration.java:25-27` | `@Provider @Component` pattern `PlatformDomainRuleExceptionMapper.java:40-44`; no property | N/A because carrier is not config | N/A because uses `abnk.fineract.base` `FineractClient.java:35` |
| **D7 Build gates + tests** | gates `build.gradle:601-605,826-829,568`; new unit tests | same; `Savings…ImplTest.java:95` | same; `SavingsAccountForceWithdrawalTest` | same; loan IT suites | same; `AccountTransferTest` | same; `custom/abnk` not exempt | same; mapper test point | same; import-vs-API test | no gates (`gateway/build.gradle:63-64`); `TransferControllerTest.java` needs credential case |
| **D8 Verification plan (AC + D#)** | §7 #1-3 (AC-01.x; D1/D10/D13/D17) | §7 #4,#9,#12,#14 (AC-02.x; D2/D11/D13/D15) | §7 #5,#9,#12,#14 (AC-03.x; D2/D11/D15) | §7 #6,#9,#12,#14 (AC-04.x; D4/D11) | §7 #7,#9,#12,#14 (AC-05.x; D5/D11) | §7 #9-#10 (AC-07.x; D7/D12/D16) | §7 #12 (AC-08.x; D8) | §7 #11 (AC-06.x; D6) | §7 #12 (AC-03.1/05.1/08.x; D8/D14) |

No blank cell; each N/A has an explicit reason.

---

# Appendix D — Reverse-enumeration false-block risk table

Guard placement: inside **`SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit/withdrawal/forceWithdrawal`**, **`LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepaymentWithChargeRefundChargeType`**, and **`AccountTransfersWritePlatformServiceImpl.create`** (savings-source branches only). **`transferFunds` is intentionally not guarded.**

## D.1 `deposit(:Long:JsonCommand)`

| Caller (FQN) | Entry type | Reaches guard? | Blocked / exempt | Evidence (`file:line`, `mtd:` id) |
|---|---|---|---|---|
| `SavingsAccountTransactionsApiResource` (command=deposit) → `DepositSavingsAccountCommandHandler` | HTTP resource | yes | **BLOCKED** | `SavingsAccountTransactionsApiResource.java:314`; AOS `mtd:…DepositSavingsAccountCommandHandler.processCommand` calledBy raw=2 (App. G D1) |
| `GSIMDepositCommandHandler` → `gsimDeposit` → `deposit` | HTTP resource (GSIM alias) | yes | **BLOCKED** (deposit variant; group account with null client → D13 fail-open) | AOS `cb-gsimDeposit` raw=1 (App. G D1); `Savings…Impl:268-276` |
| `SavingsTransactionImportHandler` (bulk import) | bulk-import handler | yes | **EXEMPT** (D6) | `SavingsTransactionImportHandler.java:135-148` |
| `BatchApiResource` → `BatchApiServiceImpl` | `/batch` | yes | **EXEMPT** (D6) | `BatchApiResource.java:88-105`; `BatchApiServiceImpl.java:244,262` |
| `SavingsAccountWritePlatformServiceJpaRepositoryImplTest` | test | yes | **EXEMPT** (test) | `…ImplTest.java:95` |

## D.2 `withdrawal(:Long:JsonCommand)`

| Caller (FQN) | Entry type | Reaches guard? | Blocked / exempt | Evidence |
|---|---|---|---|---|
| `SavingsAccountTransactionsApiResource` (command=withdrawal) → `WithdrawSavingsAccountCommandHandler` | HTTP resource | yes | **BLOCKED** | `…:316`; handler `:40`; AOS raw=1 |
| `SavingsTransactionImportHandler` (withdrawal) | bulk-import | yes | **EXEMPT** (D6) | `SavingsTransactionImportHandler.java:137-142` |
| `BatchApiServiceImpl` | `/batch` | yes | **EXEMPT** (D6) | `BatchApiServiceImpl.java:244,262` |
| Gateway `TransferService.executeTransfer` (transfer debit leg) | HTTP (gateway→fineract) | yes | **BLOCKED** (customer transfer debit) | `TransferService.java:146-154` |
| Gateway `SavingsController.withdrawFromSource` (FD funding) | HTTP (gateway→fineract) | yes | **BLOCKED** (customer FD funding) | `SavingsController.java:140-148` |

## D.3 `forceWithdrawal(:Long:JsonCommand)`

| Caller (FQN) | Entry type | Reaches guard? | Blocked / exempt | Evidence |
|---|---|---|---|---|
| `ForceWithdrawalSavingsAccountCommandHandler` (command=force-withdrawal) | HTTP resource | yes | **BLOCKED** (D2 historical decision: force is customer intent) | `ForceWithdrawalSavingsAccountCommandHandler.java:40`; `SavingsAccountTransactionsApiResource.java:317`; AOS raw=1 |
| `BatchApiServiceImpl` | `/batch` | yes | **EXEMPT** (D6) | `BatchApiServiceImpl.java:244,262` |

## D.4 `makeLoanRepayment` / `makeLoanRepaymentWithChargeRefundChargeType`

| Caller (FQN) | Entry type | Reaches guard? | Blocked / exempt | Evidence |
|---|---|---|---|---|
| `LoanRepaymentCommandHandler` (command=repayment) | HTTP resource | yes | **BLOCKED** (REPAYMENT, recovery=false, chargeRefund=null) | `LoanRepaymentCommandHandler.java:47`; AOS raw=5 |
| `LoanRecoveryPaymentCommandHandler` (command=recoverypayment) | HTTP resource | yes | **EXEMPT** (D4: `isRecoveryRepayment=true`) | `LoanRecoveryPaymentCommandHandler.java:39-40` |
| `LoanDownPaymentCommandHandler` (command=downPayment) | HTTP resource | yes | **EXEMPT** (D4: type DOWN_PAYMENT) | `LoanDownPaymentCommandHandler.java:6,15-17` |
| `LoanGoodwillCreditCommandHandler` (command=goodwillCredit) | HTTP resource | yes | **EXEMPT** (D4: type GOODWILL_CREDIT) | `LoanGoodwillCreditCommandHandler.java:13-14` |
| `LoanChargeWritePlatformServiceImpl.loanChargeRefund` (command=chargeRefund) | HTTP resource | yes | **EXEMPT** (D4: `chargeRefundType != null`) | AOS `makeLoanRepaymentWithChargeRefundChargeType` calledBy raw=2 (App. G D1) |
| `GLIMBulkRepaymentCommandHandler` → `makeGLIMLoanRepayment` → `makeLoanRepayment(REPAYMENT,…,false)` | `/batch`-style group bulk repayment | yes | **EXEMPT** (D3/D6 back-office bulk; carrier needed — Open item 4) | `GLIMBulkRepaymentCommandHandler.java:42`; `LoanWritePlatformServiceJpaRepositoryImpl.java:955-977` |
| `makeLoanBulkRepayment` (CollectionSheet) → `loanAccountDomainService.makeRepayment` | back-office bulk | **no** (bypasses guarded method) | **EXEMPT** (does not reach; D3) | `LoanWritePlatformServiceJpaRepositoryImpl.java:1171,1217` |

## D.5 `AccountTransfersWritePlatformServiceImpl.create(:JsonCommand)`

| Caller (FQN) | Entry type | Reaches guard? | Blocked / exempt | Evidence |
|---|---|---|---|---|
| `AccountTransfersApiResource.create` → `CreateAccountTransferCommandHandler` | HTTP resource | yes (savings-source branches) | **BLOCKED** when source owner expired; **EXEMPT** for loan→savings refund branch (D5) | `AccountTransfersApiResource.java:85-97`; `CreateAccountTransferCommandHandler.java:39-41`; `AccountTransfersWritePlatformServiceImpl.java:185-204` |
| `BatchApiServiceImpl` | `/batch` | yes | **EXEMPT** (D6) | `BatchApiServiceImpl.java:244,262` |

## D.6 `transferFunds(:AccountTransferDTO)` — **not guarded** (D3/D5)

| Caller (FQN) | Entry type | Reaches guard? | Blocked / exempt | Evidence |
|---|---|---|---|---|
| `ExecuteStandingInstructionsTasklet` | scheduler/COB | no | **EXEMPT** (D3) | `ExecuteStandingInstructionsTasklet.java:136`; AOS raw=15 |
| `TransferInterestToSavingsTasklet` | scheduler/COB | no | **EXEMPT** (D3) | `TransferInterestToSavingsTasklet.java:50` |
| `TransferFeeChargeForLoansTasklet` | scheduler/COB | no | **EXEMPT** (D3) | AOS raw=15 |
| `DepositAccountDomainServiceJpa` (FD/RD closure, maturity, premature) | internal service | no | **EXEMPT** (D3) | `DepositAccountDomainServiceJpa.java:227,304,389,477,533` |
| `GuarantorDomainServiceImpl.transferAmount` | internal service | no | **EXEMPT** (D3) | AOS raw=15 |
| `LoanChargeWritePlatformServiceImpl.payLoanCharge` | internal service | no | **EXEMPT** (D3 fee/charge) | AOS raw=15 |
| `LoanWritePlatformServiceJpaRepositoryImpl.disburseLoan / bulkLoanDisbursal / disburseLoanToSavings` | internal service (system disbursement) | no | **EXEMPT** (D3) | AOS raw=15 |
| `DepositAccountWritePlatformServiceJpaRepositoryImpl.activateFDAccount/activateRDAccount` | internal service | no | **EXEMPT** (D3) | AOS raw=15 |
| `LoanWritePlatformServiceJpaRepositoryImplTest` (verifies `times(0)`) | test | no | **EXEMPT** (test) | `…ImplTest.java:503` |

## D.7 Out-of-scope families (CK-15, one row each)

| S1 exclusion | Entry | Reaches guard? | Verdict | Evidence / D# |
|---|---|---|---|---|
| Interest accrual/posting | `SavingsAccountPostInterestServiceImpl.postInterest:46`; interest jobs | no | does not reach (posting path does not call guarded methods) | D3; S1 item 06 |
| Fee/charge assessment/posting | `ChargeWritePlatformServiceJpaRepositoryImpl` `:75`; `payCharge`/`applyAnnualFee` | no | does not reach | D3 |
| Scheduled/standing instructions, COB | `ExecuteStandingInstructionsTasklet`; COB tasklets | no | `transferFunds` unguarded; exempt | D3/D6 |
| System disbursements / maturity payouts | `disburseLoan*`, `handleFDAccountMaturityClosure` | no | does not reach guard (uses `transferFunds`) | D3 |
| Back-office operator postings / admin corrections | collection-sheet, GLIM bulk, charge-refund | partially reaches | EXEMPT via D3/D4 (+ carrier D6) | D3/D4 |
| GL / internal postings | GL journal paths | no | does not reach | D3 |
| Read-only access (balance/statement/history) | GET resources | no | no guarded write | S1 exclusion; `query Method endpointInfo` GET rows |
| Interop / non-customer API channels | `InteropApiResource.performTransfer/loanRepayment` | separate channel, not changed | explicit non-impact | D14; AOS endpoint query (App. G D5) |

---

# Appendix E — Per-change-point `D#` mapping

| Change point | Implements (primary) | Also constrained by | Contradiction check |
|---|---|---|---|
| CP-01 evaluator + read projection | **D1** (predicate/boundary/business date), **D10** (read-only projection, no entity widening, no `document_key`), **D17** (ACTIVE=200, alias `identifierId` not `id`) | D12 (no lookup when off), D13 (null client fail-open) | none |
| CP-02 deposit guard | **D2** (deposit blocks), **D11** (guard before first write) | D13, D15 | none |
| CP-03 withdrawal/force guard | **D2** (withdrawal + force), **D11** | D13, D15 | none |
| CP-04 loan repayment guard | **D4** (REPAYMENT, not recovery, `chargeRefundType == null`), **D11** | D13, D15 | none |
| CP-05 transfer guard | **D5** (source-owner only; loan→savings exempt), **D11** | D13, D15 | none |
| CP-06 config + auto-config | **D7** (keys/defaults/fail-fast/independent gating), **D12** (off = zero lookup) | D9, D16 | none |
| CP-07 exception + mapper | **D8** (403 + top-level `error.msg.client.credential.expired`; dedicated mapper) | D16 | none |
| CP-08 origin carrier | **D6** (batch/import/listener exempt; set/clear in `finally`) | D3, D5 | none |
| CP-09 gateway propagation | **D8** (customer-facing 4xx + code), **D14** (channel scope recorded) | D16 | none |

All binding decisions D1–D18 are either implemented (D1–D17 as above) or are process/reporting rules satisfied by this report: **D18** = token accounting (Appendix H). No change point contradicts a frozen decision.

---

# Appendix F — Self-check record (content first, form second, then red-team)

## F.1 Content check

- Every row of Appendix B (CK-01…CK-16) is **PASS**; **0** N/A rows and **0** blank rows.
- Every cell of Appendix C (D1–D8 × CP-01…CP-09) contains evidence or an explicit "N/A because …"; no blank cell.
- Every guarded method has a complete caller classification in Appendix D (deposit, withdrawal, force-withdrawal, repayment, transfer-create, plus the unguarded `transferFunds`).
- Every change point names its implementing `D#` (Appendix E); no contradiction with a frozen decision.
- **Red-team question — "Which known key-point category did I not even look for?"** Categories explicitly checked: command-bus dispatch invisible to `calledBy` (CK-16), GSIM alias deposit (CK-04), force-withdrawal (D2), recovery/goodwill/down-payment/charge-refund repayment variants (D4), loan→savings refund (D5), `transferFunds` 15 system callers (D3), `/batch` + bulk-import + listener carrier (D6/CK-07), GLIM bulk repayment (Open item 4), group/GL null client (D13/CK-12), error-path audit/idempotency (D15/CK-14), legacy mapper top-level code (D8/CK-08), stale AOS table columns (CK-02), build-gate exemption (CK-11), and the **gateway error envelope** (CP-09). The one category I initially almost missed was **CP-09** — the customer transfer and FD-funding flows are orchestrated in `abnk-system`, not in `fineract`, so a fineract-only analysis would miss that a 403 can be converted to 502/400 at the gateway. It is now a first-class change point with evidence (`TransferService.java:148-167`, `SavingsController.java:140-148`, `CustomerChannelAdvice.java:16-20`).
- **Second red-team candidate:** a naive guard placed after `createAndPersistPaymentDetail` would violate "no business rows". Refuted by reading write order: `:307` (deposit) vs `:368/:433` (withdrawal/force) vs `:120` (transfer) → recorded as Open item 1 with the D11 constraint.

## F.2 Form check

- Every change point maps to at least one AOS node/command **or** a named source read where the ontology cannot model the fact (D3/D4/D7/D8 are partially source-only by design), **and** a `file:line`.
- Every cited `file:line` was re-verified against the current checkout at `7b896ad631` (grep/awk reads in this session), not reused from S1/S2.
- Unsupported/speculative points were dropped: no claim that the gateway transfer uses `/v1/accounttransfers` (it does **not** — it orchestrates withdrawal→deposit, `TransferService.java:144-167`); no claim that `transferFunds` should be guarded (it must not be).
- AOS provenance is complete and cache-bound (Appendix G); no AOS result was taken from static grep alone for a relation claim.

## F.3 Decision check

- No finding contradicts a `D#`. Where the baseline wiring conflicts with D7 (auto-config piggybacks `abnk.localization.enabled`), the requirement is expressed as an **S4 constraint inside D7**, not as a reopened decision.
- No clarification was raised: every new fact is covered by an existing `D#` or is an implementation constraint.

---

# Appendix G — AOS provenance ledger (snapshot + exact command + raw count + cache file)

All queries were run in **server mode** (`aos server status` → server, tenant `amazingbank`, role `member`, reachable). Every entry is pinned with `--snapshot <id>`. Raw results are cached read-only under `/tmp/aos-REQ-001-*.json` with envelope `{cache_key:{dimension,query,content_hash},snapshot,command,raw}`; no cache file was overwritten. `content_hash = sha256(snapshotId + "\n" + dimension + "\n" + query_text)`.

Primary snapshot: `2586b612-f8b5-4458-912b-48f0bfae88be` (fineract).
Supplementary snapshot: `b30ea43d-cd7d-443a-964f-b41f896b0dec` (abnk-system).

## D1 — Call-chain interception

| # | Exact command (canonical, `--snapshot` omitted here, appended in cache/command) | Raw count | Cache file |
|---|---|---|---|
| D1-a | `link calledBy --src "mtd:org.apache.fineract.portfolio.savings.service.SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit(:Long:JsonCommand)" --field "id,name,filePath"` | 2 | `/tmp/aos-REQ-001-d1-c15ab3b75164.json` |
| D1-b | `link calledBy --src "mtd:...SavingsAccountWritePlatformServiceJpaRepositoryImpl.withdrawal(:Long:JsonCommand)" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-d1-75b23e0ba6aa.json` |
| D1-c | `link calledBy --src "mtd:...SavingsAccountWritePlatformServiceJpaRepositoryImpl.forceWithdrawal(:Long:JsonCommand)" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-d1-60fe62ac6fb6.json` |
| D1-d | `link calledBy --src "mtd:...LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment(:LoanTransactionType:Long:JsonCommand:boolean)" --field "id,name,filePath"` | 5 | `/tmp/aos-REQ-001-d1-d764486ad8be.json` |
| D1-e | `link calledBy --src "mtd:...LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepaymentWithChargeRefundChargeType(:LoanTransactionType:Long:JsonCommand:boolean:String)" --field "id,name,filePath"` | 2 | `/tmp/aos-REQ-001-d1-9f22d98679b7.json` |
| D1-f | `link calledBy --src "mtd:...AccountTransfersWritePlatformServiceImpl.create(:JsonCommand)" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-d1-708cf8468e3e.json` |
| D1-g | `link calledBy --src "mtd:...AccountTransfersWritePlatformServiceImpl.transferFunds(:AccountTransferDTO)" --field "id,name,filePath"` | 15 | `/tmp/aos-REQ-001-d1-fc9d418c9cca.json` |
| D1-h | `link calledBy --src "mtd:...LoanWritePlatformServiceJpaRepositoryImpl.makeLoanBulkRepayment(:CollectionSheetBulkRepaymentCommand)" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-d1-6cbb0902af5b.json` |
| D1-i | `link calledBy --src "mtd:...SavingsAccountWritePlatformServiceJpaRepositoryImpl.gsimDeposit(:Long:JsonCommand)" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-d1-3b2aaeba3cb9.json` |
| D1-j | handler `calledBy` (Deposit/Withdraw/Force/Repay/TransferCreate `.processCommand`) | 0 / 0 / 0 / 0 / 0 | `/tmp/aos-REQ-001-d1-0e9816470956.json`, `-6b782e520479`, `-3cc6bc3b0b93`, `-dabbcdd1c4bc`, `-9d442aed0c5e` |

## D2 — Data lines / FK / migrations

| # | Exact command | Raw count | Cache file |
|---|---|---|---|
| D2-a | `query Table --where "name=m_client_identifier" --field "id,name,columns"` | 1 (9 columns; **missing** `issuance_date`,`expiry_date`,`status`,`active`) | `/tmp/aos-REQ-001-d2-f55a100a07f6.json` |
| D2-b | `query Class --where "tableName=m_client_identifier" --field "id,name,filePath"` | 1 (`cls:...ClientIdentifier`) | `/tmp/aos-REQ-001-d2-882c6d4d18a6.json` |
| D2-c | `query Table --where "name=m_savings_account_transaction"`; `name=m_loan_transaction`; `name=m_account_transfer_transaction`; `name=m_payment_detail` | 1 each | `/tmp/aos-REQ-001-work/d2d6/t-*.json` (raw outputs; table names verified) |

> Note: `link fkReferencedBy` is **not supported** by this AOS build (`400 UNKNOWN_TYPE`; available names include `fkReferences`). FK direction was therefore taken from JPA mappings (`ClientIdentifier.java:42-48`), not invented.

## D3 — Interface + contract landing point

| # | Exact command | Raw count | Cache file |
|---|---|---|---|
| D3-a | `query Class --where "name~=ExceptionMapper" --field "id,name,filePath"` | 43 | `/tmp/aos-REQ-001-d3-a5a89360ad7d.json` |
| D3-b | `query Class --where "name=PlatformDomainRuleExceptionMapper" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-d3-4c1ce3a578e8.json` |
| D3-c | `query Class --where "name=ApiGlobalErrorResponse" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-d3-2f3038291d51.json` |

## D4 — Module dependency / SPI

| # | Exact command / read | Raw count | Cache file |
|---|---|---|---|
| D4-a | `query Package --where "name=org.apache.fineract.portfolio.client.domain" --field "id,name"` | 1 | `/tmp/aos-REQ-001-d6-34216001afbd.json` |
| D4-b | read `fineract-provider/dependencies.gradle:27,48`; `fineract-savings/dependencies.gradle:27`; `fineract-loan/dependencies.gradle:27`; `custom/abnk/localization/starter/dependencies.gradle:21`; `custom/abnk/localization/identity/dependencies.gradle:20-21` | source-only | n/a (build scripts) |

## D5 — Bypass / exclusion entry points

| # | Exact command | Raw count | Cache file |
|---|---|---|---|
| D5-a | `query Method --where "endpointInfo" --field "id,name,filePath,endpointInfo.path,endpointInfo.httpMethod"` | 976 (filtered to POST `/v1/savingsaccounts/{savingsId}/transactions`, `/v1/loans/{loanId}/transactions`, `/v1/accounttransfers`) | `/tmp/aos-REQ-001-d5-7f8443d1c976.json` |
| D5-b | `query Class --where "name~=Batch" --field "id,name,filePath"` | 40 | `/tmp/aos-REQ-001-d5-22e58b8a617c.json` |
| D5-c | `query Class --where "name~=Import" --field "id,name,filePath"` | 38 | `/tmp/aos-REQ-001-d5-be09865a1ae4.json` |

## D6 — Config / wiring / auto-config

| # | Exact command | Raw count | Cache file |
|---|---|---|---|
| D6-a | `query Class --where "name=AbnkLocalizationAutoConfiguration" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-d6-283813e9b2e4.json` |
| D6-b | `query Package --where "name~=com.abnk" --field "id,name"` | 1 | `/tmp/aos-REQ-001-d6-3396cfbb60cc.json` |
| D6-c | read `.../AutoConfiguration.imports:1`; `AbnkLocalizationAutoConfiguration.java:25-27` | source-only | n/a |

## D7 — Build gates + tests

Source-only (ontology cannot model Gradle gates): `build.gradle:462-464,568,601-605,826-829`; `custom/abnk` **not** exempt; `abnk-system/channels/gateway/build.gradle:63-64`. Test tree `rg` (source-only) as listed in CK-10.

## D8 — Verification plan

Synthesised from ACs + D# (Appendix F/§7); no separate AOS query (it is a mapping artifact). It consumes D1–D7 evidence above.

## GW — Supplementary gateway snapshot `b30ea43d-cd7d-443a-964f-b41f896b0dec`

| # | Exact command | Raw count | Cache file |
|---|---|---|---|
| GW-a | `query Class --where "name=TransferService" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-gw-142ee56068e1.json` |
| GW-b | `query Class --where "name=SavingsController" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-gw-2bdb73e46928.json` |
| GW-c | `query Class --where "name=CustomerChannelAdvice" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-gw-ab9cc7bf51bf.json` |
| GW-d | `query Class --where "name=FineractClient" --field "id,name,filePath"` | 1 | `/tmp/aos-REQ-001-gw-6b98117d4453.json` |

---

# Appendix H — Token accounting (D18)

Command run in this task (`scripts/token_usage.sh`):

```
scripts/token_usage.sh task_0e5259cf-b4ae-473a-a520-d957fcb213fe
```

Result: `NO_USAGE_RECORD` for task id `task_0e5259cf-b4ae-473a-a520-d957fcb213fe`; daemon log glob `/root/.alink/daemon-*.log`, log date **2026-12-16**.

Per D18, `N/A` is therefore permitted for this report's own usage, with the task id and log date cited above. The PM/aggregator must still collect the S3 task-id table per the S3 action; this Worker-A report does not fabricate a token count.

---

*End of S3-impact-A.md (Worker A, with-AOS). AOS mandatory: satisfied — every change point carries pinned AOS provenance (value: snapshot id + exact command + raw count + cache file) and a `file:line`; source-only reads are limited to facts the ontology cannot model (build scripts, mapper landing point, bypass flows, tests), as the checklist permits.*
