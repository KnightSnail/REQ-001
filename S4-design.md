# Overall Design Document — REQ-001 Customer Credential Expiry Interception

> Version: v1.0 (contract-frozen)  Review status: AI self-review passed; human S4 sign-off pending (PM records `signed_off_by`)
> Inputs: S1 requirement item list (`REQ-001-01`…`REQ-001-08`, 25 ACs), S3 impact analysis reports `S3-impact-A.md` / `S3-impact-B.md` / `S3-impact-comparison.md` (20261216-fineract `7b896ad631`, abnk-system `ad5f828`), frozen decisions D1–D18 in `clarifications.md`.

> **Design-only stage.** No product source is edited here. The coding boundary for S5 is `S4-updated-impact-file-list.md`. All decisions below implement the already-frozen D1–D18; no `D#` is added, changed or reopened.

---

## 1. Design Overview

### 1.1 Requirement item ↔ design section mapping

| Requirement item ID | Design section | Modules involved |
|---------------------|----------------|------------------|
| REQ-001-01 (eligibility decision) | 3.1 | `fineract-core` `portfolio.client.domain` / `portfolio.client.service` |
| REQ-001-02 (savings deposit) | 3.2 | `fineract-provider` `portfolio.savings.service` |
| REQ-001-03 (savings withdrawal + force) | 3.3 | `fineract-provider` `portfolio.savings.service` |
| REQ-001-04 (loan repayment) | 3.4 | `fineract-provider` `portfolio.loanaccount.service` |
| REQ-001-05 (customer account transfer) | 3.5 | `fineract-provider` `portfolio.account.service` |
| REQ-001-06 (non-regression / exemptions) | 3.6 | `fineract-core` batch + import handlers + `fineract-loan` GLIM |
| REQ-001-07 (configuration switch) | 3.7 | `fineract-core` configuration + `custom/abnk/localization/identity` auto-config |
| REQ-001-08 (clean error contract) | 3.8 | `fineract-core` exception/exceptionmapper + `abnk-system` customer gateway |

### 1.2 One-paragraph architecture

A deterministic, read-only expiry evaluator lives in `fineract-core`. It is exposed to `fineract-provider` through a small SPI (`CredentialExpiryGuard`) that the three write services call after authoritative request assembly and before the first business write. A new independent Spring Boot auto-configuration in `custom/abnk/localization/identity` supplies the guard bean and binds `abnk.credential-expiry.*`; it is reached through the **existing** `fineract-provider → custom:abnk:localization:starter → identity` edge (`fineract/fineract-provider/dependencies.gradle:27,48`; `fineract/custom/abnk/localization/starter/dependencies.gradle:21`) so no new provider→custom dependency is introduced. A dedicated exception + `@Provider` mapper emits HTTP 403 with a **top-level** `userMessageGlobalisationCode = error.msg.client.credential.expired`. Batch/import/listener/GLIM paths set an explicit command-origin exemption carrier at entry and clear it in `finally`. The customer gateway propagates the fineract 403 body verbatim for this one code instead of re-shaping it to 400/502.

---

## 2. Global Design Decisions

### 2.1 Layering, module direction and proof of D9

| Concern | Placement | Why |
|---|---|---|
| Projection + repository finder | `fineract-core` `org.apache.fineract.portfolio.client.domain` | `fineract-provider` already depends on `:fineract-core` (`fineract/fineract-provider/dependencies.gradle:27`); `ClientIdentifierRepository` is already there (`.../client/domain/ClientIdentifierRepository.java:24`). |
| Predicate + SPI + default/no-op impl + exception + mapper + properties + origin carrier | `fineract-core` | Same edge; `fineract-core` already uses `@ConfigurationProperties` (`.../infrastructure/core/config/FineractProperties.java:39`) so D7 is implementable there. |
| Guard bean wiring (auto-config) | `custom/abnk/localization/identity` | `fineract-provider` already depends on `:custom:abnk:localization:starter` (`fineract/fineract-provider/dependencies.gradle:48`), and the starter depends on identity (`fineract/custom/abnk/localization/starter/dependencies.gradle:21`). No new edge from provider to custom. |

**Direction proof.** `fineract-provider → fineract-core` at `fineract-provider/dependencies.gradle:27`; `fineract-provider → custom:abnk:localization:starter` at `:48`; `starter → identity` at `starter/dependencies.gradle:21`. Therefore a core interface is visible to provider, and an identity auto-config is visible at runtime through the pre-existing starter edge. `identity/dependencies.gradle:20-21` is currently an empty block and must add `implementation(project(':fineract-core'))`. There is no edge `fineract-core → custom/abnk` and none is added.

### 2.2 Expired predicate (D1, D17)

Blocked iff **at least one** identifier row has `status = 200` (ACTIVE, `ClientIdentifierStatus.java:29-31`), `expiry_date` non-null, and `expiry_date + graceDays < businessDate`. `expiry_date + graceDays == businessDate` is valid; `expiry_date == null` never expires; no ACTIVE row means allowed. Business date is `DateUtils.getBusinessLocalDate()` (`fineract-core/.../infrastructure/core/service/DateUtils.java:238-239`), never `LocalDate.now()`. Evaluation is order-independent (`anyMatch`) and side-effect free (read-only projection only). graceDays default 0.

### 2.3 Read path (D10)

A closed interface projection `ClientIdentifierExpiryView` plus one repository finder select only `identifierId, documentTypeId, expiryDate, status`. **No** `document_key`; the `ClientIdentifier` entity API is not widened and no existing read service is reused. JPQL aliases avoid reserved words: `identifierId` (not `id`) per D17, proven by a real query-creation test at S6.

### 2.4 Guard SPI and placement (D11)

`CredentialExpiryGuard#check(Long clientId)` is a no-op for `clientId == null`, unknown client, or when disabled; it throws `ClientCredentialExpiredException` on block. Provider services receive the guard by constructor. Placement: **after the authoritative account/loan assembly and existing active check, before the first business write** (`m_payment_detail` / `m_savings_account_transaction` / `m_loan_transaction` / `m_account_transfer*`). Withdrawal/force-withdrawal/transfer currently persist `m_payment_detail` before assembly (`SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:368` before `:372`; `:433` before `:437`; `AccountTransfersWritePlatformServiceImpl.java:120` before `:132/:159`), so assembly is hoisted above payment-detail creation and the guard is placed immediately after assembly. For allowed requests the success path is unchanged; only the order of an already-read validation step moves ahead of the payment-detail insert.

### 2.5 Exemption carrier (D3, D6)

`CommandOriginContext` holds a `ThreadLocal<Origin>` with `CUSTOMER` (default) and `EXEMPT`. Entry points set `EXEMPT` and clear in `finally`; the guard returns immediately when `EXEMPT`. No exemption is decided by endpoint name or by thread identity, and no stale value can survive a pooled thread because every setter has a matching `finally` clear. `/batch`, bulk-import handlers, the bulk-import listener and GLIM bulk repayment are covered (see §4 C10).

### 2.6 Configuration surface (D7, D12, D16)

`@ConfigurationProperties(prefix = "abnk.credential-expiry")`, no `c_configuration` insert and no Liquibase seed:

| Key | Type | Default | Validation |
|---|---|---|---|
| `abnk.credential-expiry.enabled` | boolean | `true` | binding only |
| `abnk.credential-expiry.grace-days` | int | `0` | `@Min(0)` |
| `abnk.credential-expiry.document-types` | `List<Integer>` (`document_type_id`) | empty = all | each value `> 0`; binding of a non-numeric token fails startup; negative/zero fails startup naming property and value |

Invalid values fail startup. `enabled=false` selects `NoOpCredentialExpiryGuard`, which performs **zero** identifier lookups. The auto-config condition is **only** the credential-expiry properties; it does not depend on `abnk.localization.enabled` (`AbnkLocalizationAutoConfiguration.java:27` remains untouched).

### 2.7 Error contract (D8)

Dedicated `ClientCredentialExpiredException extends AbstractPlatformException` with code `error.msg.client.credential.expired` and a generic message; no document number/type/expiry/issuer, no args. Dedicated `@Provider @Component` mapper returns HTTP **403** and builds the body with `ApiGlobalErrorResponse.create(403, "error.msg.client.credential.expired", genericDeveloperMessage, genericUserMessage)` so the code is **top-level** (`ApiGlobalErrorResponse.java:63` field, `:74-84` factory). The legacy `PlatformDomainRuleExceptionMapper` (`:47-53`) and `ApiGlobalErrorResponse.domainRuleViolation` (`:134-140`, hard-coded top-level `validation.msg.domain.rule.violation` at `:139`) are left unchanged and never used for this exception. Mapper registration is the existing `@Provider` bean scan (`JerseyConfig.java:57-60`).

### 2.8 Audit row and idempotency (D15)

The command-audit row may remain (`SynchronousCommandProcessingService.java:138-140` saves it before handler dispatch at `:159`). A credential rejection writes no business rows because the guard runs before the first write. To avoid poisoning the idempotency key, a **single narrow branch** in `persistFinalErrorResult` (`SynchronousCommandProcessingService.java:205-222`) detects `ClientCredentialExpiredException`, keeps the audit row/status, and releases the key by setting `commandSource.idempotencyKey = null` before `saveResult`. No other exception path changes; `idempotency_key` is nullable (`CommandSource.java:123-124`). A corrected retry with the same key therefore finds no row and can succeed.

### 2.9 Gateway propagation (CP-09, D8/D14)

`abnk-system` is HTTP-only; no Gradle edge to `fineract`. When the debit leg is rejected with status 403 and body top-level `userMessageGlobalisationCode == error.msg.client.credential.expired`:
- `TransferService.executeTransfer` returns `ResponseEntity.status(403).body(downstreamBody)` (pass-through) instead of `badRequest(...)` (`TransferService.java:146-155`); no deposit leg, no compensation, no reversal.
- `SavingsController.withdrawFromSource` throws a dedicated gateway `CredentialExpiredException(body)` instead of `IllegalStateException` (`SavingsController.java:142-148`); `CustomerChannelAdvice` adds one handler returning 403 with the same downstream body (`CustomerChannelAdvice.java:16-21` stays for all other `IllegalStateException` → 502).
All other gateway errors keep their current mapping (4xx→400, 5xx→502, ownership→403). The pass-through body is the fineract `ApiGlobalErrorResponse`, so the four blocked flows share status class, top-level code and body shape (AC-08.1/AC-08.4).

### 2.10 DO-NOT-TOUCH list

| Do not touch | Reason / evidence |
|---|---|
| `ClientIdentifier` entity API (`ClientIdentifier.java`) | D10 forbids widening; projection is used instead. |
| `ClientIdentifierStatus` values | ACTIVE=200 is authoritative (D17). Read only. |
| `ApiGlobalErrorResponse.domainRuleViolation` body; `PlatformDomainRuleExceptionMapper` | D8: legacy path stays for all other domain-rule exceptions (`ApiGlobalErrorResponse.java:134-140`). |
| `m_client_identifier` DDL, Liquibase changelog, `c_configuration` seeds | D7/D10: read-only columns already exist (`0248_add_dates_to_client_identifier.xml:26-29`). |
| `transferFunds` and its 15 system callers | D3/D5: system/standing/interest/fee/guarantor/disbursal paths stay unguarded (`AccountTransfersWritePlatformServiceImpl.java:285`). |
| `makeLoanBulkRepayment` collection-sheet path | Does not reach the guard (`LoanWritePlatformServiceJpaRepositoryImpl.java:1171→1217`). |
| Interop / non-customer channels | D14 explicit non-impact. |
| `AbnkLocalizationAutoConfiguration` and `abnk.localization.enabled` | New auto-config is independent (D7). |
| Existing test assertions / regression suites | May only gain a mock for the new constructor collaborator; expectations must not be weakened (AC-06.5). |
| Idempotency resolution order (`SynchronousCommandProcessingService.java:131-133`) | Only the narrow key-release branch in §2.8 is added. |

### 2.11 Dependency and wiring notes (`@Bean` / manual-`new` ripple)

The three services are `@RequiredArgsConstructor` with explicit `@Bean` factory methods that call `new`:
- `SavingsConfiguration.savingsAccountWritePlatformService` (`fineract-provider/.../portfolio/savings/starter/SavingsConfiguration.java:384-405`) → add a `CredentialExpiryGuard` parameter and pass it to the constructor.
- `AccountConfiguration.accountTransfersWritePlatformService` (`.../portfolio/account/starter/AccountConfiguration.java:89-101`) → same.
- `LoanAccountConfiguration.loanWritePlatformService` (`.../portfolio/loanaccount/starter/LoanAccountConfiguration.java:419-458`) → same.

No other manual `new` site exists (`rg` over `fineract`). The bean itself is declared once, in the new identity auto-config:

```java
@AutoConfiguration
@EnableConfigurationProperties(CredentialExpiryProperties.class)
public class AbnkCredentialExpiryAutoConfiguration {
  @Bean @ConditionalOnMissingBean(CredentialExpiryGuard.class)
  CredentialExpiryGuard credentialExpiryGuard(CredentialExpiryProperties p, ClientIdentifierRepository repo) {
    return p.isEnabled() ? new DefaultCredentialExpiryGuard(repo, p) : NoOpCredentialExpiryGuard.INSTANCE;
  }
}
```

registered by appending one line to `custom/abnk/localization/starter/src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (existing pattern line 1). No dependence on `abnk.localization.enabled`.

### 2.12 Build gates (D16)

`custom/abnk` is **not** exempt: checkstyle/spotbugs exemptions cover only `:custom:acme:` (`fineract/build.gradle:603-605`, `:826-829`); Spotless license header is at `:568` with license text `:388-392`. Every new fineract file (core, provider, custom/abnk) carries the Apache header and must pass `spotlessCheck`. `abnk-system/channels/gateway/build.gradle:63-64` has test only; new gateway files follow the existing gateway package style.

---

## 3. Detailed Design per Requirement Item

### 3.1 REQ-001-01 — Deterministic credential-expiry decision

#### 3.1.1 Functional Design

`ClientCredentialExpiryEvaluator` reads the projection for a client and returns `true` iff any ACTIVE, non-null-expiry row satisfies `expiryDate.plusDays(graceDays).isBefore(businessDate)`. It filters `documentTypes` when configured, then applies `anyMatch`. `DefaultCredentialExpiryGuard` calls the evaluator; on `true` it throws `ClientCredentialExpiredException`. `NoOpCredentialExpiryGuard` always allows. Null/unknown client → allow (D13).

#### 3.1.2 Data Design

Read-only `m_client_identifier`; no DDL, no migration. Projection fields map to existing columns `id, document_type_id, expiry_date, status` (`ClientIdentifier.java:53-66`; `0248_add_dates_to_client_identifier.xml:26-29`).

DB dark lines:

| Table | Change | Mapper | Entity | Evidence |
|---|---|---|---|---|
| `m_client_identifier` | read-only, no DDL | none | `ClientIdentifier` | `ClientIdentifier.java:53-66` |
| `m_savings_account_transaction`, `m_loan_transaction`, `m_account_transfer*`, `m_payment_detail` | no write on block | none | see §3.2–3.5 | write sites cited per flow |

#### 3.1.3 Interface Design

New internal SPI: `void CredentialExpiryGuard.check(Long clientId)`. New projection interface. No HTTP contract of its own. Contract change: no.

#### 3.1.4 Impact Analysis

##### 3.1.4.1 Change Scope and Functional Impact Analysis

| Change scope | Affected functional modules |
|---|---|
| New read projection + finder + evaluator + guard SPI/impl | `fineract-core` `portfolio.client.domain`, `portfolio.client.service` |

##### 3.1.4.2 Data-Line Adjustment Impact Analysis

Read-only query against existing columns; no data sync, no migration, no backfill. AOS `m_client_identifier` column metadata is stale; Java entity + Liquibase are authoritative (S2 open item 1, `ClientIdentifier.java:53-66`).

##### 3.1.4.3 Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis |
|---|---|---|---|---|
| `CredentialExpiryGuard` (in-process SPI) | `check(Long)` | new | none | Internal only; consumed by 3 provider services; no serialized contract. |

#### 3.1.5 Design Additions

| File/table/interface | Reason for addition | Corresponding design section |
|---|---|---|
| `ClientIdentifierExpiryView.java` | D10 read-only projection | 3.1.2 |
| `ClientIdentifierRepository.java` finder | D10/D17 query | 3.1.2 |
| `ClientCredentialExpiryEvaluator.java` | D1 predicate | 3.1.1 |
| `CredentialExpiryGuard.java`, `DefaultCredentialExpiryGuard.java`, `NoOpCredentialExpiryGuard.java` | SPI + enabled/disabled behaviour | 3.1.1, 3.7 |

---

### 3.2 REQ-001-02 — Savings deposit interception

#### 3.2.1 Functional Design

In `deposit` (`SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:281`): existing validation → `assembleFrom` (`:289`) → `checkClientOrGroupActive` (`:295`) → **`credentialExpiryGuard.check(account.clientId())`** → payment detail (`:307`) → `handleDeposit` (`:310`) → save (`:313`). No business write precedes the guard. Valid customers follow the identical path.

#### 3.2.2 Data Design

No `m_payment_detail` / `m_savings_account_transaction` row on block (`:307`, `:313`). No DDL change.

#### 3.2.3 Interface Design

`POST /v1/savingsaccounts/{savingsId}/transactions?command=deposit` (`SavingsAccountTransactionsApiResource.java:314,324`). Contract change: **new error response only** — 403 + top-level `error.msg.client.credential.expired`; success payload unchanged.

#### 3.2.4 Impact Analysis

##### 3.2.4.1 Change Scope and Functional Impact Analysis

| Change scope | Affected functional modules |
|---|---|
| Guard call in `deposit` | `fineract-provider` `portfolio.savings.service` |

##### 3.2.4.2 Data-Line Adjustment Impact Analysis

No sync/migration; blocked request persists zero business rows; audit row per §2.8.

##### 3.2.4.3 Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis |
|---|---|---|---|---|
| `POST /v1/savingsaccounts/{id}/transactions?command=deposit` | `SavingsAccountTransactionsApiResource.transaction` | change | none | Adds 403 credential error; valid path unchanged. GSIM alias (`gsimDeposit` `:268-276`) reaches the same guard; group-owned null client fails open (D13). |

#### 3.2.5 Design Additions

| File/table/interface | Reason for addition | Corresponding design section |
|---|---|---|
| `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | guard call in `deposit` | 3.2.1 |
| `SavingsConfiguration.java` | constructor collaborator wiring | 2.11 |

---

### 3.3 REQ-001-03 — Savings withdrawal and force-withdrawal interception

#### 3.3.1 Functional Design

`withdrawal` (`:354`) and `forceWithdrawal` (`:419`) are **separate methods**. Hoist the read/validation block `assembleFrom` + `getGsim` + `checkClientOrGroupActive` (`:372-377` and `:437-442`) above `createAndPersistPaymentDetail` (`:368` and `:433`), then call `credentialExpiryGuard.check(account.clientId())` before the payment-detail insert. The remainder (`handleWithdrawal` `:388`/`:454`, save `:391`/`:457`) is unchanged. For allowed requests, the same validations run with the same inputs; only a read/active-check now precedes an insert that was already conditional on them.

#### 3.3.2 Data Design

No `m_payment_detail` or `m_savings_account_transaction` row on block; no DDL.

#### 3.3.3 Interface Design

Same route with `command=withdrawal` / `command=force-withdrawal` (`SavingsAccountTransactionsApiResource.java:316-317`). Contract change: new 403 error only.

#### 3.3.4 Impact Analysis

##### 3.3.4.1 Change Scope and Functional Impact Analysis

| Change scope | Affected functional modules |
|---|---|
| Guard + write-order fix in `withdrawal`, `forceWithdrawal` | `fineract-provider` `portfolio.savings.service` |

##### 3.3.4.2 Data-Line Adjustment Impact Analysis

No sync/migration; on block zero business rows and no payment-detail row. The hoist removes the partial-row window identified in S3 Open item 1.

##### 3.3.4.3 Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis |
|---|---|---|---|---|
| `POST /v1/savingsaccounts/{id}/transactions?command=withdrawal` | `SavingsAccountTransactionsApiResource.transaction` | change | none | 403 credential error; valid path unchanged; FD-funding withdrawal is blocked here and surfaced by CP-09. |
| `POST /v1/savingsaccounts/{id}/transactions?command=force-withdrawal` | same | change | none | Force is a separate method and is also blocked (D2). |

#### 3.3.5 Design Additions

| File/table/interface | Reason for addition | Corresponding design section |
|---|---|---|
| `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | guard + assembly hoist in two methods | 3.3.1 |

---

### 3.4 REQ-001-04 — Loan repayment interception

#### 3.4.1 Functional Design

In `makeLoanRepaymentWithChargeRefundChargeType` (`:1121`): validate (`:1124-1125`) → `assembleFrom` (`:1145`) → **conditional guard** → payment detail (`:1146`) → `makeRepayment` (`:1151`). Guard predicate (D4): `repaymentTransactionType == REPAYMENT && !isRecoveryRepayment && chargeRefundChargeType == null`; only then `credentialExpiryGuard.check(loan.getClientId())` (`Loan.java:1128`). Recovery, down-payment, goodwill, charge-refund and the collection-sheet bulk path remain exempt.

#### 3.4.2 Data Design

No `m_loan_transaction` / `m_payment_detail` row on block. No DDL.

#### 3.4.3 Interface Design

`POST /v1/loans/{loanId}/transactions?command=repayment` (`LoanTransactionsApiResource.java:285-311,570,579`). Contract change: new 403 error only.

#### 3.4.4 Impact Analysis

##### 3.4.4.1 Change Scope and Functional Impact Analysis

| Change scope | Affected functional modules |
|---|---|
| Conditional guard in repayment service | `fineract-provider` `portfolio.loanaccount.service` |

##### 3.4.4.2 Data-Line Adjustment Impact Analysis

No sync/migration; blocked repayment leaves balances and schedule untouched; audit row per §2.8.

##### 3.4.4.3 Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis |
|---|---|---|---|---|
| `POST /v1/loans/{id}/transactions?command=repayment` | `LoanTransactionsApiResource.executeLoanTransaction` | change | none | REPAYMENT blocked; recovery/goodwill/down-payment/charge-refund unchanged (D4). |

#### 3.4.5 Design Additions

| File/table/interface | Reason for addition | Corresponding design section |
|---|---|---|
| `LoanWritePlatformServiceJpaRepositoryImpl.java` | conditional guard after assembly | 3.4.1 |
| `LoanAccountConfiguration.java` | constructor collaborator wiring | 2.11 |

---

### 3.5 REQ-001-05 — Customer account transfer interception

#### 3.5.1 Functional Design

In `create` (`:102`): keep the existing source/target parsing (`:112-118`). For savings-source branches only (`isSavingsToSavingsAccountTransfer`, `isSavingsToLoanAccountTransfer`) assemble the source account and call `credentialExpiryGuard.check(fromSavingsAccount.clientId())` **before** the shared `createAndPersistPaymentDetail` (`:120`); reuse the assembled source in the branches. The loan→savings refund branch (`:185-204`) and `transferFunds` (`:285`) are not guarded (D5/D3). Destination-owner status is never consulted.

#### 3.5.2 Data Design

No `m_account_transfer` / `m_account_transfer_transaction` / `m_payment_detail` row on block; both legs absent. No DDL.

#### 3.5.3 Interface Design

`POST /v1/accounttransfers` (`AccountTransfersApiResource.java:85-97`). Contract change: new 403 error only.

#### 3.5.4 Impact Analysis

##### 3.5.4.1 Change Scope and Functional Impact Analysis

| Change scope | Affected functional modules |
|---|---|
| Guard + pre-payment-detail assembly for savings-source transfers | `fineract-provider` `portfolio.account.service` |

##### 3.5.4.2 Data-Line Adjustment Impact Analysis

No sync/migration; zero business rows on block.

##### 3.5.4.3 Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis |
|---|---|---|---|---|
| `POST /v1/accounttransfers` | `AccountTransfersApiResource.create` | change | none | Block when source owner expired; loan→savings refund exempt; destination owner never decides. |

#### 3.5.5 Design Additions

| File/table/interface | Reason for addition | Corresponding design section |
|---|---|---|
| `AccountTransfersWritePlatformServiceImpl.java` | pre-write guard + assembly hoist | 3.5.1 |
| `AccountConfiguration.java` | constructor collaborator wiring | 2.11 |

---

### 3.6 REQ-001-06 — Preserve valid-customer and system behaviour (exemptions)

#### 3.6.1 Functional Design

System/interest/charge/COB/GL/back-office paths never reach the guarded methods by construction (`transferFunds` unguarded, `makeLoanBulkRepayment` bypass, interest/charge services separate). Paths that **do** reach the guarded methods but must stay exempt are marked through `CommandOriginContext`: `/batch`, savings/loan bulk import, the bulk-import listener, and GLIM bulk repayment. Each set is paired with a `finally` clear (no thread-local leak).

#### 3.6.2 Data Design

No schema change. `CommandOriginContext` is in-memory only.

#### 3.6.3 Interface Design

No external interface. Behavioural contract: batch/import succeed for an expired customer while the HTTP command is blocked.

#### 3.6.4 Impact Analysis

##### 3.6.4.1 Change Scope and Functional Impact Analysis

| Change scope | Affected functional modules |
|---|---|
| Origin carrier + set/clear at exempt entries | `fineract-core` batch/commands, `fineract-provider` bulk import, `fineract-loan` GLIM |

##### 3.6.4.2 Data-Line Adjustment Impact Analysis

None; exemption is in-memory. Audit/business persistence unchanged for allowed paths.

##### 3.6.4.3 Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis |
|---|---|---|---|---|
| `POST /v1/batches` | `BatchApiResource.handleBatchRequests` → `BatchApiServiceImpl.executeRequest` | change (exempt) | none | Commands run under `EXEMPT`, cleared in `finally`. |
| Bulk import (savings txns / loan repayment) | import handlers + listener | change (exempt) | upload channel | Same command wrappers, exemption set at handler entry. |
| GLIM bulk repayment | `GLIMBulkRepaymentCommandHandler.processCommand` | change (exempt) | none | Back-office group bulk must not be false-blocked (S3 Open item 4). |

#### 3.6.5 Design Additions

| File/table/interface | Reason for addition | Corresponding design section |
|---|---|---|
| `CommandOriginContext.java` | explicit origin carrier | 2.5 |
| `BatchApiServiceImpl.java`, `SavingsTransactionImportHandler.java`, `LoanRepaymentImportHandler.java`, `BulkImportEventListener.java`, `GLIMBulkRepaymentCommandHandler.java` | set/clear in `finally` | 3.6.1 |

---

### 3.7 REQ-001-07 — Operational configuration switch

#### 3.7.1 Functional Design

`CredentialExpiryProperties` binds the three keys; `@Validated` + `@Min(0)` + token validation fail startup with property and value. The auto-config creates the real guard when `enabled=true` and the no-op guard when `false`, so disabling performs zero identifier reads. It does not read `abnk.localization.enabled`.

#### 3.7.2 Data Design

No DB seed, no Liquibase changeset (D7).

#### 3.7.3 Interface Design

Configuration contract only (properties file/env). No HTTP contract.

#### 3.7.4 Impact Analysis

##### 3.7.4.1 Change Scope and Functional Impact Analysis

| Change scope | Affected functional modules |
|---|---|
| Properties + independent auto-config + bean wiring | `fineract-core` config, `custom/abnk/localization/identity` |

##### 3.7.4.2 Data-Line Adjustment Impact Analysis

None; no persistence of configuration.

##### 3.7.4.3 Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis |
|---|---|---|---|---|
| `abnk.credential-expiry.*` | Spring `@ConfigurationProperties` | new | ops/config | Defaults documented in §2.6 and generated metadata; invalid values stop startup. |

#### 3.7.5 Design Additions

| File/table/interface | Reason for addition | Corresponding design section |
|---|---|---|
| `CredentialExpiryProperties.java` | D7 bound properties | 2.6 |
| `AbnkCredentialExpiryAutoConfiguration.java` | independent bean registration | 2.11 |
| `identity/dependencies.gradle`, starter `AutoConfiguration.imports`, `additional-spring-configuration-metadata.json` | module dependency, registration, documented keys | 2.1, 2.6 |

---

### 3.8 REQ-001-08 — Clean, non-leaking error contract (incl. gateway)

#### 3.8.1 Functional Design

Guard throws `ClientCredentialExpiredException`; the dedicated mapper returns 403 with top-level code and generic message. It never logs or serializes document data. Gateway passes the same body through for this code.

#### 3.8.2 Data Design

None.

#### 3.8.3 Interface Design

Contract change: new 403 error on all five guarded command routes; gateway 403 pass-through for transfer and FD funding. Body shape is the existing `ApiGlobalErrorResponse` JSON.

#### 3.8.4 Impact Analysis

##### 3.8.4.1 Change Scope and Functional Impact Analysis

| Change scope | Affected functional modules |
|---|---|
| Exception + mapper; gateway propagation | `fineract-core` exception/exceptionmapper, `abnk-system` customer/transfer |

##### 3.8.4.2 Data-Line Adjustment Impact Analysis

None.

##### 3.8.4.3 Interface Impact Analysis

| Interface name | Interface function name | Type | External systems involved | Impact analysis |
|---|---|---|---|---|
| Four core command routes (§3.2–3.5) | see §3.2.3–3.5.3 | change | none | 403 + top-level `error.msg.client.credential.expired`, generic message, no PII/stack. |
| Gateway `POST /abnk/api/v1/accounts/{id}/transfer` | `TransferService.executeTransfer` | change | fineract HTTP | 403 body pass-through; no deposit/compensation on blocked debit. |
| Gateway `POST /abnk/api/v1/savings` (FD funding) | `SavingsController.withdrawFromSource` + `CustomerChannelAdvice` | change | fineract HTTP | 403 body pass-through instead of 502. |

#### 3.8.5 Design Additions

| File/table/interface | Reason for addition | Corresponding design section |
|---|---|---|
| `ClientCredentialExpiredException.java`, `ClientCredentialExpiredExceptionMapper.java` | D8 dedicated contract | 2.7 |
| gateway `CredentialExpiredException.java`, `CustomerChannelAdvice.java`, `FineractClient.java` | 403 body pass-through with one shared predicate | 2.9 |
| `SynchronousCommandProcessingService.java` | narrow idempotency-key release (§2.8) | 2.8 |

---

## 4. Contract Changes and Frozen Baseline

> Baseline is frozen at v1.0. Any later change to these items requires the S4 change process and full-chain notification.

| # | Interface / item | Change content | Contract change | Frozen baseline | Notification scope |
|---|---|---|---|---|---|
| C1 | Exception | New `org.apache.fineract.infrastructure.core.exception.ClientCredentialExpiredException extends AbstractPlatformException` | yes (new type) | No public fields; message constants only; no document args | S5/S6, core owners |
| C2 | Exception mapper | New `org.apache.fineract.infrastructure.core.exceptionmapper.ClientCredentialExpiredExceptionMapper` (`@Provider @Component @Scope("singleton")`, `errorCode()=2010`) | yes (new provider) | Mapper type + `errorCode` fixed; auto-registered by `JerseyConfig.java:57-60` | S5/S6 |
| C3 | Wire error | HTTP **403**; top-level `userMessageGlobalisationCode = error.msg.client.credential.expired`; generic developer/user message; no `documentKey`/expiry/type/issuer/stack/SQL | yes | `ApiGlobalErrorResponse.create(403, CODE, genericDev, genericUser)`; legacy mapper untouched | S5/S6, gateway, contract consumers |
| C4 | Config | Prefix `abnk.credential-expiry`; keys `enabled` (true), `grace-days` (0), `document-types` (empty = all numeric `document_type_id`s); invalid fails startup | yes (new config) | Names, defaults and validation fixed; no `c_configuration`/Liquibase | Ops/S6/S7 |
| C5 | Projection | `org.apache.fineract.portfolio.client.domain.ClientIdentifierExpiryView` with `getIdentifierId(): Long`, `getDocumentTypeId(): Long`, `getExpiryDate(): LocalDate`, `getStatus(): Integer` | yes (new type) | Interface only; never exposes `document_key` | S5/S6 |
| C6 | Repository finder | `ClientIdentifierRepository.findActiveExpiryViewsByClientId(@Param("clientId") Long, @Param("activeStatus") Integer): List<ClientIdentifierExpiryView>`; JPQL aliases `identifierId, documentTypeId, expiryDate, status`; no `id` alias | yes (new query) | Signature + alias names fixed; query-creation test required (D17) | S5/S6 |
| C7 | SPI | `org.apache.fineract.portfolio.client.service.CredentialExpiryGuard` with `void check(Long clientId)` | yes (new SPI) | No checked exceptions; loud contract = `ClientCredentialExpiredException`; null/unknown = no-op | S5/S6 |
| C8 | Origin carrier | `org.apache.fineract.commands.context.CommandOriginContext` with `Origin {CUSTOMER, EXEMPT}`, `setExempt()`, `clear()`, `isExempt()` | yes (new internal API) | Set/clear must be `finally`-paired | S5/S6 |
| C9 | Guarded entry points | Exact list in §4.1 below | yes (new error on each) | Method + line anchors fixed | S5/S6 |
| C10 | Exempt entry points | Exact list in §4.2 below | no wire change (behavioural) | Anchors fixed | S5/S6 |
| C11 | Gateway propagation | For code `error.msg.client.credential.expired` only: propagate 403 + downstream body; all other errors unchanged | yes (error behaviour) | `TransferService`, `SavingsController`, `CustomerChannelAdvice`, `FineractClient.FineractResponse.isCredentialExpired()` | S5/S6, front-end |
| C12 | Wiring | New auto-config in identity; append starter imports; identity gains `:fineract-core`; three starter `@Bean` factories gain the guard parameter | yes (wiring) | See §2.11 | S5/S6 |
| C13 | Coding boundary | `S4-updated-impact-file-list.md` | n/a | Authoritative for S5 | S5/S6 |

### 4.1 Guarded entry points (exact, with anchors)

| # | Method | Guard position | Predicate | Evidence |
|---|---|---|---|---|
| G1 | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit` | after `checkClientOrGroupActive(account)` `:295`, before payment detail `:307` | unconditional for non-null owner | `:281,289,295,307,310,313` |
| G2 | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.withdrawal` | after hoisted assembly/active check, before payment detail (currently `:368`, assembly `:372`) | unconditional for non-null owner | `:354,368,372,377,388,391` |
| G3 | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.forceWithdrawal` | after hoisted assembly/active check, before payment detail (currently `:433`, assembly `:437`) | unconditional for non-null owner | `:419,433,437,442,454,457` |
| G4 | `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepaymentWithChargeRefundChargeType` | after `assembleFrom` `:1145`, before payment detail `:1146` | `REPAYMENT && !isRecoveryRepayment && chargeRefundChargeType == null` | `:1121,1124-1125,1145,1146,1151` |
| G5 | `AccountTransfersWritePlatformServiceImpl.create` | savings-source branches only, before shared payment detail `:120` | source owner only; loan→savings exempt | `:102,112-118,120,132,159,185-204` |

### 4.2 Exempt entry points (origin carrier set/cleared in `finally`)

| # | Method | Anchor | Scope |
|---|---|---|---|
| E1 | `BatchApiServiceImpl.executeRequest` | `:244,254-269` | every `/batch` sub-request (`BatchApiResource.java:88-105`) |
| E2 | `SavingsTransactionImportHandler.importEntity` | `:118,148` | savings deposit/withdrawal import |
| E3 | `LoanRepaymentImportHandler.importEntity` | `:113,132` | loan repayment import |
| E4 | `GLIMBulkRepaymentCommandHandler.processCommand` | `:42` | back-office GLIM bulk repayment |
| E5 | `BulkImportEventListener.onApplicationEvent` | `:51` | listener-driven import (defensive outer scope) |

---

## 5. Cross-Check Conclusion against the S3 Impact Analysis Report

Every S3 module and change point has a response. No S3 impact is dropped; the changed-file contract is preserved and extended in `S4-updated-impact-file-list.md`.

| S3 change point / module | Design response (reuse / extend / new / not reuse) | Confirmed by |
|---|---|---|
| CP-01 `fineract-core` client domain/service (evaluator + projection) | **new** projection + finder + evaluator; **not reuse** entity API / read services (D10) | S3-A evidence; human S4 gate pending |
| CP-02 `fineract-provider` savings deposit | **extend** existing method with guard call | S3-A `:281-313`; human S4 gate pending |
| CP-03 savings withdrawal + force-withdrawal | **extend** both methods; assembly hoist before payment detail | S3-A `:354-391`, `:419-457`; human S4 gate pending |
| CP-04 `fineract-provider` loan repayment | **extend** `makeLoanRepaymentWithChargeRefundChargeType` with D4 predicate | S3-A `:1121-1153`; human S4 gate pending |
| CP-05 `fineract-provider` account transfer | **extend** `create` savings-source branches only; **not** `transferFunds` | S3-A `:100-206,285`; human S4 gate pending |
| CP-06 config + auto-config (`fineract-core`, `custom/abnk`) | **new** properties + **new** independent auto-config; **extend** identity deps and starter imports; **not reuse** `abnk.localization.enabled` | S3-A CP-06; human S4 gate pending |
| CP-07 exception + mapper (`fineract-core`) | **new** exception + dedicated mapper; **not reuse** generic domain-rule mapper | S3-A CP-07; human S4 gate pending |
| CP-08 command-origin carrier (`fineract-core`, bulk import, batch, GLIM) | **new** carrier; **extend** batch/import/GLIM entry points | S3-A CP-08; human S4 gate pending |
| CP-09 gateway error propagation (`abnk-system`) | **extend** `TransferService`, `SavingsController`, `CustomerChannelAdvice`, `FineractClient` | S3-A CP-09; human S4 gate pending |
| `fineract-core` `infrastructure.exception` / `exceptionmapper` | **new** exception + mapper; legacy path untouched | S3-A §5 #4-#5; human S4 gate pending |
| `fineract-provider` starter configuration classes (not in S3 list) | **extend** three `@Bean` factories for constructor ripple (design addition) | §2.11; human S4 gate pending |
| `fineract-core` `SynchronousCommandProcessingService` (not in S3 list) | **extend** one narrow idempotency-release branch (design addition) | §2.8; human S4 gate pending |

### 5.2 Module-level reuse / extend / new / not-reuse decisions

| Module (S3-listed or implied) | Decision | Concrete artefact |
|---|---|---|
| `fineract-core` `portfolio.client.domain` | **new** (projection + finder), **not reuse** entity getters | `ClientIdentifierExpiryView`, `ClientIdentifierRepository` |
| `fineract-core` `portfolio.client.service` | **new** (evaluator + SPI + impls), **not reuse** read services exposing `document_key` | `ClientCredentialExpiryEvaluator`, `CredentialExpiryGuard`, `DefaultCredentialExpiryGuard`, `NoOpCredentialExpiryGuard` |
| `fineract-core` `infrastructure.core.exception` / `exceptionmapper` | **new**; **not reuse** generic domain-rule mapper | `ClientCredentialExpiredException`, `ClientCredentialExpiredExceptionMapper` |
| `fineract-core` `infrastructure.core.config` | **new** properties, **not reuse** `c_configuration` | `CredentialExpiryProperties` |
| `fineract-core` `commands` | **extend** pipeline narrowly (idempotency release) + **new** origin carrier | `SynchronousCommandProcessingService`, `CommandOriginContext` |
| `fineract-core` `batch.service` | **extend** `executeRequest` for exemption | `BatchApiServiceImpl` |
| `fineract-provider` `portfolio.savings.service` | **extend** deposit/withdrawal/force | `SavingsAccountWritePlatformServiceJpaRepositoryImpl` |
| `fineract-provider` `portfolio.loanaccount.service` | **extend** repayment | `LoanWritePlatformServiceJpaRepositoryImpl` |
| `fineract-provider` `portfolio.account.service` | **extend** `create` only; **not reuse/not guard** `transferFunds` | `AccountTransfersWritePlatformServiceImpl` |
| `fineract-provider` `infrastructure.bulkimport` | **extend** import handlers + listener for exemption | `SavingsTransactionImportHandler`, `LoanRepaymentImportHandler`, `BulkImportEventListener` |
| `fineract-provider` starter configuration classes | **extend** `@Bean` factories for constructor ripple | `SavingsConfiguration`, `AccountConfiguration`, `LoanAccountConfiguration` |
| `fineract-loan` `portfolio.loanaccount.handler` | **extend** GLIM handler for exemption | `GLIMBulkRepaymentCommandHandler` |
| `fineract-savings` `portfolio.savings.domain` | **reuse** `SavingsAccount.clientId()` read-only; no change | `SavingsAccount.java:1965` |
| `fineract-loan` `portfolio.loanaccount.domain` | **reuse** `Loan.getClientId()` read-only; no change | `Loan.java:1128` |
| `custom/abnk/localization/starter` | **extend** imports registration only; body/conditional untouched | `AutoConfiguration.imports` |
| `custom/abnk/localization/identity` | **new** auto-config + **extend** empty dependency block | `AbnkCredentialExpiryAutoConfiguration`, `dependencies.gradle` |
| `abnk-system` gateway `transfer` | **extend** credential error propagation only | `TransferService` |
| `abnk-system` gateway `customer` | **extend** FD-funding propagation + shared predicate | `SavingsController`, `CustomerChannelAdvice`, `FineractClient`, `CredentialExpiredException` |

---

## 6. Review Record and Revision Log

### 6.1 Review Record

| Round | Reviewer | Conclusion | Comments | Revised version |
|-------|----------|------------|----------|-----------------|
| 1 | S4 Worker (AI self-review) | pass | Cross-checked all CP-01…CP-09, 8 requirement items, 25 ACs, D1–D18; no contradiction; no S3 impact dropped. Human review/sign-off is owned by the PM and is deliberately not written here. | v1.0 |

### 6.2 Revision Log

| Version | Date | Reviser | Revised content |
|---------|------|---------|-----------------|
| v0.1 | 2026-12-16T12:40Z | S4 Worker (AI draft) | Initial design from S1+S3+D1–D18. |
| v0.2 | 2026-12-16T12:55Z | S4 Worker (self-review) | Added explicit assembly-hoist for withdrawal/force/transfer; added idempotency-key release branch; added three `@Bean` factory ripples; added gateway body pass-through and shared predicate; expanded test mapping to all 25 ACs. |
| v1.0 | 2026-12-16T13:05Z | S4 Worker (contract freeze) | Froze C1–C13 and exact guarded/exempt entry-point anchors. Human sign-off intentionally left blank. |

---

## 7. Test Strategy Outline (executed at S6) — mapped to all 25 ACs

| AC | Test case(s) | Level |
|---|---|---|
| AC-01.1 | expired ACTIVE doc `< businessDate` → BLOCKED | unit (`ClientCredentialExpiryEvaluator`) |
| AC-01.2 | all ACTIVE null/future expiry → ALLOWED | unit |
| AC-01.3 | expiry `== businessDate` → ALLOWED | unit (boundary) |
| AC-01.4 | fixed tenant business date; no repository write; deterministic repeated calls | unit + DB row-count |
| AC-02.1 | deposit blocked, 403+code, zero `m_savings_account_transaction`, balance unchanged | integration |
| AC-02.2 | valid-customer deposit succeeds | integration/regression |
| AC-03.1 | withdrawal + force + FD funding blocked, zero rows, balance unchanged | integration + gateway |
| AC-03.2 | valid-customer withdrawal succeeds | integration/regression |
| AC-04.1 | REPAYMENT blocked, zero `m_loan_transaction`, schedule unchanged | integration |
| AC-04.2 | valid-customer repayment succeeds | integration/regression |
| AC-05.1 | transfer blocked, no debit/credit, both balances unchanged | integration + gateway |
| AC-05.2 | valid-customer transfer succeeds | integration/regression |
| AC-06.1 | all four flows succeed for valid customer | regression |
| AC-06.2 | interest posting succeeds for expired customer | job/integration |
| AC-06.3 | fee/charge posting succeeds | integration |
| AC-06.4 | back-office/COB/system posting not intercepted | integration |
| AC-06.5 | existing savings/lending suites zero new failures | full regression |
| AC-07.1 | `enabled=false` → all four flows allowed, zero identifier lookup | config + query spy |
| AC-07.2 | `enabled=true` (default) → all four blocked | integration |
| AC-07.3 | config-only switch; documented defaults/properties | metadata/startup test |
| AC-07.4 | toggling does not alter unrelated validation/valid-customer behaviour | regression |
| AC-08.1 | 403, top-level `error.msg.client.credential.expired`, generic message on all four flows | MockMvc/IT + gateway IT |
| AC-08.2 | no stack/SQL/path/host/framework internals in body | HTTP assertion |
| AC-08.3 | body and error log contain no `documentKey`/expiry/type/issuer | HTTP + log capture |
| AC-08.4 | all four flows same status class/code/body shape, no balances/rule detail | HTTP contract test |

Additional non-AC checks: query-creation test for the JPQL aliases (D17); import/`/batch`/GLIM exemption and `finally` clear (D6); group/GL null client fail-open (D13); idempotency key release and corrected retry (D15); mapper/exception no-PII unit test.

---

## 8. Design Risks / Open Items (non-blocking, no `D#` reopened)

| # | Item | Mitigation |
|---|---|---|
| R1 | Hoisting assembly above payment detail changes the order of validation vs insert for invalid requests | The moved steps are read-only + active check already executed on the success path; allow-path behaviour is identical; integration tests assert no partial rows and unchanged error outcomes for allowed flows. |
| R2 | `document-types` token syntax must be unambiguous | Frozen as numeric `document_type_id`; non-numeric/≤0 fails startup naming property and value (D7). |
| R3 | Releasing the idempotency key while keeping the audit row | Narrow branch only for `ClientCredentialExpiredException`; key set to `null` (column nullable, `CommandSource.java:123-124`); other exceptions keep current behaviour. |
| R4 | Gateway body pass-through assumes the fineract body is already non-PII | The fineract mapper builds a generic body with no document data; gateway forwards it unchanged and adds nothing. |
| R5 | New constructor collaborators ripple into three starter factories | Listed explicitly in §2.11 and the updated file list; no other manual `new` site exists. |

---

*End of S4-design.md. Review status: AI self-review passed; human S4 sign-off pending and intentionally not recorded by this Worker.*
