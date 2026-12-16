# S4 Updated Impact File List — REQ-001 (S5 coding boundary)

> Source: S3 Group A authoritative changed-file list (`S3-impact-A.md` §5) **merged with** the S4 design additions (`S4-design.md` §3.x.5 and §2.11).
> This merged list is the complete coding boundary for S5 redline 1. Deleted files: **none**.
> Paths are relative to `/home/user1/workspace`. `NEW` = does not exist at baseline `fineract@7b896ad631` / `abnk-system@ad5f828`; `MOD` = existing file edited.

## 1. Summary

| Category | Count |
|---|---|
| Production files carried/refined from S3 | 20 |
| Production design additions (new wiring/idempotency/gateway helpers) | 11 |
| **Production coding boundary total** | **31** |
| Test files (S5 writes / S6 executes) | 13 |
| Deleted files | 0 |

## 2. Production files carried / refined from S3

| # | File | Type | CP | Reason | Design ref |
|---|---|---|---|---|---|
| 1 | `fineract/fineract-core/src/main/java/org/apache/fineract/portfolio/client/domain/ClientIdentifierExpiryView.java` | NEW | CP-01 | Read-only projection `identifierId, documentTypeId, expiryDate, status`; no `document_key` (D10) | §2.3, C5 |
| 2 | `fineract/fineract-core/src/main/java/org/apache/fineract/portfolio/client/domain/ClientIdentifierRepository.java` | MOD | CP-01 | Add projection finder with aliases `identifierId` etc. (D10/D17) | §2.3, C6 |
| 3 | `fineract/fineract-core/src/main/java/org/apache/fineract/portfolio/client/service/ClientCredentialExpiryEvaluator.java` | NEW | CP-01 | Deterministic predicate, business date, grace, document-type filter (D1) | §3.1 |
| 4 | `fineract/fineract-core/src/main/java/org/apache/fineract/infrastructure/core/exception/ClientCredentialExpiredException.java` | NEW | CP-07 | Dedicated exception, no PII args (D8) | §2.7, C1 |
| 5 | `fineract/fineract-core/src/main/java/org/apache/fineract/infrastructure/core/exceptionmapper/ClientCredentialExpiredExceptionMapper.java` | NEW | CP-07 | Top-level code + 403 (D8) | §2.7, C2/C3 |
| 6 | `fineract/fineract-core/src/main/java/org/apache/fineract/infrastructure/core/config/CredentialExpiryProperties.java` | NEW | CP-06 | `@ConfigurationProperties` keys/defaults/validation (D7) | §2.6, C4 |
| 7 | `fineract/fineract-core/src/main/java/org/apache/fineract/portfolio/client/service/CredentialExpiryGuard.java` | NEW | CP-01/CP-06 | Guard SPI visible to provider (D9) | §2.4, C7 |
| 8 | `fineract/fineract-core/src/main/java/org/apache/fineract/commands/context/CommandOriginContext.java` | NEW | CP-08 | Thread-local origin carrier with `finally` clear (D6) | §2.5, C8 |
| 9 | `fineract/fineract-provider/src/main/java/org/apache/fineract/portfolio/savings/service/SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | MOD | CP-02/CP-03 | Guard in `deposit` `:295→:307`; assembly hoist + guard in `withdrawal` `:368`/`forceWithdrawal` `:433` (D2/D11/D13) | §3.2, §3.3, G1–G3 |
| 10 | `fineract/fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java` | MOD | CP-04 | D4 conditional guard between `:1145`/`:1146` | §3.4, G4 |
| 11 | `fineract/fineract-provider/src/main/java/org/apache/fineract/portfolio/account/service/AccountTransfersWritePlatformServiceImpl.java` | MOD | CP-05 | Guard savings-source branches before `:120`; loan→savings and `transferFunds` untouched (D5) | §3.5, G5 |
| 12 | `fineract/fineract-core/src/main/java/org/apache/fineract/batch/service/BatchApiServiceImpl.java` | MOD | CP-08 | Set/clear `EXEMPT` in `executeRequest` `:244,254-269` | §3.6, E1 |
| 13 | `fineract/fineract-provider/src/main/java/org/apache/fineract/infrastructure/bulkimport/importhandler/savings/SavingsTransactionImportHandler.java` | MOD | CP-08 | Exempt import at `importEntity` `:118` (dispatch `:148`) | §3.6, E2 |
| 14 | `fineract/fineract-provider/src/main/java/org/apache/fineract/infrastructure/bulkimport/importhandler/loanrepayment/LoanRepaymentImportHandler.java` | MOD | CP-08 | Exempt import at `importEntity` `:113` (dispatch `:132`) | §3.6, E3 |
| 15 | `fineract/fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/handler/GLIMBulkRepaymentCommandHandler.java` | MOD | CP-08 | Exempt GLIM bulk repayment in `processCommand` `:42` | §3.6, E4 |
| 16 | `fineract/fineract-provider/src/main/java/org/apache/fineract/infrastructure/bulkimport/service/BulkImportEventListener.java` | MOD | CP-08 | Defensive outer exemption in `onApplicationEvent` `:51` | §3.6, E5 |
| 17 | `fineract/custom/abnk/localization/identity/dependencies.gradle` | MOD | CP-06 | Add `implementation(project(':fineract-core'))` (currently empty `:20-21`) | §2.1, C12 |
| 18 | `fineract/custom/abnk/localization/starter/src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` | MOD | CP-06 | Register the independent credential-expiry auto-config | §2.11, C12 |
| 19 | `abnk-system/channels/gateway/src/main/java/ai/amazingbank/gateway/transfer/TransferService.java` | MOD | CP-09 | Propagate 403 + credential body for the debit leg; no deposit/reversal | §2.9, C11 |
| 20 | `abnk-system/channels/gateway/src/main/java/ai/amazingbank/gateway/customer/SavingsController.java` | MOD | CP-09 | FD-funding withdrawal throws dedicated gateway exception on credential block | §2.9, C11 |

## 3. Design Additions (expand the boundary; all are S4 decisions)

| # | File | Type | CP | Reason | Design ref |
|---|---|---|---|---|---|
| 21 | `fineract/fineract-core/src/main/java/org/apache/fineract/portfolio/client/service/DefaultCredentialExpiryGuard.java` | NEW | CP-01 | Concrete guard used when `enabled=true`; calls evaluator and throws | §2.4, §3.1, C7 |
| 22 | `fineract/fineract-core/src/main/java/org/apache/fineract/portfolio/client/service/NoOpCredentialExpiryGuard.java` | NEW | CP-06 | `enabled=false` = zero identifier lookup (D12) | §2.6, §3.7 |
| 23 | `fineract/custom/abnk/localization/identity/src/main/java/com/abnk/fineract/localization/identity/config/AbnkCredentialExpiryAutoConfiguration.java` | NEW | CP-06 | Independent `@AutoConfiguration` + `@EnableConfigurationProperties`; no `abnk.localization.enabled` dependency (D7) | §2.11, §3.7 |
| 24 | `fineract/custom/abnk/localization/identity/src/main/resources/META-INF/additional-spring-configuration-metadata.json` | NEW | CP-06 | Documents property names/defaults for AC-07.3 | §2.6, C4 |
| 25 | `abnk-system/channels/gateway/src/main/java/ai/amazingbank/gateway/customer/CredentialExpiredException.java` | NEW | CP-09 | Carries the downstream credential body to the advice without stack/PII changes | §2.9 |
| 26 | `abnk-system/channels/gateway/src/main/java/ai/amazingbank/gateway/customer/CustomerChannelAdvice.java` | MOD | CP-09 | Add one `CredentialExpiredException` handler returning 403 + same body; keep `IllegalStateException`→502 | §2.9, C11 |
| 27 | `abnk-system/channels/gateway/src/main/java/ai/amazingbank/gateway/customer/FineractClient.java` | MOD | CP-09 | Add `FineractResponse.isCredentialExpired()` shared predicate keyed on the top-level code | §2.9, C11 |
| 28 | `fineract/fineract-core/src/main/java/org/apache/fineract/commands/service/SynchronousCommandProcessingService.java` | MOD | CP-01/CP-08 | Narrow branch in `persistFinalErrorResult` `:205-222` to release the idempotency key on a credential rejection (D15) | §2.8 |
| 29 | `fineract/fineract-provider/src/main/java/org/apache/fineract/portfolio/savings/starter/SavingsConfiguration.java` | MOD | CP-02/CP-03 | `@Bean` factory `:384` gains guard parameter + constructor arg | §2.11 |
| 30 | `fineract/fineract-provider/src/main/java/org/apache/fineract/portfolio/account/starter/AccountConfiguration.java` | MOD | CP-05 | `@Bean` factory `:89` gains guard parameter + constructor arg | §2.11 |
| 31 | `fineract/fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/starter/LoanAccountConfiguration.java` | MOD | CP-04 | `@Bean` factory `:419` gains guard parameter + constructor arg | §2.11 |

## 4. Test files (written in S5, executed at S6)

| # | File | Type | Covers |
|---|---|---|---|
| T1 | `fineract/fineract-core/src/test/java/org/apache/fineract/portfolio/client/service/ClientCredentialExpiryEvaluatorTest.java` | NEW | AC-01.1–01.4; D1/D13 |
| T2 | `fineract/fineract-core/src/test/java/org/apache/fineract/portfolio/client/domain/ClientIdentifierRepositoryQueryTest.java` | NEW | D17 query creation + alias `identifierId` |
| T3 | `fineract/fineract-core/src/test/java/org/apache/fineract/infrastructure/core/exceptionmapper/ClientCredentialExpiredExceptionMapperTest.java` | NEW | AC-08.1–08.4; top-level code; no PII |
| T4 | `fineract/fineract-core/src/test/java/org/apache/fineract/infrastructure/core/config/CredentialExpiryPropertiesValidationTest.java` | NEW | AC-07.3; startup failure on invalid values |
| T5 | `fineract/fineract-provider/src/test/java/org/apache/fineract/portfolio/savings/service/SavingsAccountCredentialExpiryGuardTest.java` | NEW | AC-02/03 blocked + zero rows |
| T6 | `fineract/fineract-provider/src/test/java/org/apache/fineract/portfolio/loanaccount/service/LoanRepaymentCredentialExpiryGuardTest.java` | NEW | AC-04; D4 variants |
| T7 | `fineract/fineract-provider/src/test/java/org/apache/fineract/portfolio/account/service/AccountTransferCredentialExpiryGuardTest.java` | NEW | AC-05; D5 branches |
| T8 | `fineract/fineract-provider/src/test/java/org/apache/fineract/infrastructure/bulkimport/CredentialExpiryExemptionTest.java` | NEW | AC-06; D6 import/batch/GLIM + `finally` clear |
| T9 | `fineract/fineract-provider/src/test/java/org/apache/fineract/portfolio/client/service/CredentialExpiryFailOpenTest.java` | NEW | D13 group/GL/unknown client |
| T10 | `fineract/fineract-provider/src/test/java/org/apache/fineract/commands/service/CredentialExpiryIdempotencyTest.java` | NEW | AC-02–05, D15 retry with same key |
| T11 | `fineract/integration-tests/src/test/java/org/apache/fineract/integrationtests/CredentialExpiryFeatureOffTest.java` | NEW | AC-07.1/07.4; zero lookup |
| T12 | `abnk-system/channels/gateway/src/test/java/ai/amazingbank/gateway/transfer/TransferControllerTest.java` | MOD | Gateway 403 credential pass-through; existing 400/502/403 cases unchanged |
| T13 | `abnk-system/channels/gateway/src/test/java/ai/amazingbank/gateway/customer/CredentialExpiryGatewayTest.java` | NEW | AC-03.1/08.1/08.4 FD-funding 403 (not 502) |

## 5. Explicitly excluded from the coding boundary

| Excluded | Reason |
|---|---|
| `fineract/fineract-core/.../portfolio/client/domain/ClientIdentifier.java` | DO-NOT-TOUCH (D10). |
| `fineract/fineract-core/.../exceptionmapper/PlatformDomainRuleExceptionMapper.java`, `ApiGlobalErrorResponse.domainRuleViolation` | DO-NOT-TOUCH (D8 legacy path). |
| Liquibase changelog / `c_configuration` seeds / DDL | D7/D10: no schema or seed change. |
| `AccountTransfersWritePlatformServiceImpl.transferFunds` and its 15 callers | DO-NOT-TOUCH (D3/D5). |
| `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanBulkRepayment` (`:1171→:1217`) | Does not reach the guard (S3); must not be modified to add one. |
| Interop / non-customer channels | D14 explicit non-impact. |
| `AbnkLocalizationAutoConfiguration` body / `abnk.localization.enabled` | Independent gating required (D7). |
