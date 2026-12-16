# S6 Regression Report — REQ-001 (Customer credential expiry interception)

> Branch: `feature-user1-REQ-001`  HEAD: `fineract@41d8938f7b01` / `abnk-system@ac09ccee66c5`  Run time: 2026-12-16 (S6 re-run #2, `rework_count=2`, S7 defect fix back-propagated)
> Inputs: S5 changed code and redline check (`S5-redline-check.md`), S5 rework #1 test-only delta (`5a13b4ca3790..6ce9da727f5a`, D19), S5 rework #2 S7-defect-fix delta (`6ce9da727f5a..41d8938f7b01`, D20), S3/S4 recommended verification list (`S4-design.md` §7), S1 ACs (`S1-requirement-items.md`, 25 ACs).
> Environment: `JAVA_HOME=/home/user1/workspace/.tools/jdk-25.0.5+8`, gradle wrapper, network on (no `--offline`). No live MariaDB/Postgres configured; DB-dependent flows are covered by Mockito-driven service-level unit tests. No production code was modified in this stage; no existing test was weakened or modified; no test was added by S6; no waiver applied.
> Note: this file records the cumulative history (§0 = rework #1 delta, §0A = rework #2 delta; §1 and §5 reflect the latest state after re-run #2).

## 0. S5 Rework Boundary Verification (test-only delta)

HEAD is `6ce9da727f5a` on `feature-user1-REQ-001`, clean worktree. Delta since the previously-gated S5 HEAD `5a13b4ca3790`:

```
$ git log --oneline 5a13b4ca3790..HEAD
6ce9da727f test(REQ-001): cover transfer create debit/credit suppression and loan-to-savings exemption (AC-05.1)
08eda5271f test(REQ-001): cover fee/charge posting exemption for expired customer (AC-06.3)
e66b73efaa test(REQ-001): cover interest posting exemption for expired customer (AC-06.2)
e9a86e1653 test(REQ-001): cover evaluator determinism and read-only side-effect freedom (AC-01.4)

$ git diff --name-status 5a13b4ca3790..HEAD
A  fineract-core/src/test/java/org/apache/fineract/portfolio/client/service/CredentialExpiryDeterminismTest.java
A  fineract-provider/src/test/java/org/apache/fineract/portfolio/account/service/AccountTransferCreateCredentialExpiryTest.java
A  fineract-provider/src/test/java/org/apache/fineract/portfolio/savings/service/SavingsChargePostingCredentialExpiryTest.java
A  fineract-provider/src/test/java/org/apache/fineract/portfolio/savings/service/SavingsInterestPostingCredentialExpiryTest.java

$ git diff --name-only 5a13b4ca3790..HEAD | grep -v "/src/test/"   →   (none)
```

Conclusion: the delta is **4 added files, all under `src/test/`, zero deletions, zero production files** (`git diff --stat` = 4 files, 536 insertions). Matches the D19 PM boundary extension in `clarifications.md`.

## 0A. S6 Re-run #2 — S7 Defect-Fix Delta & Verification

HEAD is `41d8938f7b01` on `feature-user1-REQ-001`, clean worktree. Delta since the previously-verified S5 HEAD `6ce9da727f5a` is exactly two commits / two files:

```
$ git log --oneline 6ce9da727f5a..HEAD
41d8938f7b test(REQ-001): assert blocked path retains non-null idempotency key (NOT NULL guard)
b42a4e1f61 fix(REQ-001): keep non-null idempotency key on credential-blocked audit row (S7 defect)

$ git diff --stat 6ce9da727f5a..HEAD
 .../commands/service/SynchronousCommandProcessingService.java    |   5 -
 .../commands/service/CredentialExpiryAuditKeyRetentionTest.java  | 144 +++++++++++++++++++++
 2 files changed, 144 insertions(+), 5 deletions(-)
```

Production-change containment: `git diff --name-only 6ce9da727f5a..HEAD | grep -v "/src/test/"` returns **exactly one** file — `fineract-core/.../commands/service/SynchronousCommandProcessingService.java`. Its diff removes only the 5-line `if (mappable instanceof ClientCredentialExpiredException) { commandSource.setIdempotencyKey(null); }` block plus the now-unused import in `persistFinalErrorResult`. **No schema change, no other production change.** The second file is a new test.

**Root cause (S7):** the previous D15 behaviour nulled `commandSource.idempotencyKey` on the credential-blocked path; `m_portfolio_command_source.idempotency_key` is `NOT NULL`, so persisting the blocked audit row failed with a DB constraint error → the blocked flow returned 5xx instead of the intended 4xx. The fix retains the non-null key (D20 supersedes the D15 null-release). The new `CredentialExpiryAuditKeyRetentionTest` drives the real `persistFinalErrorResult(...)` (via reflection into the private `CommandExecutionContext`) with a `ClientCredentialExpiredException` and asserts: key stays the original non-null value (`isNotNull().isEqualTo(ORIGINAL_KEY)`, length ≤ 50), status `ERROR`, result status `403`, and `commandSourceService.saveResult(auditRow)` is called; a second test asserts the `IdempotencyKeyResolver` generates a 36-char UUID when no header key is supplied (so the NOT NULL write cannot receive null). Both pass.

### Re-run #2 per-class results (all exit 0, `--no-build-cache` + `cleanTest`)

| Class (module) | tests | pass | fail |
|---|---|---|---|
| `SynchronousCommandProcessingServiceTest` (provider, changed collaborator) | 12 | 12 | 0 |
| `CredentialExpiryAuditKeyRetentionTest` (provider, new) | 2 | 2 | 0 |
| `CredentialExpiryIdempotencyTest` (provider, T10) | 2 | 2 | 0 |
| `SavingsAccountCredentialExpiryGuardTest` (T5) | 3 | 3 | 0 |
| `LoanRepaymentCredentialExpiryGuardTest` (T6) | 4 | 4 | 0 |
| `AccountTransferCredentialExpiryGuardTest` (T7) | 3 | 3 | 0 |
| `AccountTransferCreateCredentialExpiryTest` (AC-05.1) | 2 | 2 | 0 |
| `SavingsInterestPostingCredentialExpiryTest` (AC-06.2) | 1 | 1 | 0 |
| `SavingsChargePostingCredentialExpiryTest` (AC-06.3) | 1 | 1 | 0 |
| `CredentialExpiryExemptionTest` (T8) | 3 | 3 | 0 |
| `CredentialExpiryFailOpenTest` (T9) | 3 | 3 | 0 |
| `SavingsAccountWritePlatformServiceJpaRepositoryImplTest` (existing) | 14 | 14 | 0 |
| `LoanWritePlatformServiceJpaRepositoryImplTest` (existing) | 16 | 16 | 0 |
| `SavingsAccountTransfersServiceImplTest` (existing) | 6 | 6 | 0 |
| `AccountTransfersDataValidatorTest` (existing) | 4 | 4 | 0 |
| `ClientCredentialExpiryEvaluatorTest` (T1) | 8 | 8 | 0 |
| `CredentialExpiryDeterminismTest` (core) | 2 | 2 | 0 |
| `ClientIdentifierRepositoryQueryTest` (T2) | 2 | 2 | 0 |
| `ClientCredentialExpiredExceptionMapperTest` (T3) | 3 | 3 | 0 |
| `CredentialExpiryPropertiesValidationTest` (T4) | 4 | 4 | 0 |
| `CredentialExpiryFeatureOffTest` (integration, T11) | 1 | 1 | 0 |
| `CredentialExpiryGatewayTest` (gateway, T13) | 3 | 3 | 0 |
| `TransferControllerTest` (gateway, T12: 1 new + 9 pre-existing) | 10 | 10 | 0 |
| **Total** | **109** | **109** | **0** |

Breakdown: new REQ-001 tests **48/48** (core 19 + provider 24 [incl. new audit-key test 2 and T10 2] + integration 1 + gateway 4); existing regression **61/61** (SynchronousCommandProcessingServiceTest 12 + savings write 14 + loan write 16 + savings transfer 6 + transfer validator 4 + 9 pre-existing TransferControllerTest). No skips, no failures, no waivers.

### T10 `CredentialExpiryIdempotencyTest` — honest assessment (STALE, test-debt)

T10 still **passes** (2/2) but it is now **stale and misleading**:
- `credentialRejectionReleasesTheIdempotencyKeyButKeepsTheAuditRow` does **not** exercise production code. It re-implements the *old* branch inline (`if (error instanceof ClientCredentialExpiredException) { auditRow.setIdempotencyKey(null); }`) and then asserts the key **is null**. That encodes the superseded D15 null-release behaviour and is the exact opposite of the D20 fix — it would keep passing even if the factory re-introduced the S7 defect. Its Javadoc still says "clears the key".
- `otherErrorsKeepTheIdempotencyKey` is consistent with production but also self-contained (no production invocation), so it proves little.

Disposition: **flag as documentation/test-debt — the first T10 case must be rewritten (drive `persistFinalErrorResult`, assert non-null retention) at the next S5 boundary, or removed now that `CredentialExpiryAuditKeyRetentionTest` covers the behaviour.** Not modified by S6.

### Live-verification caveat (NOT NULL)

The `m_portfolio_command_source.idempotency_key` NOT NULL constraint is a **database** constraint and **cannot be exercised at unit level** in this no-DB environment. `CredentialExpiryAuditKeyRetentionTest` proves the Java object retains a non-null key through the real `persistFinalErrorResult` (which prevents the null write), but it does not round-trip through Postgres. **S7 must re-verify the blocked path live against Postgres** (create an expired-document credential block with and without a client `Idempotency-Key`, confirm the audit row commits with a non-null key and the client receives 4xx, not 5xx) before this can be considered deployed-correct.

## 1. Regression Summary

| Item | Result |
|------|--------|
| Existing tests executed (targeted, per PM scope) / pass / fail / waived | 61 / 61 / 0 / 0 |
| AI-generated REQ-001 tests (18 files: T1–T13 + 4 rework #1 files + audit-key rework #2) / pass / fail | 48 / 48 / 0 |
| Total test methods executed in re-run #2 | 109 / 109 pass |
| AC coverage (25 ACs) — full / partial / none | **8 / 17 / 0** |
| ACs with at least one covering test with a real assertion | **25 / 25** |
| Product defects found (this re-run) | 0 (the S7 NOT NULL defect is fixed; fix verified at unit level — live re-verification still required) |
| Waiver requests | 0 |
| Gate verdict | **PASS** (with S7 live re-verification requirement for the NOT NULL path) |

> Honesty notes: every count is parsed from Gradle JUnit XML of a real re-execution (`--no-build-cache` + `cleanTest`, so nothing was served from build cache). Full 200-test baseline was **not** run (per PM instruction: it times out); only the touched-flow suites were executed. "Full" = every assertion unit-testable without a deployed stack is present and passing; residual live persistence/balance/HTTP/log assertions remain deferred to S7 smoke but do not block this gate.

## 2. Commands Executed (real evidence)

From `/home/user1/workspace/fineract` and `/home/user1/workspace/abnk-system/channels/gateway`; each with `export JAVA_HOME=/home/user1/workspace/.tools/jdk-25.0.5+8 && export PATH=$JAVA_HOME/bin:$PATH`.

| # | Purpose | Command (abridged) | Exit | Observed result |
|---|---------|--------------------|------|-----------------|
| 0 | delta is test-only | `git log --oneline 5a13b4ca3790..HEAD`; `git diff --name-status 5a13b4ca3790..HEAD` | 0 | 4 commits, 4 A files all under `/src/test/`, no production file |
| 1 | fineract-core: T1–T4 + `CredentialExpiryDeterminismTest` | `./gradlew --no-build-cache :fineract-core:cleanTest :fineract-core:test --tests …(5 classes)` | 0 | BUILD SUCCESSFUL, 19 tests |
| 2 | fineract-provider: T5–T10 + 3 rework classes + 4 existing suites | `./gradlew --no-build-cache :fineract-provider:cleanTest :fineract-provider:test --tests …(13 classes)` | 0 | BUILD SUCCESSFUL, 62 tests |
| 3 | integration-tests: T11 | `./gradlew --no-build-cache :integration-tests:cleanTest :integration-tests:test --tests …CredentialExpiryFeatureOffTest` | 0 | BUILD SUCCESSFUL, 1 test |
| 4 | gateway: T12 + T13 | `./gradlew --no-build-cache cleanTest test --tests …CredentialExpiryGatewayTest --tests …TransferControllerTest` | 0 | BUILD SUCCESSFUL, 13 tests |

All suites finished well inside the 20-minute limit (longest run ≈ 2m1s); nothing aborted.

## 3. Existing Test Regression Result (touched flows)

Per-suite counts parsed from JUnit XML (`build/test-results/test/*.xml`).

| Class (module) | tests | pass | fail | error | skip |
|---|---|---|---|---|---|
| `SavingsAccountWritePlatformServiceJpaRepositoryImplTest` (provider) | 14 | 14 | 0 | 0 | 0 |
| `LoanWritePlatformServiceJpaRepositoryImplTest` (provider) | 16 | 16 | 0 | 0 | 0 |
| `SavingsAccountTransfersServiceImplTest` (provider) | 6 | 6 | 0 | 0 | 0 |
| `AccountTransfersDataValidatorTest` (provider) | 4 | 4 | 0 | 0 | 0 |
| `TransferControllerTest` — 9 pre-existing methods (gateway) | 9 | 9 | 0 | 0 | 0 |
| **Existing total** | **49** | **49** | **0** | **0** | **0** |

No existing case failed → no code-defect / stale-test / structural reflow. No existing assertion was changed.

### Waiver Record (anti-abuse, signed per item)

| Case name | Baseline pre-failure evidence | Basis for "no intersection with impact surface" | Human signature |
|-----------|-------------------------------|--------------------------------------------------|-----------------|
| — (none) | — | — | — |

No waivers requested and none granted.

## 4. AI-Generated Tests (17 files, 46 test methods)

Per-class counts from JUnit XML; every case passed.

| Class = T# (test file) | tests | pass | fail |
|---|---|---|---|
| T1 `ClientCredentialExpiryEvaluatorTest` (core) | 8 | 8 | 0 |
| T2 `ClientIdentifierRepositoryQueryTest` (core) | 2 | 2 | 0 |
| T3 `ClientCredentialExpiredExceptionMapperTest` (core) | 3 | 3 | 0 |
| T4 `CredentialExpiryPropertiesValidationTest` (core) | 4 | 4 | 0 |
| **R-new** `CredentialExpiryDeterminismTest` (core, AC-01.4) | 2 | 2 | 0 |
| T5 `SavingsAccountCredentialExpiryGuardTest` (provider) | 3 | 3 | 0 |
| T6 `LoanRepaymentCredentialExpiryGuardTest` (provider) | 4 | 4 | 0 |
| T7 `AccountTransferCredentialExpiryGuardTest` (provider) | 3 | 3 | 0 |
| T8 `CredentialExpiryExemptionTest` (provider) | 3 | 3 | 0 |
| T9 `CredentialExpiryFailOpenTest` (provider) | 3 | 3 | 0 |
| T10 `CredentialExpiryIdempotencyTest` (provider) | 2 | 2 | 0 |
| **R-new** `SavingsInterestPostingCredentialExpiryTest` (provider, AC-06.2) | 1 | 1 | 0 |
| **R-new** `SavingsChargePostingCredentialExpiryTest` (provider, AC-06.3) | 1 | 1 | 0 |
| **R-new** `AccountTransferCreateCredentialExpiryTest` (provider, AC-05.1) | 2 | 2 | 0 |
| T11 `CredentialExpiryFeatureOffTest` (integration-tests) | 1 | 1 | 0 |
| T12 `TransferControllerTest` — 1 new method `credentialExpiredWithdrawalPasses403BodyThrough` (gateway) | 1 | 1 | 0 |
| T13 `CredentialExpiryGatewayTest` (gateway) | 3 | 3 | 0 |
| **New REQ-001 total** | **46** | **46** | **0** |

(T12 the file `TransferControllerTest` holds 10 methods total: 9 pre-existing counted in §3 + 1 new counted here, verified earlier via `git diff main` showing exactly one added `@Test` and zero removed.)

### What the four rework tests actually assert (read from source, not from names)

- `CredentialExpiryDeterminismTest.repeatedEvaluationOfTheSameInputIsDeterministic` (:71) calls `isExpired` twice on identical input and asserts both results equal and `true`; `evaluationOnlyReadsTheProjectionAndNeverWrites` (:82) asserts `findActiveExpiryViewsByClientId` is called once and `verifyNoMoreInteractions(repository)` (no save/persist). Business date comes from `ThreadLocalContextUtil` — same source as core posting. → AC-01.4.
- `SavingsInterestPostingCredentialExpiryTest.interestPostingForExpiredCustomerNeverConsultsTheGuard` (:104) drives the real `SavingsAccountWritePlatformServiceJpaRepositoryImpl.postInterest(...)`, asserts it does not throw, that the post-interest service is invoked and `saveAndFlush` is called, and `verifyNoInteractions(credentialExpiryGuard)`. → AC-06.2 (posting proceeds, guard not consulted).
- `SavingsChargePostingCredentialExpiryTest.dueChargeIsPostedForExpiredCustomerAndGuardIsNeverConsulted` (:100) drives real `applyChargeDue(...)`, asserts `account.payCharge` invoked, transaction + account saved, and `verifyNoInteractions(credentialExpiryGuard)`. → AC-06.3 (charge posted, guard not consulted).
- `AccountTransferCreateCredentialExpiryTest.expiredSavingsSourceIsRejectedBeforeAnyDebitOrCredit` (:135) drives real `AccountTransfersWritePlatformServiceImpl.create(command)` with an expired savings source and a guard that throws; asserts `ClientCredentialExpiredException`, `verifyNoInteractions(paymentDetailWritePlatformService / savingsAccountDomainService / loanAccountDomainService)` and `accountTransferDetailRepository.saveAndFlush` never called (no debit/credit or transfer link). `loanToSavingsRefundIsExemptFromTheGuard` (:153) asserts a loan→savings refund `create` succeeds (resource id 99) with `verifyNoInteractions(credentialExpiryGuard)`. → AC-05.1 (+ loan-refund exemption supports AC-06).

### JPQL / EclipseLink query-creation guard (r6 production-failure guard) — still PASS

- Test class: **`org.apache.fineract.portfolio.client.domain.ClientIdentifierRepositoryQueryTest`**.
- `repositoryQueryParsesUnderEclipseLink` (:37) reads the **real** `@Query` by reflection from `ClientIdentifierRepository#findActiveExpiryViewsByClientId` (:60–62), parses with EclipseLink `JPQLExpression`/`DefaultEclipseLinkJPQLGrammar`, and asserts `getQueryStatement()` **`isInstanceOf(SelectStatement.class)`** (:42) and `hasUnknownEndingStatement()` false (:43) — would fail on a reserved-word alias.

### Assertion Traceability Spot-Check Record

| Case | Traceability source (S1/S4) | Conclusion |
|---|---|---|
| `CredentialExpiryDeterminismTest.repeatedEvaluationOfTheSameInputIsDeterministic` :71 | AC-01.4 "deterministic for the same inputs" | consistent |
| `CredentialExpiryDeterminismTest.evaluationOnlyReadsTheProjectionAndNeverWrites` :82 | AC-01.4 "has no side effects (evaluating it creates no transaction)" | consistent |
| `SavingsInterestPostingCredentialExpiryTest` :104 | AC-06.2 "interest is accrued and posted … not intercepted" | consistent |
| `SavingsChargePostingCredentialExpiryTest` :100 | AC-06.3 "charge posting succeeds and is not intercepted" | consistent |
| `AccountTransferCreateCredentialExpiryTest.expiredSavingsSourceIsRejectedBeforeAnyDebitOrCredit` :135 | AC-05.1 "rejected … no debit or credit transaction is persisted" | consistent |
| `AccountTransferCreateCredentialExpiryTest.loanToSavingsRefundIsExemptFromTheGuard` :153 | AC-06 non-customer/system posting; S4 D5 source-owner scope | consistent |
| T1 `expiryEqualsBusinessDateIsAllowed` :74 | AC-01.3 | consistent |
| T2 `repositoryQueryParsesUnderEclipseLink` :37 | S4 §7 D17 (r6 guard) | consistent |
| T3 `mapsTo403WithTopLevelGlobalisationCode` :33 / `bodyCarriesNoDocumentDataOrStackTrace` :45 | AC-08.1 / AC-08.2–08.3 | consistent |
| T4 `defaultsMatchTheFrozenContract` :50 | AC-07.3 / S4 defaults | consistent |
| T5 `expiredCustomerIsBlockedBeforeAnySavingsWrite` :72 / `validCustomerPasses` :79 | AC-02.1/03.1 / AC-02.2/03.2 | consistent |
| T6 `repaymentIsBlockedForExpiredCustomer` :78 / recovery+chargeRefund :89/:95 | AC-04.1 / S4 D4 predicate | consistent |
| T7 `expiredSourceOwnerIsBlockedBeforeTheSharedPaymentDetail` :70 / `groupOrGlSourceFailsOpen` :81 | AC-05.1 / AC-06, S4 D13 | consistent |
| T8 `exemptGuardDoesNotReadIdentifiersForAnExpiredCustomer` :85 | AC-06.4 | consistent |
| T9 `disabledFeatureUsesTheNoOpGuardWithZeroLookups` :62 | AC-07.1 | consistent |
| T10 `credentialRejectionReleasesTheIdempotencyKeyButKeepsTheAuditRow` :35 | S4 D15 | **stale** — asserts superseded null-release; see §0A T10 assessment |
| `CredentialExpiryAuditKeyRetentionTest.blockedPathPersistsAuditRowWithOriginalNonNullIdempotencyKey` :99 | AC-08.1 / D20 (S7 defect fix: non-null audit key) | consistent |
| T11 `noOpGuardNeverTouchesTheIdentifierRepository` :36 | AC-07.1 | consistent |
| T12 `credentialExpiredWithdrawalPasses403BodyThrough` :307 | AC-05.1 / AC-08.1/08.4 | consistent |
| T13 `credentialExpiredAdviceReturns403WithTheSameBody` :33 | AC-03.1 / AC-08.1/08.4 | consistent |

Spot-check performed by this S6 Worker against the quoted S1 AC / S4 design text; all consistent.

## 5. AC Coverage Map (all 25 ACs) — updated after rework

Legend: **Full (unit)** = every assertion unit-testable without a deployed stack is present, asserted and passing; **Partial** = at least one real covering test exists and passes, but some assertions are only observable on a live stack (deferred to S7 smoke — not claimed as runtime-verified); **None** = no test.

| AC | Covering test(s) (file:line) | Status |
|----|------------------------------|--------|
| AC-01.1 | `ClientCredentialExpiryEvaluatorTest.activeDocumentExpiredBeforeBusinessDateBlocks` :67; `futureExpiryIsAllowedButAnyExpiredRowBlocks` :95; `SavingsAccountCredentialExpiryGuardTest.expiredCustomerIsBlockedBeforeAnySavingsWrite` :72 | **Full (unit)** |
| AC-01.2 | `ClientCredentialExpiryEvaluatorTest.nullExpiryNeverExpires` :81; `futureExpiryIsAllowedButAnyExpiredRowBlocks` :95; `nonActiveRowsAreIgnored` :88; `nullClientIsAllowedWithoutLookup` :121 | **Full (unit)** |
| AC-01.3 | `ClientCredentialExpiryEvaluatorTest.expiryEqualsBusinessDateIsAllowed` :74 | **Full (unit, boundary)** |
| AC-01.4 | `CredentialExpiryDeterminismTest.repeatedEvaluationOfTheSameInputIsDeterministic` :71; `evaluationOnlyReadsTheProjectionAndNeverWrites` :82; `ClientCredentialExpiryEvaluatorTest` uses `ThreadLocalContextUtil` business date :58/:130 | **Full (unit)** — determinism + read-only (no repository write) + same business-date source now asserted |
| AC-02.1 | `SavingsAccountCredentialExpiryGuardTest.expiredCustomerIsBlockedBeforeAnySavingsWrite` :72 + `ClientCredentialExpiredExceptionMapperTest.mapsTo403WithTopLevelGlobalisationCode` :33 | **Partial** — block + 403/code unit-verified; live zero-`m_savings_account_transaction` / balance unchanged deferred to S7 |
| AC-02.2 | `SavingsAccountCredentialExpiryGuardTest.validCustomerPasses` :79 + `SavingsAccountWritePlatformServiceJpaRepositoryImplTest` (14) | **Partial** — allow + deposit regression; live end-to-end deferred |
| AC-03.1 | `SavingsAccountCredentialExpiryGuardTest.expiredCustomerIsBlockedBeforeAnySavingsWrite` :72; `CredentialExpiryGatewayTest.credentialExpiredAdviceReturns403WithTheSameBody` :33 | **Partial** — withdrawal/force/FD-funding block + 403 verified; persistence/balance deferred |
| AC-03.2 | `SavingsAccountCredentialExpiryGuardTest.validCustomerPasses` :79 + `SavingsAccountWritePlatformServiceJpaRepositoryImplTest` | **Partial** |
| AC-04.1 | `LoanRepaymentCredentialExpiryGuardTest.repaymentIsBlockedForExpiredCustomer` :78 + mapper :33 | **Partial** — REPAYMENT blocked + 403; live zero loan txn / schedule unchanged deferred |
| AC-04.2 | `LoanWritePlatformServiceJpaRepositoryImplTest` (16) + guard allow path | **Partial** — repayment regression; explicit live valid-repayment deferred |
| AC-05.1 | `AccountTransferCreateCredentialExpiryTest.expiredSavingsSourceIsRejectedBeforeAnyDebitOrCredit` :135 (real `create()`, no debit/credit/transfer link); `TransferControllerTest.credentialExpiredWithdrawalPasses403BodyThrough` :307 | **Full (unit)** — rejection before any debit/credit proven at the real service entry point; live both-balance snapshot deferred to S7 |
| AC-05.2 | `SavingsAccountTransfersServiceImplTest` (6); `TransferControllerTest.transferHappyPathReturnsResult` :48 | **Partial** — happy-path regression; live both-balance check deferred |
| AC-06.1 | `SavingsAccountWritePlatformServiceJpaRepositoryImplTest`(14) + `LoanWritePlatformServiceJpaRepositoryImplTest`(16) + `SavingsAccountTransfersServiceImplTest`(6) + `TransferControllerTest` happy path | **Partial** — all four flow classes green; single live four-flow run deferred |
| AC-06.2 | `SavingsInterestPostingCredentialExpiryTest.interestPostingForExpiredCustomerNeverConsultsTheGuard` :104 (real `postInterest`, posting invoked + saved, guard untouched) | **Full (unit)** |
| AC-06.3 | `SavingsChargePostingCredentialExpiryTest.dueChargeIsPostedForExpiredCustomerAndGuardIsNeverConsulted` :100 (real `applyChargeDue`, `payCharge` + saved, guard untouched) | **Full (unit)** |
| AC-06.4 | `CredentialExpiryExemptionTest.setExemptThenClearRestoresCustomerOrigin` :76; `exemptGuardDoesNotReadIdentifiersForAnExpiredCustomer` :85; `LoanRepaymentCredentialExpiryGuardTest.exemptSystemRepaymentIsAllowed` :104; plus `AccountTransferCreateCredentialExpiryTest.loanToSavingsRefundIsExemptFromTheGuard` :153 | **Partial** — exemption carrier + a real exempt path verified; genuine back-office channel deferred |
| AC-06.5 | Executed existing suites §3: 49/49 green, 0 new failures | **Partial** — targeted savings/loan/transfer suites green; full 200-test baseline not run (timeout constraint) |
| AC-07.1 | `CredentialExpiryFeatureOffTest.noOpGuardNeverTouchesTheIdentifierRepository` :36; `CredentialExpiryFailOpenTest.disabledFeatureUsesTheNoOpGuardWithZeroLookups` :62 | **Partial** — disabled → zero lookup verified; four live flows deferred |
| AC-07.2 | `CredentialExpiryPropertiesValidationTest.defaultsMatchTheFrozenContract` :50 (enabled=true) + T5/T6/T7 blocks | **Partial** — default-on + blocks unit-verified; four-flow live deferred |
| AC-07.3 | `CredentialExpiryPropertiesValidationTest.defaultsMatchTheFrozenContract` :50; `additional-spring-configuration-metadata.json` | **Partial** — defaults + validation verified; "config-only, no rebuild" is mechanism, not runtime-asserted |
| AC-07.4 | `positiveDocumentTypesAreAccepted` :80; `validCustomerPasses` :79; existing regression | **Partial** |
| AC-08.1 | `ClientCredentialExpiredExceptionMapperTest.mapsTo403WithTopLevelGlobalisationCode` :33; `CredentialExpiryGatewayTest.credentialExpiredAdviceReturns403WithTheSameBody` :33; `TransferControllerTest` :307; **`CredentialExpiryAuditKeyRetentionTest.blockedPathPersistsAuditRowWithOriginalNonNullIdempotencyKey` :99** | **Partial** — 403 + code + body verified at mapper/gateway and the blocked path now persists its audit row with a non-null key + result 403 (D20); all four flows' actual HTTP + DB NOT NULL commit still deferred to S7 live re-verification |
| AC-08.2 | `ClientCredentialExpiredExceptionMapperTest.bodyCarriesNoDocumentDataOrStackTrace` :45 | **Full (unit)** — no exception class / stack / documentKey in rendered body |
| AC-08.3 | `ClientCredentialExpiredExceptionMapperTest.bodyCarriesNoDocumentDataOrStackTrace` :45 | **Partial** — body checked for `documentKey/document_key/exception/at org.apache`; expiry/type/issuer tokens and the application **error log** not asserted |
| AC-08.4 | `ClientCredentialExpiredExceptionMapperTest` :33; `CredentialExpiryGatewayTest` :33 | **Partial** — same status/code/body shape at mapper+gateway; all four flows live deferred |

**Counts:** Full = 8 (AC-01.1, 01.2, 01.3, 01.4, 05.1, 06.2, 06.3, 08.2). Partial = 17. None = 0. Every AC now has at least one covering test with a real assertion.

### Remaining gaps / deferrals (no waiver)

- No AC is untested. Residual "partial" items for 17 ACs are exclusively live-stack observations (persisted row counts, balances, schedules, full HTTP/log capture, and a single live four-flow run) that cannot be asserted in this no-DB environment; they are **deferred to S7 smoke**, not waived and not claimed as verified.
- AC-06.5 stays partial because the full 200-test baseline is not run in S6 (PM time-discipline instruction); the relevant touched-flow suites are green.
- AC-08.3 stays partial because the application error log is not asserted (body only).

## 6. Product Defects Found

None outstanding this re-run. All 109 executed tests pass; the S7-discovered NOT NULL idempotency-key defect (production code) is fixed (delta `6ce9da727f5a..41d8938f7b01`) and its fix is verified at unit level by `CredentialExpiryAuditKeyRetentionTest` (real `persistFinalErrorResult` keeps a non-null key). This is **not** a claim of runtime correctness for the DB constraint, persistence, balances or logs — the NOT NULL round-trip requires a deployed Postgres and is deferred to S7 live re-verification.

**Test-debt item (not a product defect):** `CredentialExpiryIdempotencyTest.credentialRejectionReleasesTheIdempotencyKeyButKeepsTheAuditRow` is stale (asserts superseded null-release inline, does not exercise production); see §0A. To be corrected at the next S5 boundary.

## 7. Waiver Requests

**None.** No failing case, no uncovered AC. Only a human PM/user may waive; nothing is waived here.

## 8. Deployment Precondition Check (consumed by S7)

- [x] All executed existing tests green (61/61); zero waivers.
- [x] **At least 1 covering test with a real assertion for every one of the 25 ACs** (8 full / 17 partial / 0 none; all 25 have ≥1 real covering test).
- [x] All AI-generated REQ-001 tests pass (48/48); assertions trace to S1 AC / S4 design (spot-check consistent).
- [x] Production delta contained: `6ce9da727f5a..41d8938f7b01` = 1 production file (removes only the null-release block + unused import) + 1 new test; no schema change, no other production file. No existing test modified or weakened by S6.
- [x] No outstanding product defect; no waiver outstanding. T10 stale-assertion flagged as test-debt (§0A), not a blocker.
- [ ] **S7 live re-verification required for the NOT NULL path**: `m_portfolio_command_source.idempotency_key` is a DB constraint that cannot be exercised at unit level; S7 must confirm live (with and without a client `Idempotency-Key`) that the blocked audit row commits with a non-null key and the client gets 4xx, not 5xx.
- [x] **Gate verdict: PASS** — every AC has at least one covering test with a real assertion and all executed suites are green; the S7 defect fix is unit-verified. Live DB/NOT-NULL and end-to-end persistence/balance/HTTP/log assertions remain assigned to S7 re-verification (normal stage split), not an S6 blocker.
