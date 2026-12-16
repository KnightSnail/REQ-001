# Fineract / ABNK Impact Analysis Report — REQ-001 (Worker B, without-AOS / pure-AI) — REGEN (clean baseline)

> Regeneration run (new task / clean-baseline story). Analysis is **pure static source search** over the clean `abnk/custom` baseline (`7b896ad631`) worktree; **no `aos` invocation** was made. This does not modify the signed-off `../S3-impact-B.md`.

## Metadata

| Item | Value |
|------|-------|
| Analysis date | 2026-12-16 (regen) |
| Target repos | `fineract` (`/tmp/fineract-clean` @ `7b896ad631`, = `abnk/custom`) + `abnk-system` (`/tmp/abnk-clean` @ `ad5f828`) |
| Project root | `/home/user1/workspace` |
| AOS switch (use-aos) | **off** |
| AOS snapshot | **not used** (pure-AI baseline; no ontology call) |
| Change point | Customer credential-expiry interception across savings deposit / withdrawal (incl. force) / loan repayment / customer account transfer; evaluator + config switch + clean error contract |
| Analysis method | `rg`/`grep` + source reads over clean baseline; no ontology |

> **Mode declaration (`use-aos=off`).** Static text search + manual reads, **not** ontology-verified. It can miss dynamic/reflective callers, interface dispatch, and Spring AOP/runtime wiring. Build/migration/error-serialization claims are `source-only in both modes`. Every call-chain/bypass claim cites an `rg` pattern or `file:line`. No ontology ids are cited anywhere.

---

## 1. Change Scope & Functional Impact Analysis

| Change scope | Affected modules | Grade | Evidence |
|---|---|---|---|
| CP-01 evaluator + read projection + port | `portfolio.client.domain`, `custom/abnk`, `fineract-core` | [code-confirmed] | `ClientIdentifier.java:53-54` (status), `:60` (issuanceDate), `:62-63` (expiry_date); business date `DateUtils.java:238 getBusinessLocalDate`; repo `rg -n "interface ClientIdentifierRepository"` |
| CP-02 savings deposit guard | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit` | [code-confirmed] | `:281 deposit(...)`; entry `DepositSavingsAccountCommandHandler.java:40` |
| CP-03 savings withdrawal + force | `.withdrawal`, `.forceWithdrawal` | [code-confirmed] | `:354 withdrawal`, `:419 forceWithdrawal`; entries `WithdrawSavingsAccountCommandHandler.java:40`, `ForceWithdrawalSavingsAccountCommandHandler.java:40` |
| CP-04 loan repayment guard | `LoanWritePlatformServiceJpaRepositoryImpl` | [code-confirmed] | `:982 makeLoanRepayment` → `:985`; `:1121 makeLoanRepaymentWithChargeRefundChargeType` |
| CP-05 customer account-transfer guard | `AccountTransfersWritePlatformServiceImpl.create` | [code-confirmed] | `:102 create(JsonCommand)`; shared writer `:285 transferFunds` |
| CP-06 preserve non-customer/system postings | interest/charge/COB/back-office | [code-confirmed] | `rg -n "transferFunds\("` → 36 refs in ~10 files incl. tasklets/FD closure |
| CP-07 config switch | `custom/abnk` properties | [code-confirmed] | precedent `AbnkLocalizationAutoConfiguration.java:27 @ConditionalOnProperty("abnk.localization.enabled")` |
| CP-08 clean error contract | dedicated exception + mapper | [code-confirmed] | generic `PlatformDomainRuleExceptionMapper.java:44` handles `AbstractPlatformDomainRuleException`; envelope `ApiGlobalErrorResponse.java:74,:85`; gateway `CustomerChannelAdvice.java:16 @ExceptionHandler(IllegalStateException)` |

---

## 2. Data-Line Adjustment Impact Analysis

### 2.1 DB dark lines

| Affected table | Column/PK change | Mapper | Entity | Grade | Evidence |
|---|---|---|---|---|---|
| `m_client_identifier` | **none** (read only `status`,`expiry_date`,`issuance_date`) | n/a (JPA) | `ClientIdentifier` | [code-confirmed] | `ClientIdentifier.java:53-54,62-63`; `rg -n "@Table" ClientIdentifier.java` |

Read path must be projection-only (D10); no entity widening, no `document_key`. No schema change to `m_savings_transaction` / `m_loan_transaction` / `m_account_transfer_transaction`.

### 2.2 Data sync impact — None.
### 2.3 Data migration impact — None (read-only projection; no backfill).

---

## 3. Interface Impact Analysis

| Interface | Function | Type | Systems | Impact | Evidence |
|---|---|---|---|---|---|
| savings txns API | deposit / withdrawal / force-withdrawal | modify | none | 403+`CREDENTIAL_EXPIRED` for expired customer | `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java:281/:354/:419` |
| loans API | repayment | modify | none | blocked per D4 predicate | `LoanWritePlatformServiceJpaRepositoryImpl.java:982/:1121` |
| transfers API | customer transfer create | modify | none | blocked (source owner); no leg posts | `AccountTransfersWritePlatformServiceImpl.java:102` |
| gateway transfer | `POST /transfer` | modify (pass-through) | fineract | 403 propagated | `TransferController.java:28(:49)`, `TransferService.java:43(:70)` |
| gateway savings | `openFixedDeposit` | modify (pass-through) | fineract | 403 propagated | `SavingsController.java:27(:49)` |
| gateway identity | `deriveStatus` | reference | — | expiry-vs-business-date precedent | `IdentityController.java:89(:60)` |

---

## 4. Call-Chain Evidence Table (static `rg`)

| Direction | Object | Description | Grade | Evidence (`rg`) |
|---|---|---|---|---|
| Upstream | `DepositSavingsAccountCommandHandler.processCommand` | deposit entry | [code-confirmed] | `rg -n "\.deposit\(" …/savings/handler` → `DepositSavingsAccountCommandHandler.java:40` |
| Upstream | `WithdrawSavingsAccountCommandHandler.processCommand` | withdrawal entry | [code-confirmed] | `:40` |
| Upstream | `ForceWithdrawalSavingsAccountCommandHandler.processCommand` | force entry | [code-confirmed] | `:40` |
| Upstream | `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment` | repayment chain | [code-confirmed] | `:982,:985` |
| Upstream | `LoanChargeWritePlatformServiceImpl.loanChargeRefund` | charge refund (exempt) | [code-confirmed] | `LoanChargeWritePlatformServiceImpl.java:311,:338` |
| Upstream | `AccountTransfersWritePlatformServiceImpl.create` | transfer entry (command handler) | [code-confirmed] | `:102`; `rg -n "AccountTransfersWritePlatformService\b" …/account/handler` |
| Upstream | **36 static refs to `transferFunds(`** across ~10 files (tasklets, FD closure, disbursal, guarantor, charge, savings deposit-account service) | shared writer — mostly system | [code-confirmed] | `rg -n "\btransferFunds\s*\(" -g '*.java'` (36) |
| Note | FD/RD withdrawal uses a **different** service (`DepositAccountWritePlatformServiceJpaRepositoryImpl.withdrawal`) | not the guarded savings `withdrawal` | [code-confirmed] | `WithdrawalFixedDepositAccountCommandHandler.java:41` |

> Static search **sees the references but cannot attribute dynamic/reflective/interface-dispatched callers** — completeness of the `transferFunds` caller set is a known precision gap in `use-aos=off`.

---

## 5. Changed-File Impact List

| File | Change | Reason | Evidence |
|---|---|---|---|
| `ClientIdentifierRepository` | modify | read-only projection (D10) | `rg` interface |
| new evaluator port + `custom/abnk` impl | new | SPI (D9) | `custom/abnk` module |
| `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | modify | guards before write | `:281,:354,:419` |
| `LoanWritePlatformServiceJpaRepositoryImpl.java` | modify | repayment guard | `:1121` |
| `AccountTransfersWritePlatformServiceImpl.java` | modify | guard on `create` (source owner) | `:102` |
| new `CredentialExpiredException` + mapper | new | top-level code (D8) | `PlatformDomainRuleExceptionMapper.java:44` |
| `AbnkLocalizationAutoConfiguration.java` | modify | `@ConditionalOnProperty` (D7) | `:27` |
| gateway `TransferService` / `SavingsController` | modify | propagate 403 | `:70`/`:49` |

---

## 6. Open-Item List

| # | Open item | Evidence | Question |
|---|---|---|---|
| 1 | Completeness of `transferFunds` caller set (static search may miss dynamic callers) | `rg` 36 refs / ~10 files | confirm no dynamic path reaches a guarded method |
| 2 | SPI module edge for the port | `dependencies.gradle` (no `project(...)` match) | confirm port module reachable from provider (D9) |
| 3 | Exact legacy error constant for non-credential exceptions | `PlatformDomainRuleExceptionMapper.java:44` | confirm legacy path unchanged (D8) |

---

## 7. Recommended Verification List

| # | Verification point | Related | Case |
|---|---|---|---|
| V1 | expired blocks / equals-date allows / null allows / deterministic | AC-01.x | unit |
| V2 | deposit blocked, no row, balance unchanged | AC-02.1 | integration |
| V3 | withdrawal + force blocked | AC-03.1 | integration |
| V4 | repayment blocked; recovery/refund exempt | AC-04.1, D4 | integration |
| V5 | transfer blocked, both legs unposted | AC-05.1 | integration |
| V6 | interest/charge/COB/back-office unaffected | AC-06.2-4 | integration |
| V7 | feature-off zero-lookup bypass | AC-07.1, D12 | config test |
| V8 | top-level `CREDENTIAL_EXPIRED`, no leak, 403 not 5xx | AC-08.x | controller test |
| V9 | group/GL/unknown fail-open | D13 | integration |
| V10 | import/batch exempt carrier cleared in finally | D6 | import-vs-API |
| V11 | existing savings/loan suites pass | AC-06.5 | regression |

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | Worker B (pure-AI, regen, clean baseline) | Static-only B report at `7b896ad631` / `ad5f828`; no AOS. Awaiting developer review. |

---

## Appendix · Coverage vs CK-01…CK-16 (mode-agnostic skeleton, use-aos=off)

CK-01 PASS (date source `DateUtils:238`, boundary logic) · CK-02 PASS (projection `ClientIdentifier:53-63`) · CK-03 PARTIAL (build edge not confirmed) · CK-04 PASS (guards before write) · CK-05 PASS (config keys, D7) · CK-06 PASS (`AbnkLocalizationAutoConfiguration:27`) · CK-07 PARTIAL (bulk/import via rg only) · CK-08 PASS (dedicated mapper needed, D8) · CK-09 N/A (no new externalized behavior beyond CP-07) · CK-10 PASS (existing write tests identified) · CK-11 PASS (`build.gradle:199/:225/:125`) · CK-12 PARTIAL (group/GL via null checks) · CK-13 N/A (no replica change) · CK-14 PARTIAL (idempotency pipeline read) · CK-15 PARTIAL (exclusions via rg) · CK-16 **PARTIAL — 36 static refs to `transferFunds`, dynamic callers not attestable without a call graph**

## Appendix · False-block risk table (static, `rg`-based)

| Caller (file) | Entry | Reaches guard? | Blocked/exempt | Evidence |
|---|---|---|---|---|
| `DepositSavingsAccountCommandHandler.java:40` | HTTP command | yes | **blocked** | `rg ".deposit("` |
| GSIM deposit alias (grep `gsimDeposit`) | bulk alias | likely yes | **exempt (intent D6)** | static only |
| `WithdrawSavingsAccountCommandHandler.java:40` | HTTP command | yes | **blocked** | `rg ".withdrawal("` |
| `ForceWithdrawalSavingsAccountCommandHandler.java:40` | HTTP command | yes | **blocked (D2)** | `rg ".forceWithdrawal("` |
| `WithdrawalFixedDepositAccountCommandHandler.java:41` | FD command | no (different service method) | **not reached** | `:41` |
| `makeLoanRepayment` (`:982/:985`) | service | yes | **blocked (D4)** | `rg` |
| `LoanChargeWritePlatformServiceImpl.loanChargeRefund` (`:311,:338`) | service refund | yes | **exempt (D4)** | `:338` |
| `ExecuteStandingInstructionsTasklet`, `TransferFeeChargeForLoansTasklet`, `GuarantorDomainServiceImpl`, `LoanWritePlatformServiceJpaRepositoryImpl` (disburse/bulk), `DepositAccountDomainServiceJpa` (FD closure) | COB/system/batch | `transferFunds` only | **exempt** | `rg "\btransferFunds\s*\("` (36 refs) |

> Guard is on `create`/`deposit`/`withdrawal`/`forceWithdrawal`/`makeLoanRepayment`, so `transferFunds` system callers are bypassed. **Residual risk:** because the caller set is grep-derived, an interface-dispatched or reflective caller to the *guarded* methods could be missed (the ontology in Group A closes this).
