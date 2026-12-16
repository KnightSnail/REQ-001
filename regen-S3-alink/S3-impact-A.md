# Fineract / ABNK-System — Impact Analysis Report (Worker A, with-AOS)

> Regeneration run against the CLEAN baseline. Requirement **REQ-001 — Customer credential expiry interception**.
> This S3 Worker A artifact is **independent** of the previously signed-off `../S3-impact-A.md`, `../S3-impact-B.md`, `../S3-impact-comparison.md`, which were not read, edited or overwritten.

## Metadata

| Item | Value |
|------|-------|
| Analysis date | 2026-12-16 |
| Target repos (located by path) | `fineract` (primary, clean HEAD `7b896ad631` = abnk/custom); `abnk-system` (gateway, supplementary, HEAD `ad5f828`) |
| Project root (path) | `/home/user1/workspace` |
| Clean worktrees read | `/tmp/fineract-clean` (git 7b896ad631), `/tmp/abnk-clean` (git ad5f828) — the contaminated live trees were not used |
| AOS switch (use-aos) | **on** |
| AOS snapshot (fineract) | `2586b612-f8b5-4458-912b-48f0bfae88be` (49,695 objects / 238,116 links; status=complete, completed 2026-12-16T12:03:42Z) |
| AOS snapshot (gateway) | `b30ea43d-cd7d-443a-964f-b41f896b0dec` (326 objects / 1,191 links; status=complete, completed 2026-12-12T15:08:41Z) |
| Change point | CP-01…CP-08 (deterministic expiry evaluator + read projection + port; savings deposit/withdrawal/force-withdrawal guards; loan-repayment guard; customer account-transfer guard; non-regression; config switch; clean 403 error contract) |
| Analysis method | AOS ontology reverse `calledBy` recursion + dimension-tagged evidence pack (`scripts/s3_evidence_pack.sh`, read-only cache §13.7) for ontology-modelable facts; direct clean-worktree source read for non-ontology facts (build-script edges, auto-config registration, exception→mapper→envelope landing, existing test assertions, quality gates, gateway error shaping) |
| Evidence pack | `regen-S3-alink/evidence-pack.json` (schema `s3-evidence-pack/v1`, 47 jobs, 18 cache hits, **0 gaps**, checklist 16/16 filled). Every quote below cites a pack job name + raw count; the pack holds the exact `snapshot + command + cache_key + cache_file`. Raw `aos` JSON was **not** pasted here. |
| Worker variant | **A (with-AOS)** |

**Precision limits:** AOS `calledBy` merges by method name across overloads (§12 of the AOS spec). All guarded-method anchors were re-verified with `rg -n` on the current clean checkout; the caller list is reconciled against source in Appendix C. Facts the ontology cannot model (build dependency edges, auto-config imports, error-envelope landing, test assertions, CI gates, gateway Reactor error shaping) are graded from named source reads in both modes.

---

## 1. Change Scope & Functional Impact Analysis

Business goal: **block a customer whose ACTIVE identity document is expired from initiating new monetary transactions**, without affecting valid-document customers or non-customer/system postings. Scope is frozen to CP-01…CP-08 (S1 items 01–08). Explicit S1 exclusions are preserved as non-impacts (Appendix A / CK-15) and are not silently dropped.

| Change point | Affected functional modules | D# | Evidence grade | Evidence (AOS id / file:line + pack job) |
|--------------|-----------------------------|----|----------------|------------------------------------------|
| **CP-01** Deterministic expiry evaluator + read-only projection + port/SPI | `fineract-core` `portfolio.client.domain` (new evaluator/projection/port); consumed by `fineract-provider` | D1, D10, D13, D17 | [code-confirmed] | `cls:org.apache.fineract.portfolio.client.domain.ClientIdentifier`; `table:m_client_identifier`; `pkg:org.apache.fineract.portfolio.client.domain`. Date source `DateUtils.getBusinessLocalDate()` → `ThreadLocalContextUtil.getBusinessDate()` (`DateUtils.java:238-240`). ACTIVE=200 (`ClientIdentifierStatus.java:27-29,40-42`). Entity fields `status:56 / issuance_date:59 / expiry_date:62 / active:65`; **no public expiry/status getters** (only `documentKey()`, `documentTypeId()` at `ClientIdentifier.java:156-162`) → projection required (D10). Repository has no finder (`ClientIdentifierRepository.java:22`). Jobs: `d2-class-clientid` (1), `d2-table-clientid` (1), `d2-repo-clientid` (1), `d2-fkref-clientid` (2), `d8-businessdate` (2), `d8-clientstatus` (1). |
| **CP-02** Savings DEPOSIT guard | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit` | D2, D10, D11, D12, D13 | [code-confirmed] | `mtd:org.apache.fineract.portfolio.savings.service.SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit(:Long:JsonCommand)`. Anchor `deposit` `:281`; `assembleFrom` `:289`; `checkClientOrGroupActive` `:295`; **first write** `createAndPersistPaymentDetail` `:307`; first domain write `handleDeposit` `:310`; `save` `:313`; `@Transactional` `:279`. Guard insert **after :295, before :307**. Callers (`d1-calledby-deposit` = **2**): `DepositSavingsAccountCommandHandler.processCommand`, `gsimDeposit` (self-invoke). |
| **CP-03** Savings WITHDRAWAL + force-withdrawal guard (incl. FD-funding withdrawal) | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.withdrawal` / `.forceWithdrawal`; gateway FD-funding uses `SavingsController.withdrawFromSource` | D2, D11, D13 | [code-confirmed] | `mtd:…withdrawal(:Long:JsonCommand)` (anchor `:354`), `mtd:…forceWithdrawal(:Long:JsonCommand)` (anchor `:419`). Withdrawal: `createAndPersistPaymentDetail` `:368`, `assembleFrom` `:372`, `checkClientOrGroupActive` `:377`, first domain write `handleWithdrawal` `:388`, save `:391`, `@Transactional` `:352`. Force: persist `:433`, assemble `:437`, `@Transactional` `:417`. Guard **after assembly/active-check, before domain write**; the earlier PaymentDetail insert is rolled back by the @Transactional throw (CK-13/14). Callers: `d1-calledby-withdrawal`=**1**, `d1-calledby-forcewithdrawal`=**1**. Gateway FD-funding path: `channels/gateway/.../SavingsController.java:138-148` submits `command=withdrawal` (see §3 / Open item #2). |
| **CP-04** Loan REPAYMENT guard | `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepaymentWithChargeRefundChargeType` (covers `makeLoanRepayment`) | D2, D4, D11 | [code-confirmed] | `mtd:…LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment(:LoanTransactionType:Long:JsonCommand:boolean)` (`:982`, delegates) and `…makeLoanRepaymentWithChargeRefundChargeType(:LoanTransactionType:Long:JsonCommand:boolean:String)` (`:1121`). Anchor impl `:1121`; `assembleFrom` `:1145`; first write `createAndPersistPaymentDetail` `:1146`; first domain write `makeRepayment` `:1151`; `@Transactional` `:1119`. Predicate D4: block only `repaymentTransactionType==REPAYMENT && !isRecoveryRepayment && chargeRefundChargeType==null`. Callers `d1-calledby-loanrepay`=**5** (4 handlers + `makeGLIMLoanRepayment`), `d1-calledby-loanrepay-chargerefund`=**2** (`makeLoanRepayment` delegate + `loanChargeRefund`). |
| **CP-05** Customer ACCOUNT TRANSFER guard (debit/source owner; both legs) | `AccountTransfersWritePlatformServiceImpl.create` (NOT shared `transferFunds`) | D2, D5, D11, D13 | [code-confirmed] | `mtd:…AccountTransfersWritePlatformServiceImpl.create(:JsonCommand)` (anchor `:102`, `@Transactional` `:100`). First write `createAndPersistPaymentDetail` `:120`; savings→savings source assembly `:132`, `handleWithdrawal` `:137`, `handleDeposit` `:143`; savings→loan source assembly `:159`, `handleWithdrawal` `:164`. Guard in **SAVINGS-source branches** after source assembly, before first `handleWithdrawal`; `loan→savings` branch exempt (D5). `transferFunds` (`:285`) is **left unguarded**: `d1-calledby-transferfunds`=**15** system/COB/FD/RD/interest/disbursement callers (Appendix C). Callers of `create`: `d1-calledby-transfercreate`=**1** (`CreateAccountTransferCommandHandler`). |
| **CP-06** Preserve valid-document + non-customer/system/interest/charge/back-office behaviour | Savings/Lending/Accounts/Charge/COB/back-office | D3, D6, D13 | [code-confirmed] | Exempt families evidenced in Appendix C: interest posting shares the same `/transactions` endpoint but routes to `postInterestAsOn` → different service (`SavingsAccountTransactionsApiResource.java:313-320`), never `deposit/withdrawal`; `transferFunds` 15 callers are interest/charge/FD/RD/disbursement/standing-instructions; collection-sheet bulk repayment calls `loanAccountDomainService.makeRepayment` directly (`LoanWritePlatformServiceJpaRepositoryImpl.java:1217`) and never reaches the guarded method. Jobs `d5-calledby-transferfunds` (15), `d5-query-collectionsheet` (1), `d5-query-batch` (3). |
| **CP-07** Operational config switch | New `@ConfigurationProperties` (`abnk.credential-expiry.*`) + gating | D7, D12 | [code-confirmed] | Precedent `custom/abnk/.../AbnkLocalizationAutoConfiguration.java:24-30` (`@AutoConfiguration @ConditionalOnProperty("abnk.localization.enabled")`), registered in `…/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports:1`. Jobs `d6-query-autoconfig` (10), `d6-query-fineractprops` (1), `d6-query-configprops` (1), `d6-config-count` (238). Keys/defaults: `enabled=true`, `grace-days=0`, `document-types=empty` (D7). |
| **CP-08** Clean non-leaking 403 error contract | New dedicated exception + dedicated registered mapper (Fineract); gateway error shaping | D8 | [code-confirmed] | Generic mapper returns 403 but **hard-codes top-level `validation.msg.domain.rule.violation`** (`ApiGlobalErrorResponse.java:134-140`) via `PlatformDomainRuleExceptionMapper.toResponse` (`:40-49`). A dedicated `AbstractPlatformDomainRuleException` subclass + a dedicated `@Provider` mapper must set top-level `error.msg.client.credential.expired`; other exceptions stay on the legacy mapper. Jobs `d3-mappers` (43), `d3-envelope` (1), `d3-exception-domainrule` (1). Gateway shaping §3. |

**Explicit non-impact families (full mapping in Appendix A / CK-15):** identity-document lifecycle (renewal/upload/OCR/verify/KYC/reminders/notifications); account lifecycle (freeze/close/suspend/login/read-only); historical txns (reversal/amend/delete/reclassify); non-customer/system postings (interest, fee/charge, scheduled/standing/COB, system disbursements, maturity payouts); back-office/admin corrections; GL/internal; product/policy redesign; new notification channels; production target handling; existing validations/error-contracts/security controls.

---
## 2. Data-Line Adjustment Impact Analysis

### 2.1 DB dark lines (mandatory, separate table)

**No schema/DDL/column change and no entity-API change are proposed.** The feature adds a **read-only projection/`@Query`** over the existing `m_client_identifier` table; guarded writes reuse existing tables with no structural change.

| Affected table | Column/PK change | Related Mapper | Related entity | Evidence grade | Evidence |
|----------------|------------------|----------------|----------------|----------------|----------|
| `m_client_identifier` | **none** (read-only; projection selects only `id, client_id, status, expiry_date`). Needed columns exist: `expiry_date`/`issuance_date` from changeset **0248** (`…/db/changelog/tenant/parts/0248_add_dates_to_client_identifier.xml:26-29`); `status`/`active` mapped on entity. Do **not** widen entity (D10) | none (JPA only; repo has no MyBatis Mapper — S2 §5) | `cls:org.apache.fineract.portfolio.client.domain.ClientIdentifier` | [code-confirmed] | `ClientIdentifier.java:56,59,62,65`; `0248_add_dates_to_client_identifier.xml:26-29`; AOS `table:m_client_identifier`; `d2-fkref-clientid`=2 (`m_client`, `m_code_value`) |
| `m_savings_account_transaction` | none (rows on success only; blocked path rolls back) | none | `SavingsAccountTransaction` | [code-confirmed] | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:313,391` |
| `m_loan_transaction` | none (rows on success only) | none | `LoanTransaction` | [code-confirmed] | `LoanWritePlatformServiceJpaRepositoryImpl.java:1151` |
| `m_account_transfer` / `m_account_transfer_transaction` | none (rows on success only; both legs roll back when blocked) | none | `AccountTransferDetails` | [code-confirmed] | `AccountTransfersWritePlatformServiceImpl.java:142,167` |
| `m_payment_detail` | none (existing `createAndPersistPaymentDetail`; row rolled back when guard throws inside the @Transactional method — D11/D15) | none | `PaymentDetail` | [code-confirmed] | `SavingsAccount…Impl.java:307,368,433`; `Loan…Impl.java:1146`; `AccountTransfers…Impl.java:120`; merge `transaction_boundaries` |

**AOS DDL staleness (honest open item, not "no impact"):** the AOS `Table` object for `m_client_identifier` still shows only 9 columns and omits `status`, `active`, `issuance_date`, `expiry_date` — the later `ALTER`s were not ingested. This is the S2 open item #1 carried forward; the entity + changeset 0248 are authoritative. See Open item #1.

### 2.2 Data sync impact

**None.** No downstream ETL/report/CDC is affected: the change adds no column, no event, no outbound payload, and the read path is a single-tenant projection. (Evidence: no schema delta; read path only; `d2-*` jobs show no mapper/data-sync object touched.)

### 2.3 Data migration impact

**None required.** No schema change and **no Liquibase/`c_configuration` seed** (D7 forbids DB seeding; config is `@ConfigurationProperties`). `expiry_date`/`issuance_date` already exist via changeset `0248`. No backfill of identity documents (out of scope: no lifecycle features).

---

## 3. Interface Impact Analysis

Two client-facing surfaces exist. The **contract change** is additive: existing success contracts are unchanged; a new 403 top-level code is introduced on blocked writes.

| Interface name | Interface function name | Type | External systems involved | Impact analysis | Evidence |
|----------------|-------------------------|------|---------------------------|-----------------|----------|
| `POST /v1/savingsaccounts/{id}/transactions?command=deposit` (Fineract) | savings deposit | modify | none (gateway / internal API) | Blocked for expired-doc customer → HTTP 403 top-level `error.msg.client.credential.expired`; success contract unchanged. **Contract change** (additive error). | `SavingsAccountTransactionsApiResource.java:313-314,320`; CP-08; `d1-calledby-deposit`=2 |
| `POST /v1/savingsaccounts/{id}/transactions?command=withdrawal` / `force-withdrawal` (Fineract) | savings withdrawal / force withdrawal | modify | none | Blocked → 403 new code; both commands covered. **Contract change** (additive). | `SavingsAccountTransactionsApiResource.java:316,318,320` |
| `POST /v1/loans/{loanId}/transactions?command=repayment` (Fineract) | loan repayment | modify | none | Blocked → 403 new code; recovery/goodwill/down-payment/charge-refund unchanged (D4). **Contract change** (additive). | `LoanRepaymentCommandHandler.java:47`; `d1-calledby-loanrepay`=5 |
| `POST /v1/accounttransfers` (Fineract) | create account transfer | modify | none | Blocked (savings source) → 403 new code; **both legs unposted**; loan→savings refund exempt. **Contract change** (additive). | `AccountTransfersApiResource.java:85-93`; `d1-calledby-transfercreate`=1 |
| Gateway `POST /abnk/api/v1/accounts/{id}/transfer` | customer self-transfer (composed withdrawal→deposit) | modify (behaviour, no signature) | Fineract (internal) | Blocked at the **first leg (withdrawal)** via CP-02/CP-03, so no transfer posts; today gateway maps Fineract non-5xx to its own `400 ApiError` with `defaultUserMessage` (4xx OK, but machine code flattened). | `TransferService.java:146-164,148-156`; `LoanController.downstreamMessage:252-261`; AOS `cls:ai.amazingbank.gateway.transfer.TransferService` |
| Gateway FD funding `SavingsController.withdrawFromSource` | FD funding withdrawal | modify (behaviour) | Fineract (internal) | **Risk:** a non-OK Fineract response (incl. new 403) is wrapped in `IllegalStateException` → `CustomerChannelAdvice` → **502**. Violates AC-08.1 (never 5xx) for this path unless gateway passes through 4xx. **Open item #2.** | `SavingsController.java:138-148`; `CustomerChannelAdvice.java:16-22` |
| `POST /v1/batches` (Fineract) | batch command dispatch | modify (exemption path) | none | D6: `/batch` commands are **exempt via origin carrier** (thread-local, cleared in `finally`). Exempting batch creates a residual bypass question for customer-submitted batches. **Open item #4.** | `BatchApiResource.java:74-88`; `d5-query-batch`=3 |
| `?command=postInterestAsOn` (same savings endpoint) | interest posting | **no change** (non-impact) | none | Routes to `SavingsAccountPostInterestServiceImpl.postInterest`, **not** `deposit`/`withdrawal`; never guarded → AC-06.2 preserved. | `SavingsAccountTransactionsApiResource.java:319` |
| Charge assessment/posting, admin/back-office corrections | fee/charge/back-office | **no change** (non-impact) | none | Reach `transferFunds` (exempt) or `ChargeWritePlatformService*`; never the guarded write-platform methods. | `d5-calledby-transferfunds`=15 |

> **Contract change flag:** CP-08 adds a new top-level error code `error.msg.client.credential.expired` (HTTP 403) to the four blocked flows. Freeze/notify at `/api-design` before S5. No existing success payload changes.

---

## 4. Call-Chain Evidence Table

Direction "Upstream" = callers toward the entry; "Downstream" = callees affected by the new guard. Method IDs are AOS `mtd:` ids on snapshot `2586b612`.

| Direction | Level | Object (AOS id / FQN) | Description | Evidence grade | Evidence |
|-----------|-------|-----------------------|-------------|----------------|----------|
| Upstream | entry | `SavingsAccountTransactionsApiResource.transaction` → `DepositSavingsAccountCommandHandler.processCommand` (`:40`) | HTTP `command=deposit` / `/batch` → guarded `deposit` | [code-confirmed] | `SavingsAccountTransactionsApiResource.java:313-320`; `d1-calledby-deposit`=2 |
| Upstream | 1 | `mtd:…SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit(:Long:JsonCommand)` | guarded (CP-02) | [code-confirmed] | `:281` |
| Downstream | 1 | `SavingsAccountDomainService.handleDeposit` / `savingsAccountTransactionRepository.save` | not reached when blocked | [code-confirmed] | `:310,:313` |
| Upstream | entry | `WithdrawSavingsAccountCommandHandler.processCommand` (`:40`) / `ForceWithdrawalSavingsAccountCommandHandler.processCommand` (`:40`) | HTTP `command=withdrawal` / `force-withdrawal` | [code-confirmed] | `d1-calledby-withdrawal`=1, `d1-calledby-forcewithdrawal`=1 |
| Upstream | 1 | `mtd:…withdrawal(:Long:JsonCommand)` / `.forceWithdrawal(:Long:JsonCommand)` | guarded (CP-03) | [code-confirmed] | `:354`, `:419` |
| Downstream | 1 | `SavingsAccountDomainService.handleWithdrawal` / `save` | not reached when blocked | [code-confirmed] | `:388-391` |
| Upstream | entry | `LoanRepaymentCommandHandler.processCommand` (`:47`, `isRecoveryRepayment=false`) | HTTP `command=repayment` | [code-confirmed] | `d1-calledby-loanrepay`=5 |
| Upstream | 1 | `mtd:…makeLoanRepaymentWithChargeRefundChargeType(...)` | guarded (CP-04) | [code-confirmed] | `:1121` |
| Downstream | 1 | `LoanAccountDomainService.makeRepayment` | not reached when blocked | [code-confirmed] | `:1151` |
| Upstream | entry | `CreateAccountTransferCommandHandler.processCommand` (`:41`) | HTTP `POST /v1/accounttransfers` | [code-confirmed] | `d1-calledby-transfercreate`=1 |
| Upstream | 1 | `mtd:…AccountTransfersWritePlatformServiceImpl.create(:JsonCommand)` | guarded (CP-05) on SAVINGS source | [code-confirmed] | `:102` |
| Downstream | 1 | `SavingsAccountDomainService.handleWithdrawal` (+ `handleDeposit`, `accountTransferDetailRepository.saveAndFlush`) | both legs not reached when blocked | [code-confirmed] | `:137/:143`, `:164` |
| Downstream (shared, **not guarded**) | n/a | `mtd:…transferFunds(:AccountTransferDTO)` | 15 system/COB/batch/disbursement callers; stays exempt → guard placed in `create` only | [code-confirmed] | `d1-calledby-transferfunds`=15 |
| Downstream (evaluator) | 1 | `DateUtils.getBusinessLocalDate` → `ThreadLocalContextUtil.getBusinessDate()` | business-date source (not `LocalDate.now()`) | [code-confirmed] | `DateUtils.java:238-240` |
| Downstream (evaluator) | 1 | `ClientIdentifierRepository` read-only projection over `m_client_identifier` | selects `id,client_id,status,expiry_date`; filters `status=200` | [code-confirmed] | `ClientIdentifierRepository.java:22`; `d2-class-clientid`=1 |

---

## 5. Changed-File Impact List (for review before making changes)

> Paths relative to the clean worktree. "new" files must carry the Apache license header (Spotless/RAT — CK-11). No file in `custom/abnk` is exempt from Checkstyle/SpotBugs (only `:custom:acme:` is — `build.gradle:603,827`).

| File | Change type | Impact reason | Evidence |
|------|-------------|---------------|----------|
| `fineract-core/…/client/domain/ClientIdentifierCredentialView.java` (or equivalent interface projection) | **new** | Read-only projection `{identifierId, status, expiryDate}`, no `document_key` (D10) | `ClientIdentifier.java:56-65`; `ClientIdentifierRepository.java:22` |
| `fineract-core/…/client/domain/ClientIdentifierRepository.java` | modify | Add `@Query` projection finder (no entity API widening) | CK-02; `d2-repo-clientid`=1 |
| `fineract-core/…/client/service/CredentialExpiryEvaluator*.java` | **new** | Deterministic evaluator using `DateUtils.getBusinessLocalDate()`; BLOCKED iff ACTIVE & expiry<businessDate; grace arithmetic; null never expires (D1) | `DateUtils.java:238-240`; `ClientIdentifierStatus.java:27-29` |
| `fineract-core/…/client/service/CredentialExpiryPort.java` (port/SPI) | **new** | Provider reaches it via existing `fineract-provider/build.gradle:141` → `fineract-core`; **no new provider→custom edge** (D9) | merge `module_dependency_edges` |
| `fineract-core/…/infrastructure/core/exception/ClientCredentialExpiredException.java` | **new** | Dedicated exception (extends domain-rule base) carrying `error.msg.client.credential.expired` (D8) | `ApiGlobalErrorResponse.java:134-140` |
| `fineract-core/…/infrastructure/core/exceptionmapper/ClientCredentialExpiredExceptionMapper.java` | **new** | Dedicated `@Provider` mapper → 403 with **top-level** `error.msg.client.credential.expired`, generic message; other exceptions stay legacy (D8) | `PlatformDomainRuleExceptionMapper.java:40-49` |
| `…/configuration/CredentialExpiryProperties.java` (+ auto-config registration) | **new** | `@ConfigurationProperties(prefix="abnk.credential-expiry")`, defaults enabled=true/grace-days=0/document-types=empty; fail-fast; zero-lookup when disabled (D7/D12) | `AbnkLocalizationAutoConfiguration.java:24-30`; `d6-query-autoconfig`=10; `d6-query-configprops`=1 |
| `…/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (host module) | modify | Register the new auto-config with independent `@ConditionalOnProperty` | `custom/abnk/.../AutoConfiguration.imports:1` |
| `fineract-command`/`fineract-core` command-origin carrier (`CommandOriginContext`, thread-local) | **new** | Set at bulk/batch/import entry, cleared in `finally` (D6) for `BatchApiResource`, GSIM, GLIM paths | `BatchApiResource.java:74-88`; Open items #4,#5,#6 |
| `…/savings/service/SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | modify | Insert guards in `deposit` (`:281`), `withdrawal` (`:354`), `forceWithdrawal` (`:419`) after assembly/active-check, before first write | §1 CP-02/03; `d1-methods-savings`=78 |
| `…/loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java` | modify | Insert guard in `makeLoanRepaymentWithChargeRefundChargeType` (`:1121`) with D4 predicate; leave bulk path (direct domain call) unchanged | §1 CP-04 |
| `…/account/service/AccountTransfersWritePlatformServiceImpl.java` | modify | Insert guard in `create` savings-source branches (`:132/:159` before `:137/:164`); **leave `transferFunds` (`:285`) untouched** | §1 CP-05; `d1-calledby-transferfunds`=15 |

**Not** changed (explicit non-impacts): `SavingsAccountPostInterestServiceImpl`, `ChargeWritePlatformServiceJpaRepositoryImpl`, `transferFunds` and its 15 callers, `DepositAccountWritePlatformServiceJpaRepositoryImpl`, `LoanChargeWritePlatformServiceImpl` (charge-refund stays exempt), gateway success payloads.

---
## 6. Open-Item List and Clarification Questions

| # | Open item | Existing evidence | Candidate answers | Impact triad (object/degree/scope) | Clarification question |
|---|-----------|-------------------|-------------------|-------------------------------------|------------------------|
| 1 | AOS `Table m_client_identifier` is stale (missing `status/active/issuance/expiry`) | S2 §6 open item #1; entity `ClientIdentifier.java:56-65`; changeset `0248:26-29` | (a) rely on entity+changeset (recommended); (b) re-import DDL | Table object only; no code impact | None blocking — documented; S5/S6 must not trust `Table.columns` |
| 2 | Gateway FD-funding withdrawal returns **502** on any downstream non-OK (incl. new 403) → violates AC-08.1 | `SavingsController.java:138-148`; `CustomerChannelAdvice.java:16-22` | (a) gateway passes 4xx through (map 403→403/400 ApiError); (b) accept 502 (rejected — violates AC-08.1) | Gateway `SavingsController` + advice; CP-03/CP-08 customer surface | Confirm gateway must pass through 4xx for FD funding so no 5xx leaks on a blocked credential |
| 3 | Gateway transfer flattens the Fineract machine code into its own `400 ApiError` | `TransferService.java:148-156`; `LoanController.downstreamMessage:252-261` | (a) accept (4xx, generic message, no PII); (b) surface the code in gateway body | Gateway response shape; AC-08.1/08.4 | Must the gateway expose `error.msg.client.credential.expired`, or is 4xx + generic message sufficient for the customer channel? |
| 4 | D6 exempts `/batch` — a customer-submitted batch of `deposit/withdrawal` would bypass the guard | D6; `BatchApiResource.java:74-88` | (a) keep D6 (treat batch as bulk); (b) narrow exemption to non-customer batch | Bypass risk / CK-16 | Security review: is `/batch` reachable by customers, and is exempting it acceptable given D2? |
| 5 | GLIM group bulk repayment reaches the guard via `makeGLIMLoanRepayment → makeLoanRepayment(REPAYMENT,false)` | `LoanWritePlatformServiceJpaRepositoryImpl.java:975`; `GLIMBulkRepaymentCommandHandler.java:42`; `d1-calledby-glimrepay`=1 | (a) set origin=bulk in GLIM handler (D6); (b) leave blocked | Group lending batch path; false-block risk | Confirm GLIM bulk repayment is exempt (bulk/group) and the origin carrier is set there |
| 6 | GSIM deposit self-invokes `deposit` per child account → child could be blocked | `SavingsAccount…Impl.java:268-275`; `GSIMDepositCommandHandler.java:41`; `d1-calledby-deposit`=2 | (a) set origin=bulk in GSIM handler (D6); (b) rely on group `clientId==null` fail-open (D13) if child is group-owned | Group savings batch path; false-block risk | Confirm GSIM child accounts are group-owned (D13) or the GSIM handler sets the bulk origin (D6) |
| 7 | Idempotency-key position vs guard and audit-row policy not yet pinned | CK-14 not modelled by ontology; pipeline in `fineract-command` | (a) guard before key finalisation, audit row allowed (D15), key not poisoned; (b) guard after key check | Retry/idempotency semantics | Confirm the guard sits before business writes and leaves idempotency reusable (D15) — design detail for S4 |
| 8 | Token accounting (D18) is PM-owned | D18 | PM measures real token usage via `scripts/token_usage.sh` for actual task ids | Reporting only | Not fabricated here; PM to fill |

---

## 7. Recommended Verification List (for S6 regression-gate coverage association)

| # | Verification point | Related impact item | Suggested case |
|---|--------------------|---------------------|----------------|
| 1 | Evaluator is deterministic, side-effect-free, uses business date; boundary expired / ==businessDate / ==businessDate+grace / null / no active doc / mixed / inactive-only | CP-01 (AC-01.1–01.4) | Unit test on `CredentialExpiryEvaluator` with fixed `ThreadLocalContextUtil` business date; before/after row-count = 0 side effects |
| 2 | Read path selects only needed columns, no `document_key`, filters `status=200` (ACTIVE), alias `identifierId` (not reserved `id`) | CP-01 (D10, D17, AC-08.3) | Repository test asserting projection fields + JPQL alias; assert no document_key in result/log |
| 3 | Expired customer deposit → 403 top-level `error.msg.client.credential.expired`, zero savings txn, balance unchanged | CP-02 (AC-02.1) | Integration test on `/v1/savingsaccounts/{id}/transactions?command=deposit` |
| 4 | Expired customer withdrawal **and** force-withdrawal (incl. FD funding) → 403, zero txn, balance unchanged | CP-03 (AC-03.1) | Integration tests for `withdrawal` and `force-withdrawal`; gateway FD-funding 4xx test (Open #2) |
| 5 | Expired customer loan repayment → 403, no txn, schedule/outstanding unchanged; recovery/goodwill/down-payment/charge-refund still succeed | CP-04 (AC-04.1, D4) | Integration tests per command; assert `isRecoveryRepayment`/`chargeRefundChargeType` exemptions |
| 6 | Expired customer transfer → 403, **both legs absent**, both balances unchanged; loan→savings refund still succeeds | CP-05 (AC-05.1, D5) | Integration test `/v1/accounttransfers` savings→savings and savings→loan; loan→savings negative |
| 7 | Valid-document all four flows succeed identically; interest posting (`postInterestAsOn`), fee/charge, standing instructions, FD/RD maturity, collection-sheet bulk, back-office postings all succeed for expired customer | CP-06 (AC-06.1–06.4) | Non-regression suite + targeted exempt-path tests |
| 8 | Config: default enabled=true blocks; `enabled=false` = zero identifier lookup (true bypass); `grace-days`; `document-types`; invalid value fails startup naming property+value | CP-07 (AC-07.1–07.4, D7/D12) | Config/startup tests; spy repository to prove 0 lookups when disabled |
| 9 | Error envelope: 403, top-level code, generic message, no stack/class/SQL/path/host/document number/expiry/type/issuer; dedicated mapper not leaking `validation.msg.domain.rule.violation` | CP-08 (AC-08.1–08.4, D8) | Mapper unit test + serialized-response assertions + log-capture assertion |
| 10 | Group/GL/unresolved client fail-open (no block, no throw); group lending unaffected | CP-01/06 (AC-06, D13) | Group-owned savings/loan tests |
| 11 | Bulk/batch/import bypass with origin carrier set at entry, cleared in `finally`, no pooled-thread leak; import succeeds for expired customer while API blocks | CP-06 (D6, CK-07) | Two-thread pool test: import(exempt) then API(blocked) on same thread |
| 12 | Existing savings/lending regression suites: zero new failures vs baseline | CP-06 (AC-06.5) | CI regression run on `feature-user1-REQ-001` |
| 13 | Build quality gates: Checkstyle/SpotBugs/Spotless/RAT/errorprone pass for new files; license header present | CP-07 (D16) | `./gradlew :fineract-core:check :fineract-provider:check` on dev branch |

---

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | S3 Worker A (with-AOS) | Initial regeneration report against clean baseline; awaiting human review/sign-off (do not treat as approved) |

---
# Appendix A — Regression Checklist CK-01…CK-16 (mode: use-aos=on)

Evidence form per row: AOS `mtd:`/`cls:`/`table:`/`pkg:` id + pinned snapshot `2586b612` + pack job name + `file:line`; where the ontology cannot model the fact, "source-only in both modes" with a named source read. All rows PASS or N/A-with-reason; no blank rows.

| ID | Category | Status | Evidence |
|----|----------|--------|----------|
| CK-01 | Evaluator determinism & business-date semantics | **PASS** | Date source `DateUtils.getBusinessLocalDate()`→`ThreadLocalContextUtil.getBusinessDate()` (`DateUtils.java:238-240`, `d8-businessdate`=2). Predicate branches (expired / `==` valid / null never / grace on business date) pinned to ACTIVE=200 (`ClientIdentifierStatus.java:27-29,40-42`) and D1. Determinism/row-order: evaluator is a pure function over a projection set; no repository write. Boundary AC-01.1–01.4. Side-effect proof = unit test (Verification #1). |
| CK-02 | Repository read path / getters / projection / PII | **PASS** | `ClientIdentifier` has **no** public expiry/status getters (`ClientIdentifier.java:156-162`) → read-only projection, not entity-API widening (`ClientIdentifierRepository.java:22`, `d2-repo-clientid`=1). Projection selects `id,client_id,status,expiry_date` only; `document_key` excluded (D10). ACTIVE=200 (`d8-clientstatus`=1). Existing read services not reused (they expose document data — D10). AOS `cls:` + `table:m_client_identifier` (`d2-class-clientid`=1). |
| CK-03 | Module dependency direction, SPI/port placement, cycles | **PASS** (source-only in both modes) | `fineract-provider/build.gradle:141` → `project(':fineract-core')`; no `fineract-provider` dependency inside `fineract-core` (0 matches). Pre-existing fork edge `fineract-provider/dependencies.gradle:48` → `:custom:abnk:localization:starter`; **no new edge needed**. Port/evaluator/projection in `fineract-core` → provider reaches it cycle-free (D9). AOS corroboration: `d4-dependsOn-clientdomain`=20, `d4-dependsOn-providersavings`=82. |
| CK-04 | Each write flow: interception point, predicate, anchor precision | **PASS** | One row each in §1: deposit `:281` (guard after `:295`, before first write `:307`); withdrawal `:354` (after `:377`, before `:388`); force-withdrawal `:419` (after `:437`, before domain write); loan impl `:1121` (after `:1145`, before `:1146`); transfer `:102` (after `:132`/`:159`, before `:137`/`:164`). Shared-method discriminators: `makeLoanRepayment` D4 predicate; `transferFunds` deliberately unguarded; `create` only. Anchors re-verified with `rg` on clean HEAD. `d1-methods-savings`=78, `d1-methods-loan`=115, `d1-methods-transfer`=13. |
| CK-05 | Config surface and fail-fast validation | **PASS** | New `@ConfigurationProperties(prefix="abnk.credential-expiry")` (keys/defaults D7); gating `@ConditionalOnProperty` precedent `AbnkLocalizationAutoConfiguration.java:24-30` (`d6-query-autoconfig`=10, `d6-query-configprops`=1). Fail-fast branch (startup, names property+value) planned. Disabled path = zero lookup (D12) proven by spy test (Verification #8). AC-07.1–07.4. |
| CK-06 | Auto-configuration registration and `@Bean` constructor ripple | **PASS** | Registration file `…/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports:1` (pattern); new auto-config with independent `@ConditionalOnProperty`. Guarded services are Spring beans; new port injected via constructor (Lombok `@RequiredArgsConstructor`) — no manual `new`/`@Bean` site to update (component-scanned). `d6-query-autoconfig`=10. |
| CK-07 | Bulk-import / system-origin bypass | **PASS** (source-only in both modes) | `/batch` `BatchApiResource.java:74-88` (`d5-query-batch`=3); collection sheet `CollectionSheetWritePlatformServiceJpaRepositoryImpl.java:131` → `makeLoanBulkRepayment` (direct domain call, does not reach guard); GSIM `gsimDeposit` self-invoke (`:268`); GLIM `:975`. Explicit origin carrier (thread-local, set at entry, cleared in `finally`) required for `/batch`, GSIM, GLIM (D6). Full caller lists in Appendix C. Import-vs-API test in Verification #11. |
| CK-08 | Dedicated exception + top-level error mapper | **PASS** | Generic mapper returns 403 but hard-codes top-level `validation.msg.domain.rule.violation` (`ApiGlobalErrorResponse.java:134-140`; `PlatformDomainRuleExceptionMapper.java:40-49`). AC-08 requires top-level `error.msg.client.credential.expired` → **dedicated exception + dedicated registered mapper**; other exceptions stay legacy. Serialization/landing is source-only in both modes by rule. `d3-mappers`=43, `d3-envelope`=1, `d3-exception-domainrule`=1. |
| CK-09 | Documentation and externalized defaults | **PASS** | Properties class + planned doc listing key/type/default/allowed/env mapping/rollout-rollback; bound names match D7 exactly (`abnk.credential-expiry.enabled`, `…grace-days`, `…document-types`). Safe defaults shipped in properties. AC-07.3. `d6-query-configprops`=1. |
| CK-10 | Test coverage: existing gaps + new cases mapped to ACs | **PASS** (source-only in both modes) | Existing `SavingsAccountWritePlatformServiceJpaRepositoryImplTest` and `LoanWritePlatformServiceJpaRepositoryImplTest` (`d7-savings-write-test`=1, `d7-loan-write-test`=2) cover unrelated logic; **no existing test asserts a credential-block or the 403 code** → explicit gap. AC→test table in §7. `d7-transfer-test`=1 (`SavingsAccountTransfersServiceImplTest`); `d7-clientidentifier-test`=25 (no dedicated guard test). |
| CK-11 | Build quality gates (Checkstyle/SpotBugs/Spotless/license) | **PASS** (source-only in both modes) | Checkstyle `build.gradle:462`, exemption **only** `:custom:acme:` (`:600-605`); SpotBugs `:464`, exemption **only** `:custom:acme:` (`:825-830`); Spotless license header `build.gradle:568`; RAT `:224`. **Obligation:** new files in `fineract-core`/`fineract-provider`/`custom/abnk` need Apache header and must pass Checkstyle/SpotBugs/Spotless/errorprone. `custom/abnk` is **not** exempt. |
| CK-12 | Group/GL (`clientId == null`) and unknown-client fail-open | **PASS** | `SavingsAccount.clientId()` `SavingsAccount.java:1965`; `Loan.getClientId()` `Loan.java:1128`; both can be null for group-owned. `checkClientOrGroupActive` allows the group path (`SavingsAccount…Impl.java:997-1010`, `Loan…Impl.java:2170-2178`). Guard fail-open on null/unknown client (D13). Group-lending regression test in Verification #10. |
| CK-13 | Read-replica / isolation / transaction visibility | **PASS** | All guarded writes `@Transactional` (`deposit:279`, `withdrawal:352`, `forceWithdrawal:417`, loan impl `:1119`, `create:100`, `transferFunds:284`) → a thrown block rolls back earlier PaymentDetail inserts; evaluator read is in the same request transaction/tenant context (no separate replica; single datasource via `ThreadLocalContextUtil`). Blocked request leaves no partial business rows (D11/D15). |
| CK-14 | Idempotency / retry / audit persistence on the error path | **PASS** | Transaction boundary = guarded method (`@Transactional`). Guard sits before first business write; command-audit row allowed (D15), business rows absent; exception → rollback, idempotency key not poisoned. Exact pipeline position flagged Open item #7 for S4 (source-only fact). Replay test in Verification #11/#12. |
| CK-15 | Out-of-scope flow list (explicit non-impacts) | **PASS** (source-only in both modes) | Enumeration below: every S1 exclusion mapped to "reaches but exempt" or "does not reach" with evidence. |
| CK-16 | Reverse enumeration of ALL callers (false-block risk table) | **PASS** | Appendix C lists every caller of each guarded method (AOS `calledBy` + `rg` reconciliation), each classified blocked/exempt with evidence. `d1-calledby-*` jobs + `rg` cross-check. Overloads resolved (domain `SavingsAccountTransaction.deposit` overload is not the guarded service method). |

### CK-15 — explicit out-of-scope flow enumeration (S1 exclusions + D-decisions)

| Excluded flow (S1 §1) | Reaches guarded method? | Classification | Evidence |
|-----------------------|-------------------------|----------------|----------|
| Interest accrual/posting | No | does not reach | `?command=postInterestAsOn` → `SavingsAccountPostInterestServiceImpl.postInterest` (`SavingsAccountTransactionsApiResource.java:319`); AC-06.2 |
| Fee/charge assessment/posting | No (charge) / exempt (charge→transfer) | does not reach guarded methods; `payLoanCharge`→`transferFunds` exempt | `LoanChargeWritePlatformServiceImpl.payLoanCharge` in `d5-calledby-transferfunds`=15; AC-06.3 |
| Scheduled/standing instructions & COB tasklets | No | does not reach guarded methods; uses `transferFunds` (exempt) | `ExecuteStandingInstructionsTasklet.transferAmount`, `TransferInterestToSavingsTasklet.execute`, `TransferFeeChargeForLoansTasklet` in `d1/d5-calledby-transferfunds`=15 |
| System disbursements | No | disbursement via `transferFunds` (exempt), not repayment guard | `disburseLoan`, `bulkLoanDisbursal`, `disburseLoanToSavings` in `d5-calledby-transferfunds` |
| Maturity payouts (FD/RD closure) | No | uses `transferFunds` (exempt) | `handleFDAccountMaturityClosure`, `handleFDAccountClosure`, `handleRDAccountClosure` in `d5-calledby-transferfunds` |
| Back-office/admin corrections | Exempt | administrative paths bypass customer guard (D3); collection-sheet bulk repayment calls domain directly | `CollectionSheetWritePlatformServiceJpaRepositoryImpl.java:131` → `makeLoanBulkRepayment` (direct `makeRepayment`) |
| GL/internal postings | No | no client; `transferFunds`/journal entries | `transferFunds` callers; D13 |
| Identity-document lifecycle | No | read-only projection; no lifecycle code added | D10; no new write to `m_client_identifier` |
| Account lifecycle / login / read-only | No | guards are on monetary write methods only | §1 anchors |
| Historical txn reversal/amend | No | undo/adjust methods are outside the guarded set | `d1-methods-transfer` includes `undo`/`reverseAllTransactions` (not guarded) |
| Interop / non-customer API channels | No | not modified | D14 |
| Batch `/batch` | Exempt | origin carrier (D6) — Open item #4 | `BatchApiResource.java:74-88` |

**"Which known key-point category did I not even look for?"** — I explicitly checked the category most likely to be missed: **create-channel / collection-sheet / GSIM / GLIM reverse callers that converge on the guarded methods** (CK-07/CK-16). This surfaced the two real false-block risks (GSIM self-invoke, GLIM bulk repayment) recorded as Open items #5/#6, and the transfer design choice (guard `create`, not `transferFunds`).

---
# Appendix B — D1–D8 × CP-01…CP-08 Cross-Cutting Matrix

Every cell carries evidence or an explicit "N/A because …". No blank cells. Evidence = pack job / `file:line` / D#.

| Dimension \ CP | CP-01 | CP-02 | CP-03 | CP-04 | CP-05 | CP-06 | CP-07 | CP-08 |
|---|---|---|---|---|---|---|---|---|
| **D1 Business rules & predicates** | Expired predicate (D1) — `DateUtils.java:238`, `ClientIdentifierStatus.java:27`; `d8-businessdate`=2, `d8-clientstatus`=1 | D2/D13 block deposit; predicate reused | D2 block withdrawal+force; predicate reused | D2/D4 repayment predicate (`isRecoveryRepayment=false`, `chargeRefundType==null`) | D2/D5 source-owner predicate; loan→savings exempt | Preserve valid/non-customer rules (D3) | Grace arithmetic on business date (D1/D7) | Error-code predicate surfaced (D8) |
| **D2 Data line & read path** | Read-only projection over `m_client_identifier` (D10) — `ClientIdentifier.java:62`, `d2-class-clientid`=1 | No schema change; txn rows only on success | No schema change; rollback on block | No schema change; loan txn only on success | No schema change; both legs rollback | No schema change to exempt flows | No DB config seed (D7); properties file only | No data exposure in envelope (AC-08.3) |
| **D3 Interface & contract** | Evaluator is internal; no API surface | 403 new code on deposit endpoint | 403 on withdrawal/force (+ gateway FD path) | 403 on repayment | 403 on transfer; both legs | Exempt endpoints unchanged | Config keys documented (AC-07.3) | Top-level `error.msg.client.credential.expired`; dedicated mapper (§3) |
| **D4 Module dependency / SPI** | Port in `fineract-core` (provider→core `build.gradle:141`); no inversion (D9) | Guard consumes port (no new edge) | Same | Same | Same | Exempt modules untouched (no new edges) | Auto-config registration (`…AutoConfiguration.imports:1`) | Mapper in `fineract-core` exceptionmapper package (existing scan) |
| **D5 Reverse callers / bypass** | Evaluator called only by guards | `d1-calledby-deposit`=2 (handler+GSIM) | `d1-calledby-withdrawal`=1, `forcewithdrawal`=1 | `d1-calledby-loanrepay`=5, `…chargerefund`=2 | `d1-calledby-transfercreate`=1; `transferFunds`=15 exempt | Exempt caller list Appendix C | N/A because config has no call-graph callers beyond the guards | Mapper selected by exception type; other exceptions legacy |
| **D6 Config & wiring** | Evaluator honors enabled/grace/document-types | Guard consults `enabled` (true bypass D12) | Same | Same | Same | Feature-off preserves baseline (AC-07.1/07.4) | Full CP — keys/defaults/fail-fast (D7) | Mapper is code-wired, not configurable (N/A because contract is fixed) |
| **D7 Build & tests** | Unit test determinism/boundaries | Integration 403+zero-write | Integration withdrawal/force + FD | Integration repayment + exemptions | Integration transfer both-legs | Regression + exempt-path tests | Config/fail-fast tests | Mapper + envelope + log tests |
| **D8 Verification / observability** | No side effects; row-count delta 0 | 403, no txn, balance unchanged | Same | schedule unchanged | both balances unchanged | Zero new regressions | Startup fails on invalid value | Generic message, no PII in body/log |

---

# Appendix C — Reverse Enumeration / False-Block Risk Table (all callers)

Method anchors re-verified by `rg` on clean HEAD `/tmp/fineract-clean`; AOS `calledBy` on snapshot `2586b612` (jobs shown). AOS caller sets and `rg` results reconciled; differences explained.

### C.1 `deposit(:Long:JsonCommand)` — CP-02 (`d1-calledby-deposit`=2)

| Caller (FQN) | Entry type | Blocked / Exempt | Evidence / decision |
|---|---|---|---|
| `savings.handler.DepositSavingsAccountCommandHandler.processCommand` | HTTP `command=deposit` (and `/batch`) | **BLOCKED** (D2) | `DepositSavingsAccountCommandHandler.java:40`; `SavingsAccountTransactionsApiResource.java:314` |
| ↳ same handler via `/batch` | batch | **EXEMPT** (D6 origin carrier) | `BatchApiResource.java:74-88`; Open item #4 |
| `SavingsAccountWritePlatformServiceJpaRepositoryImpl.gsimDeposit` (self-invoke) | GSIM bulk group deposit | **EXEMPT** (D6 origin set in GSIM handler; or D13 if group-owned) | `:268-275`; `GSIMDepositCommandHandler.java:41`; Open item #6 |

### C.2 `withdrawal(:Long:JsonCommand)` — CP-03 (`d1-calledby-withdrawal`=1)

| Caller | Entry type | Blocked / Exempt | Evidence |
|---|---|---|---|
| `WithdrawSavingsAccountCommandHandler.processCommand` | HTTP `command=withdrawal` (and `/batch`) | **BLOCKED** (D2); `/batch` EXEMPT (D6) | `WithdrawSavingsAccountCommandHandler.java:40`; `SavingsAccountTransactionsApiResource.java:316` |
| Gateway `TransferService` (customer self-transfer) | gateway withdrawal leg → same endpoint | **BLOCKED** (intended; first leg) | `TransferService.java:146-156` |
| Gateway `SavingsController.withdrawFromSource` (FD funding) | gateway withdrawal leg | **BLOCKED** (4xx must pass through — Open #2) | `SavingsController.java:138-148` |

### C.3 `forceWithdrawal(:Long:JsonCommand)` — CP-03 (`d1-calledby-forcewithdrawal`=1)

| Caller | Entry type | Blocked / Exempt | Evidence |
|---|---|---|---|
| `ForceWithdrawalSavingsAccountCommandHandler.processCommand` | HTTP `command=force-withdrawal` (and `/batch`) | **BLOCKED** (D2: force-withdrawal is customer-intent); `/batch` EXEMPT (D6) | `ForceWithdrawalSavingsAccountCommandHandler.java:40`; `SavingsAccountTransactionsApiResource.java:318` |

### C.4 Loan repayment — CP-04 (`d1-calledby-loanrepay`=5, `…chargerefund`=2, `d1-calledby-glimrepay`=1)

| Caller | Entry type | Blocked / Exempt | Evidence / decision |
|---|---|---|---|
| `LoanRepaymentCommandHandler.processCommand` (`REPAYMENT`, `isRecovery=false`) | HTTP `command=repayment` | **BLOCKED** (D2/D4) | `LoanRepaymentCommandHandler.java:47` |
| `LoanRecoveryPaymentCommandHandler` (`isRecovery=true`) | HTTP recovery | **EXEMPT** (D4) | `LoanRecoveryPaymentCommandHandler.java:40` |
| `LoanGoodwillCreditCommandHandler` (`GOODWILL_CREDIT`) | HTTP goodwill | **EXEMPT** (D4) | `LoanGoodwillCreditCommandHandler.java:47` |
| `LoanDownPaymentCommandHandler` (`DOWN_PAYMENT`) | HTTP down-payment | **EXEMPT** (D4) | `LoanDownPaymentCommandHandler.java:45` |
| `makeGLIMLoanRepayment` (→`makeLoanRepayment(REPAYMENT,false)`) | GLIM group bulk repayment (staff) | **EXEMPT** (D3/D6 bulk origin) | `LoanWritePlatformServiceJpaRepositoryImpl.java:975`; `GLIMBulkRepaymentCommandHandler.java:42`; Open item #5 |
| `LoanChargeWritePlatformServiceImpl.loanChargeRefund` (`chargeRefundChargeType=F/P`) | charge refund | **EXEMPT** (D4) | `LoanChargeWritePlatformServiceImpl.java:332-340` |
| `makeLoanRepayment` (thin delegate) | internal | passes predicate through | `LoanWritePlatformServiceJpaRepositoryImpl.java:982-986` |
| Collection-sheet `makeLoanBulkRepayment` | bulk collection sheet | **DOES NOT REACH GUARD** (calls `loanAccountDomainService.makeRepayment` directly) | `:1171,:1217`; `CollectionSheetWritePlatformServiceJpaRepositoryImpl.java:131` |

### C.5 `AccountTransfersWritePlatformServiceImpl.create(:JsonCommand)` — CP-05 (`d1-calledby-transfercreate`=1)

| Caller | Entry type | Blocked / Exempt | Evidence |
|---|---|---|---|
| `CreateAccountTransferCommandHandler.processCommand` | HTTP `POST /v1/accounttransfers` | **BLOCKED** when SAVINGS source (D2/D5); `loan→savings` EXEMPT (D5) | `CreateAccountTransferCommandHandler.java:41`; `AccountTransfersApiResource.java:85-93` |

### C.6 `transferFunds(:AccountTransferDTO)` — shared method, **NOT guarded** (`d1-calledby-transferfunds`=15; source `rg`=16 call sites / 8 files)

All callers are system/COB/batch/disbursement → **EXEMPT**; each is evidence that the guard must NOT live in `transferFunds`:

| Caller (from AOS `calledBy`, 15) | Kind | Classification |
|---|---|---|
| `ExecuteStandingInstructionsTasklet.transferAmount` | standing instructions / COB | EXEMPT (D3) |
| `TransferInterestToSavingsTasklet.execute` | interest posting | EXEMPT (D3) |
| `TransferFeeChargeForLoansTasklet.transferFeeCharge` | fee/charge | EXEMPT (D3) |
| `GuarantorDomainServiceImpl.transferAmount` | guarantor system | EXEMPT (D3) |
| `LoanChargeWritePlatformServiceImpl.payLoanCharge` | charge payment | EXEMPT (D3) |
| `LoanWritePlatformServiceJpaRepositoryImpl.bulkLoanDisbursal` | disbursement | EXEMPT (D3) |
| `LoanWritePlatformServiceJpaRepositoryImpl.disburseLoan` | disbursement | EXEMPT (D3) |
| `LoanWritePlatformServiceJpaRepositoryImpl.disburseLoanToSavings` | disbursement | EXEMPT (D3) |
| `DepositAccountDomainServiceJpa.handleFDAccountClosure` | FD closure | EXEMPT (D3) |
| `DepositAccountDomainServiceJpa.handleFDAccountMaturityClosure` | maturity payout | EXEMPT (D3) |
| `DepositAccountDomainServiceJpa.handleFDAccountPreMatureClosure` | FD closure | EXEMPT (D3) |
| `DepositAccountDomainServiceJpa.handleRDAccountClosure` | RD closure | EXEMPT (D3) |
| `DepositAccountDomainServiceJpa.handleRDAccountPreMatureClosure` | RD closure | EXEMPT (D3) |
| `DepositAccountWritePlatformServiceJpaRepositoryImpl.activateFDAccount` | activation transfer | EXEMPT (D3) |
| `DepositAccountWritePlatformServiceJpaRepositoryImpl.activateRDAccount` | activation transfer | EXEMPT (D3) |

**Reconciliation:** AOS `calledBy` returned 15 method nodes; `rg "\.transferFunds\("` returned 16 call sites across 8 files (one file calls it twice / self-composition), all within the same exempt families above. No customer-initiated caller of `transferFunds` exists — the customer transfer path goes through `create` (CP-05) and the gateway withdrawal→deposit composition (CP-02/CP-03).

### C.7 Overload resolution (guard anchors)

- `deposit` has multiple overloads (`SavingsAccountTransaction.deposit`, `SavingsAccount.deposit`, `SavingsAccountWritePlatformService.deposit`, integration-test helpers). The guarded one is `SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit(:Long:JsonCommand)` — confirmed by `rg` (only command handlers call the write-platform signature).
- `makeLoanRepayment`: guarded impl is `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment(:LoanTransactionType:Long:JsonCommand:boolean)`; 4 handlers + GLIM. Integration-test helpers with the same name are tests, not production callers.
- `create`: the guarded overload is `AccountTransfersWritePlatformServiceImpl.create(:JsonCommand)`; not `SavingsAccountWritePlatformService.create` (product creation) which appears in savings handlers.

---

# Appendix D — Self-Check Record

| Check | Result |
|-------|--------|
| Evidence pack built deterministically via `scripts/s3_evidence_pack.sh`; raw `aos` JSON not read/pasted | **PASS** — 47 jobs, `gaps=[]`, schema `s3-evidence-pack/v1` |
| Read-only AOS cache used (lookup-before-query, never overwritten) | **PASS** — pack reports 18 cache hits; cache files immutable under `/tmp/aos-REQ-001-*.json` |
| Provenance per claim = snapshot + exact command + raw count | **PASS** — snapshot `2586b612`; each claim cites pack job name + count; pack holds command + `cache_key`/`cache_file` |
| No sampling/truncation of result sets | **PASS** — `--field` used only to shrink fields, never the set; counts are full (`raw_count`) |
| Empty `link` treated as open item, not "no impact" | **PASS** — no guarded-method `calledBy` was empty; any gap would be an open item |
| All 8 dimensions D1–D8 have non-empty evidence | **PASS** — D1:14, D2:5, D3:4, D4:5, D5:7, D6:4, D7:4, D8:4 |
| CK-01…CK-16 all PASS/N/A with evidence; no blank | **PASS** — 16/16 filled |
| D1–D8 × CP-01…CP-08 matrix has no blank cell | **PASS** — Appendix B, every cell evidence or explicit "N/A because" |
| Reverse enumeration covers every caller (AOS + rg reconciled) | **PASS** — Appendix C; `transferFunds` 15/16 reconciled |
| Every change point maps to D#; no contradiction | **PASS** — Appendix E |
| AOS mandatory (R8); no static/grep-only substitution | **PASS** — ontology jobs drive conclusions; source reads only for non-ontology facts |
| Clean worktrees only (`/tmp/*-clean`); contaminated live trees unused | **PASS** — git `7b896ad631` / `ad5f828` verified |
| No signed-off artifact / stage-gate-log.json modified | **PASS** — only `regen-S3-alink/` written |
| Build-quality obligation noted (D16) | **PASS** — CK-11; new files need license header + Checkstyle/SpotBugs/Spotless/errorprone |
| Token accounting not fabricated (D18) | **PASS** — PM-owned; no token numbers invented |

---

# Appendix E — Per-Change-Point D# Mapping

| CP | S1 item | D# implemented | Boundary not crossed / N/A |
|----|---------|----------------|----------------------------|
| CP-01 | REQ-001-01 | **D1, D10, D13, D17** | N/A D2/D4/D5/D6 (no write flow / config / transfer here) |
| CP-02 | REQ-001-02 | **D2, D10, D11, D12, D13** | N/A D4/D5 (not loan/transfer) |
| CP-03 | REQ-001-03 | **D2, D11, D13** | N/A D4/D5 |
| CP-04 | REQ-001-04 | **D2, D4, D11** | N/A D5 |
| CP-05 | REQ-001-05 | **D2, D5, D11, D13** | N/A D4 (not loan repayment) |
| CP-06 | REQ-001-06 | **D3, D6, D13** | N/A D1/D4/D5 (non-regression) |
| CP-07 | REQ-001-07 | **D7, D12** | N/A D8 (error contract separate) |
| CP-08 | REQ-001-08 | **D8** | N/A D7 (no config) |

**Cross-cutting:** D9 (no dependency inversion) → CP-01/CP-07 placement; D14 (other channels out of scope) → all CP (non-impact); D15 (error-path persistence) → CP-02..05; D16 (build gates) → all new files; D18 (token accounting) → PM.

---

*Evidence pack: `regen-S3-alink/evidence-pack.json` (schema `s3-evidence-pack/v1`). AOS snapshots: fineract `2586b612-f8b5-4458-912b-48f0bfae88be`, gateway `b30ea43d-cd7d-443a-964f-b41f896b0dec`. This report is based on the clean baseline worktrees; it is pending human review and is not sign-off.*
