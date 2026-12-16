# Redline Check Record — REQ-001 (S5 Controlled Coding)

> Coding boundary: S3 changed-file impact list + S4 design additions (merged complete list).
> Merged list location: `.asdm/workspace/REQ-001/S4-updated-impact-file-list.md`
> Dev branches: `fineract` → `feature-user1-REQ-001` (HEAD `41d8938f7b01`, off `abnk/custom@7b896ad631`); `abnk-system` → `feature-user1-REQ-001` (HEAD `ac09ccee66c5`, off `main@ad5f828`).
> Commit convention: one commit per redline record entry (file change → one commit sha). Worktrees clean at gate time.

## 1. Change Log (one entry per change)

| Time (UTC) | File | Change type | In list | Design basis (S4 section) | Redline triggered | Commit |
|---|---|---|---|---|---|---|
| 2026-12-16 13:04 | `fineract/fineract-core/.../portfolio/client/domain/ClientIdentifierExpiryView.java` | new | yes (#1) | §2.3, C5 | none | `138107d2b86b` |
| 2026-12-16 13:04 | `fineract/fineract-core/.../portfolio/client/service/ClientCredentialExpiryEvaluator.java` | new | yes (#3) | §3.1, D1 | none | `fe96d637305d` |
| 2026-12-16 13:04 | `fineract/fineract-core/.../infrastructure/core/exception/ClientCredentialExpiredException.java` | new | yes (#4) | §2.7, C1 | none | `015930dd8b1a` |
| 2026-12-16 13:04 | `fineract/fineract-core/.../exceptionmapper/ClientCredentialExpiredExceptionMapper.java` | new | yes (#5) | §2.7, C2/C3 | none | `747b04398a78` |
| 2026-12-16 13:04 | `fineract/fineract-core/.../infrastructure/core/config/CredentialExpiryProperties.java` | new | yes (#6) | §2.6, C4 | none | `3e15307d9e2e` |
| 2026-12-16 13:04 | `fineract/fineract-core/.../portfolio/client/service/CredentialExpiryGuard.java` | new | yes (#7) | §2.4, C7 | none | `c2a73fabeaea` |
| 2026-12-16 13:04 | `fineract/fineract-core/.../portfolio/client/service/DefaultCredentialExpiryGuard.java` | new | yes (#21) | §3.1, C7 | none | `f5dfcd77364d` |
| 2026-12-16 13:04 | `fineract/fineract-core/.../portfolio/client/service/NoOpCredentialExpiryGuard.java` | new | yes (#22) | §3.7, D12 | none | `10be0b65f517` |
| 2026-12-16 13:04 | `fineract/fineract-core/.../commands/context/CommandOriginContext.java` | new | yes (#8) | §2.5, C8 | none | `b71c53104303` |
| 2026-12-16 13:04 | `fineract/fineract-core/.../portfolio/client/domain/ClientIdentifierRepository.java` | modify | yes (#2) | §2.3, C6/D17 | none | `f04f82507001` |
| 2026-12-16 13:04 | `fineract/fineract-core/.../commands/service/SynchronousCommandProcessingService.java` | modify | yes (#28) | §2.8, D15 | none | `cff1afd569b0` |
| 2026-12-16 13:04 | `fineract/fineract-core/.../batch/service/BatchApiServiceImpl.java` | modify | yes (#12) | §3.6, E1 | none | `927061ed35ce` |
| 2026-12-16 13:04 | `fineract/fineract-provider/.../portfolio/savings/service/SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` | modify | yes (#9) | §3.2/§3.3, G1–G3 | none | `43e8920f03fb` |
| 2026-12-16 13:04 | `fineract/fineract-provider/.../portfolio/loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java` | modify | yes (#10) | §3.4, G4 | none | `ca6476c4273a` |
| 2026-12-16 13:04 | `fineract/fineract-provider/.../portfolio/account/service/AccountTransfersWritePlatformServiceImpl.java` | modify | yes (#11) | §3.5, G5 | none | `242c0f27f94f` |
| 2026-12-16 13:04 | `fineract/fineract-provider/.../bulkimport/importhandler/savings/SavingsTransactionImportHandler.java` | modify | yes (#13) | §3.6, E2 | none | `302014d9186b` |
| 2026-12-16 13:04 | `fineract/fineract-provider/.../bulkimport/importhandler/loanrepayment/LoanRepaymentImportHandler.java` | modify | yes (#14) | §3.6, E3 | none | `b6ea95f91f8c` |
| 2026-12-16 13:04 | `fineract/fineract-provider/.../bulkimport/service/BulkImportEventListener.java` | modify | yes (#16) | §3.6, E5 | none | `f43f80393cbc` |
| 2026-12-16 13:04 | `fineract/fineract-loan/.../loanaccount/handler/GLIMBulkRepaymentCommandHandler.java` | modify | yes (#15) | §3.6, E4 | none | `6328668664a2` |
| 2026-12-16 13:04 | `fineract/fineract-provider/.../savings/starter/SavingsConfiguration.java` | modify | yes (#29) | §2.11, C12 | none | `4e2eb2ba0b08` |
| 2026-12-16 13:04 | `fineract/fineract-provider/.../account/starter/AccountConfiguration.java` | modify | yes (#30) | §2.11, C12 | none | `fcada9633519` |
| 2026-12-16 13:04 | `fineract/fineract-provider/.../loanaccount/starter/LoanAccountConfiguration.java` | modify | yes (#31) | §2.11, C12 | none | `321cc707de7a` |
| 2026-12-16 13:04 | `fineract/custom/abnk/localization/identity/dependencies.gradle` | modify | yes (#17) | §2.1, C12 | redline 3 (cleared R-001) | `c7b1b0c3bb20` |
| 2026-12-16 13:04 | `fineract/custom/abnk/localization/identity/.../config/AbnkCredentialExpiryAutoConfiguration.java` | new | yes (#23) | §2.11, C12 | none | `63ccd651fe62` |
| 2026-12-16 13:04 | `fineract/custom/abnk/localization/identity/.../additional-spring-configuration-metadata.json` | new | yes (#24) | §2.6, C4 | none | `ae31ddf50100` |
| 2026-12-16 13:04 | `fineract/custom/abnk/localization/starter/.../AutoConfiguration.imports` | modify | yes (#18) | §2.11, C12 | none | `2ad0b8a6a3c1` |
| 2026-12-16 13:04 | `fineract/fineract-core/src/test/.../ClientCredentialExpiryEvaluatorTest.java` | new | yes (T1) | §7, AC-01 | none | `cd62ad61a065` |
| 2026-12-16 13:04 | `fineract/fineract-core/src/test/.../ClientIdentifierRepositoryQueryTest.java` | new | yes (T2) | §7, D17 | none | `906b3e07ac29` |
| 2026-12-16 13:04 | `fineract/fineract-core/src/test/.../ClientCredentialExpiredExceptionMapperTest.java` | new | yes (T3) | §7, AC-08 | none | `ab3bb8af4cfc` |
| 2026-12-16 13:04 | `fineract/fineract-core/src/test/.../CredentialExpiryPropertiesValidationTest.java` | new | yes (T4) | §7, AC-07 | none | `274055a017d8` |
| 2026-12-16 13:04 | `fineract/fineract-provider/src/test/.../SavingsAccountCredentialExpiryGuardTest.java` | new | yes (T5) | §7, AC-02/03 | none | `8f0d54e387cc` |
| 2026-12-16 13:04 | `fineract/fineract-provider/src/test/.../LoanRepaymentCredentialExpiryGuardTest.java` | new | yes (T6) | §7, AC-04/D4 | none | `3f10de548625` |
| 2026-12-16 13:04 | `fineract/fineract-provider/src/test/.../AccountTransferCredentialExpiryGuardTest.java` | new | yes (T7) | §7, AC-05/D5 | none | `a24081932d79` |
| 2026-12-16 13:04 | `fineract/fineract-provider/src/test/.../CredentialExpiryExemptionTest.java` | new | yes (T8) | §7, AC-06/D6 | none | `7d5d63ee58fb` |
| 2026-12-16 13:04 | `fineract/fineract-provider/src/test/.../CredentialExpiryFailOpenTest.java` | new | yes (T9) | §7, D13 | none | `9f5a917a6423` |
| 2026-12-16 13:04 | `fineract/fineract-provider/src/test/.../CredentialExpiryIdempotencyTest.java` | new | yes (T10) | §7, D15 | none | `387be1301f7d` |
| 2026-12-16 13:04 | `fineract/integration-tests/src/test/.../CredentialExpiryFeatureOffTest.java` | new | yes (T11) | §7, AC-07 | none | `5a13b4ca3790` |
| 2026-12-16 13:04 | `abnk-system/channels/gateway/.../customer/FineractClient.java` | modify | yes (#27) | §2.9, C11 | none | `4979e1e63fb1` |
| 2026-12-16 13:04 | `abnk-system/channels/gateway/.../transfer/TransferService.java` | modify | yes (#19) | §2.9, C11 | none | `8cf7750fed20` |
| 2026-12-16 13:04 | `abnk-system/channels/gateway/.../customer/CredentialExpiredException.java` | new | yes (#25) | §2.9, C11 | none | `d91cdb900e8f` |
| 2026-12-16 13:04 | `abnk-system/channels/gateway/.../customer/SavingsController.java` | modify | yes (#20) | §2.9, C11 | none | `2e61cd2157f2` |
| 2026-12-16 13:04 | `abnk-system/channels/gateway/.../customer/CustomerChannelAdvice.java` | modify | yes (#26) | §2.9, C11 | none | `9eb3a031cf06` |
| 2026-12-16 13:04 | `abnk-system/channels/gateway/src/test/.../transfer/TransferControllerTest.java` | modify | yes (T12) | §7, AC-08 | none | `96e133aaaf52` |
| 2026-12-16 13:04 | `abnk-system/channels/gateway/src/test/.../customer/CredentialExpiryGatewayTest.java` | new | yes (T13) | §7, AC-03/08 | none | `ac09ccee66c5` |

Changes: 31 production files (20 carried + 11 additions) and 13 test files, exactly matching `S4-updated-impact-file-list.md`; no deletions; no out-of-boundary file touched.

## 1b. S5 Rework Change Log (S6 conditional-gate reflow, rework_count = 1)

> Basis: `S6-regression-report.md` §5 gaps and §8 (conditional gate, no waiver): AC-06.2 and AC-06.3 had no test, AC-05.1 had no direct service-level test, and AC-01.4 lacked an explicit determinism/no-side-effect assertion. These are **test-only additions**; no production code was changed, no existing test was modified or weakened, and the already-passing T2 query test was not touched.

| Time (UTC) | File | Change type | In list | Design basis (S4/S6 section) | Redline triggered | Commit |
|---|---|---|---|---|---|---|
| 2026-12-16 13:22 | `fineract/fineract-core/src/test/.../portfolio/client/service/CredentialExpiryDeterminismTest.java` | new (test) | yes (rework test addition; production boundary unchanged) | S4 §7 / AC-01.4; S6 §5 gap 4 | none | `e9a86e1653c0` |
| 2026-12-16 13:22 | `fineract/fineract-provider/src/test/.../portfolio/savings/service/SavingsInterestPostingCredentialExpiryTest.java` | new (test) | yes (rework test addition; production boundary unchanged) | S4 §7 / AC-06.2; S6 §5 gap 1 | none | `e66b73efaa6f` |
| 2026-12-16 13:22 | `fineract/fineract-provider/src/test/.../portfolio/savings/service/SavingsChargePostingCredentialExpiryTest.java` | new (test) | yes (rework test addition; production boundary unchanged) | S4 §7 / AC-06.3; S6 §5 gap 2 | none | `08eda5271fb5` |
| 2026-12-16 13:22 | `fineract/fineract-provider/src/test/.../portfolio/account/service/AccountTransferCreateCredentialExpiryTest.java` | new (test) | yes (rework test addition; production boundary unchanged) | S4 §7 / AC-05.1; S6 §5 gap 3 | none | `6ce9da727f5a` |

Rework additions: 4 new test files (6 test methods), 0 production files, 0 existing tests modified. No product defect was exposed.

## 1c. S5 Rework #2 Change Log (S7 production-defect fix, rework_count = 2)

> Basis: S7 production smoke on the real PostgreSQL schema (deploy r7 rolled back; production healthy). A blocked savings deposit for an expired customer returned HTTP 500 instead of 403 because the D15 branch wrote `NULL` into `m_portfolio_command_source.idempotency_key`, a **NOT NULL** unique-constrained column. Root cause confirmed and refined as decision **D20** (`clarifications.md`). Minimal fix: stop writing NULL; keep the original non-null key. No schema/Liquibase change.

| Time (UTC) | File | Change type | In list | Design basis (S4/D20) | Redline triggered | Commit |
|---|---|---|---|---|---|---|
| 2026-12-16 13:59 | `fineract/fineract-core/src/main/java/org/apache/fineract/commands/service/SynchronousCommandProcessingService.java` | modify | yes (#28) | §2.8 / D15→D20 (audit row keeps non-null key) | redline 3 (cleared R-002) | `b42a4e1f615f` |
| 2026-12-16 13:59 | `fineract/fineract-provider/src/test/java/org/apache/fineract/commands/service/CredentialExpiryAuditKeyRetentionTest.java` | new (test) | yes (rework test addition; D19-style test-only) | §2.8 / D20; constraint-aware regression | none | `41d8938f7b01` |

Exact production change: removed the `if (mappable instanceof ClientCredentialExpiredException) { commandSource.setIdempotencyKey(null); }` block (and its now-unused import) in `persistFinalErrorResult`; the audit row now persists with its original non-null key. The two new tests assert (1) the real finalize path retains the original key (`blockedPathPersistsAuditRowWithOriginalNonNullIdempotencyKey`) and (2) a caller with no `Idempotency-Key` header still has a generated non-null UUID key (`callerWithoutIdempotencyHeaderStillStoresAGeneratedNonNullKey`).

Idempotency-key setter audit (requirement 2): the only production write of `NULL` was `SynchronousCommandProcessingService:225` (removed). `CommandSource.fullEntryFrom` receives the resolver key (always non-null: header → attribute → generated UUID). `PortfolioCommandSourceWritePlatformServiceImpl:107` only reads an existing row's key. `ServletHeadersCommandHook` and `MessageFactory` belong to the separate newer `fineract-command`/external-event pipelines with a different (nullable) table, not `m_portfolio_command_source`. Only `persistFinalErrorResult` exists as a persistFinal* method.

## 2. Redline Issue List

| ID | Redline triggered | Issue description | File involved | Status | Handling record |
|----|-------------------|-------------------|---------------|--------|-----------------|
| R-001 | Redline 3 (contract review) | `identity/dependencies.gradle` needs `spring-boot-starter-data-jpa` in addition to the frozen `implementation(project(':fineract-core'))`, because `@AutoConfiguration` and the `ClientIdentifierRepository` supertypes are not exported (`implementation`, not `api`) by `fineract-core`. No interface/wire contract changed; C12 wiring intent preserved. | `custom/abnk/localization/identity/dependencies.gradle` | cleared | Reviewed against C12/§2.1/§2.11; compile-necessity only, no contract drift; recorded in commit `c7b1b0c3bb20`. |
| R-002 | Redline 3 (decision refinement) | S7 production defect: D15's `setIdempotencyKey(null)` violated the NOT NULL `m_portfolio_command_source.idempotency_key` and caused HTTP 500 on the blocked path. Refined as D20: keep a non-null key; retry-ability via framework semantics, not NULL. Minimal fix, no schema change. | `fineract-core/.../SynchronousCommandProcessingService.java` | cleared | D20 recorded in `clarifications.md`; null branch removed in commit `b42a4e1f615f`; constraint-aware regression `41d8938f7b01` proves non-null key retention. |

Open issues at gate time: **0**.

## 3. Out-of-Bounds Change Reflow Record (if any)

| Time | Out-of-bounds file | Reflow target | Status |
|------|--------------------|---------------|--------|
| — | None | — | — |

No change was made outside the merged S4 boundary; no S3 supplement / S4 re-review was required.

## 4. Coding Self-Check Record

| Self-check item | Result | Notes |
|-----------------|--------|-------|
| GBK repo Chinese search uses GBK byte regex | N/A | Repos are UTF-8; no GBK source found. |
| JSP/auxiliary entries registered for check fields | N/A | No JSP/auxiliary artefacts in this requirement. |
| External-library calls (`isExternal=true`) excluded from blast radius | N/A | No external-library call target in the changed set. |
| AOS live verification of call chains / API matching (zero blast-radius omissions) | pass | Anchors re-verified at source during S5: `SavingsAccountWritePlatformServiceJpaRepositoryImpl.java` deposit/withdrawal/forceWithdrawal; `LoanWritePlatformServiceJpaRepositoryImpl.java:1145-1151`; `AccountTransfersWritePlatformServiceImpl.java:102-160`; `BatchApiServiceImpl.java:244-270`; `SavingsTransactionImportHandler.java:118`; `LoanRepaymentImportHandler.java:113`; `BulkImportEventListener.java:51`; `GLIMBulkRepaymentCommandHandler.java:42`; `SynchronousCommandProcessingService.java:205-225`. |
| Module direction D9 proof (provider must not depend on `custom/abnk`) | pass | Guard SPI + impls in `fineract-core`; provider only imports `org.apache.fineract.portfolio.client.service.*`; bean supplied by `custom/abnk/.../identity` through the pre-existing `provider → starter → identity` edge (`fineract-provider/dependencies.gradle:27,48`; `starter/dependencies.gradle:21`). No provider→custom edge added. |
| New files carry Apache license header | pass | All new `.java` files carry the ASF header; identity metadata/imports follow existing resource style. |

## 5. Build / Test Evidence (S5 only; full regression is S6)

| Check | Command | Exit |
|-------|---------|------|
| fineract main compile | `./gradlew :fineract-core:compileJava :fineract-loan:compileJava :fineract-provider:compileJava :custom:abnk:localization:identity:compileJava` | 0 |
| fineract test compile | `./gradlew :fineract-core:compileTestJava :fineract-provider:compileTestJava :integration-tests:compileTestJava :custom:abnk:localization:identity:compileJava` | 0 |
| fineract new unit tests (T1–T4) | `:fineract-core:test --tests …` | 0 (17 tests) |
| fineract new unit tests (T5–T10) | `:fineract-provider:test --tests …` | 0 (18 tests) |
| fineract feature-off test (T11) | `:integration-tests:test --tests …CredentialExpiryFeatureOffTest` | 0 (1 test) |
| gateway compile + test compile | `./gradlew compileJava compileTestJava` | 0 |
| gateway new tests (T12/T13) | `./gradlew test --tests …` | 0 |

**S5 rework evidence (2026-12-16 13:22 UTC, `--no-build-cache` + `cleanTest`):**

| Check | Command | Exit | Observed |
|-------|---------|------|----------|
| fineract rework test compile | `./gradlew :fineract-core:compileTestJava :fineract-provider:compileTestJava` | 0 | BUILD SUCCESSFUL |
| core existing REQ-001 + AC-01.4 | `:fineract-core:test` (T1–T4 + `CredentialExpiryDeterminismTest`) | 0 | 19 tests |
| provider existing REQ-001 + AC-06.2/06.3/05.1 | `:fineract-provider:test` (T5–T10 + 3 new classes) | 0 | 22 tests |
| feature-off (T11) | `:integration-tests:test --tests …CredentialExpiryFeatureOffTest` | 0 | 1 test |
| gateway (T12/T13) | `./gradlew cleanTest test --tests …CredentialExpiryGatewayTest --tests …TransferControllerTest` | 0 | 13 tests (3 + 10), 0 failures |

**S5 rework #2 evidence (2026-12-16 14:00 UTC, `--no-build-cache` + `cleanTest`):**

| Check | Command | Exit | Observed |
|-------|---------|------|----------|
| core provider compile after fix | `./gradlew :fineract-core:compileJava :fineract-provider:compileTestJava` | 0 | BUILD SUCCESSFUL |
| new constraint-aware regression | `:fineract-provider:test --tests …CredentialExpiryAuditKeyRetentionTest` | 0 | 2 tests |
| core existing REQ-001 | `:fineract-core:test` (T1–T4 + determinism) | 0 | 19 tests |
| provider REQ-001 + direct regression | `:fineract-provider:test` (T5–T10, 3 rework, audit retention) | 0 | 24 tests |
| changed-collaborator regression | `:fineract-provider:test --tests …SynchronousCommandProcessingServiceTest` | 0 | 12 tests |
| feature-off (T11) | `:integration-tests:test --tests …CredentialExpiryFeatureOffTest` | 0 | 1 test |
| gateway (T12/T13) | `./gradlew cleanTest test --tests …` | 0 | 13 tests |

## 6. Implementation Notes / Deviations (all within the frozen boundary)

1. **Identity dependency scope (R-001).** Added `spring-boot-starter-data-jpa` next to `:fineract-core` so `@AutoConfiguration` and `ClientIdentifierRepository` resolve. No contract change (cleared).
2. **Transfer source assembly.** The savings-source owner is assembled once before the shared `createAndPersistPaymentDetail` for the guard; the existing branch still assembles the account it uses. Behaviour is identical; guard remains before the first write and `transferFunds`/loan→savings are untouched.
3. **Query-creation test (T2).** Uses EclipseLink's own JPQL parser (`DefaultEclipseLinkJPQLGrammar`/`JPQLExpression`) against the exact `@Query` string read reflectively from the repository, asserting a `SelectStatement`, no unknown ending, and the non-reserved `identifierId` alias. No database is required in `fineract-core` test scope (no embedded DB dependency exists there and adding one would be out-of-boundary).
4. **Gateway body pass-through.** Credential branch is keyed on `status == 403 && top-level userMessageGlobalisationCode == error.msg.client.credential.expired` via the shared `FineractResponse.isCredentialExpired()`; all other mappings (4xx→400, 5xx→502, ownership→403) are unchanged.

## 7. Gate Self-Check (Gate → S6)

- [x] Redline issue list cleared (0 open; R-001 cleared)
- [x] All changes are in the merged list (no out-of-boundary change; no reflow)
- [x] Contracts consistent with the S4 frozen baseline C1–C13
- [x] All changes committed to `feature-user1-REQ-001` in every involved repo; both worktrees clean
- [x] S6 conditional-gate coverage gaps reflowed test-only (AC-01.4, AC-05.1, AC-06.2, AC-06.3); redline issue list still 0 open; no production defect found
- [x] S7 production defect fixed minimally (D20): blocked path persists a non-null idempotency key; R-002 cleared; no schema change
