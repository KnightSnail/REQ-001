# S8 Knowledge Reflow — REQ-001 (Customer credential expiry interception)

> Requirement: **REQ-001**
> Stage: **S8 (Knowledge Reflow / Incremental Graph Update)**
> Worker: `worker_de_ids.s8_reflow` · Generated: 2026-12-16T14:40Z
> AOS: `0.1.0` CLI in **server mode** (`aos server status`: server, tenant `amazingbank`; snapshots live server-side)
> Upstream: S7 gate **pass** — REQ-001-r8 deployed (fineract `41d8938f7b01`, gateway `ac09ccee66c5`)

---

## 1. Incremental import summary

| Repo | Path | Parent snapshot (S2) | New snapshot | Status | Objects | Links | Job id |
|---|---|---|---|---|---|---|---|
| `fineract` | `/home/user1/workspace/fineract` | `2586b612-f8b5-4458-912b-48f0bfae88be` (49,695 / 238,116) | **`d23ce9b7-76c1-440c-9eac-0ce0a589f92b`** | `complete` | **49,831** | **243,648** | `2747d6a6-78ea-48dd-94ec-714962b1efe5` |
| `abnk-system` (gateway) | `/home/user1/workspace/abnk-system` | `b30ea43d-cd7d-443a-964f-b41f896b0dec` (326 / 1,191) | **`f5504451-7ec4-4e55-b2a4-aeda720b8726`** | `complete` | **336** | **1,245** | `3f6b4aff-b8bc-4cf6-919c-cf8c771e601a` |

Deltas (incremental inheritance confirmed: same order of magnitude as parent, not a rebased/tiny graph):

- fineract: **+136 objects / +5,532 links** (49,831 vs 49,695; 243,648 vs 238,116). `incremental: true`, `fixpointRounds: 1`, `violationCount: 0`, `pendingCount: 0`, `ddlFailures: 0`.
- gateway: **+10 objects / +54 links** (336 vs 326; 1,245 vs 1,191). `incremental: true`, `fixpointRounds: 1`, `violationCount: 0`, `pendingCount: 0`.

### Type counts (new fineract snapshot, real AOS output)

| Type | Parent (S2) | New (d23ce9b7) | Delta |
|---|---|---|---|
| Class | 8,052 | **8,077** | +25 |
| Interface | 918 | **920** | +2 |
| Method | 39,303 | **39,409** | +106 |
| Package | 1,154 | **1,157** | +3 |
| Table | 200 | **200** | 0 |
| Dependency | 66 | 66 | 0 |
| Module | 1 | 1 | 0 |
| Repository | 1 | 1 | 0 |

Gateway new type counts: Class 35 · Component 7 · Dependency 7 · Function 61 · Method 162 · Module 51 · Package 7 · Repository 1 · Route 3 · Store 2.

---

## 2. Commands actually executed

```bash
# fineract (incremental, parent inherited)
aos import start --repo /home/user1/workspace/fineract \
  --base 2586b612-f8b5-4458-912b-48f0bfae88be \
  --files "<41 changed files, see §3>" \
  --commit feature-user1-REQ-001@41d8938f7b01

# gateway (incremental, parent inherited)
aos import start --repo /home/user1/workspace/abnk-system \
  --base b30ea43d-cd7d-443a-964f-b41f896b0dec \
  --files "<7 changed files, see §3>" \
  --commit feature-user1-REQ-001

aos snapshot list --repo fineract
aos snapshot list --repo abnk-system
aos count Class --snapshot d23ce9b7-76c1-440c-9eac-0ce0a589f92b
```

Server REST endpoints used (the Node-24 local CLI `import status/pause/delete` and `snapshot delete` subcommands are broken by the `better-sqlite3` ABI):

```text
GET    /api/import/jobs
GET    /api/import/{jobId}/status
GET    /api/tasks/{jobId}
POST   /api/import/{jobId}/cancel
POST   /api/import/upload/{jobId}/commit
DELETE /api/snapshots/{snapshotId}
```

`--force` was **never** used. No product code, branch or git history was modified; nothing was pushed or merged. Both worktrees were clean at `41d8938f7b01` / `ac09ccee66c5` before and after.

---

## 3. Per-repo changed file sets (from real git diffs)

### 3.1 fineract — `git diff --name-only 7b896ad631..41d8938f7b01` (41 files)

```text
custom/abnk/localization/identity/dependencies.gradle
custom/abnk/localization/identity/src/main/java/com/abnk/fineract/localization/identity/config/AbnkCredentialExpiryAutoConfiguration.java
custom/abnk/localization/identity/src/main/resources/META-INF/additional-spring-configuration-metadata.json
custom/abnk/localization/starter/src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
fineract-core/src/main/java/org/apache/fineract/batch/service/BatchApiServiceImpl.java
fineract-core/src/main/java/org/apache/fineract/commands/context/CommandOriginContext.java
fineract-core/src/main/java/org/apache/fineract/infrastructure/core/config/CredentialExpiryProperties.java
fineract-core/src/main/java/org/apache/fineract/infrastructure/core/exception/ClientCredentialExpiredException.java
fineract-core/src/main/java/org/apache/fineract/infrastructure/core/exceptionmapper/ClientCredentialExpiredExceptionMapper.java
fineract-core/src/main/java/org/apache/fineract/portfolio/client/domain/ClientIdentifierExpiryView.java
fineract-core/src/main/java/org/apache/fineract/portfolio/client/domain/ClientIdentifierRepository.java
fineract-core/src/main/java/org/apache/fineract/portfolio/client/service/ClientCredentialExpiryEvaluator.java
fineract-core/src/main/java/org/apache/fineract/portfolio/client/service/CredentialExpiryGuard.java
fineract-core/src/main/java/org/apache/fineract/portfolio/client/service/DefaultCredentialExpiryGuard.java
fineract-core/src/main/java/org/apache/fineract/portfolio/client/service/NoOpCredentialExpiryGuard.java
fineract-core/src/test/java/org/apache/fineract/infrastructure/core/config/CredentialExpiryPropertiesValidationTest.java
fineract-core/src/test/java/org/apache/fineract/infrastructure/core/exceptionmapper/ClientCredentialExpiredExceptionMapperTest.java
fineract-core/src/test/java/org/apache/fineract/portfolio/client/domain/ClientIdentifierRepositoryQueryTest.java
fineract-core/src/test/java/org/apache/fineract/portfolio/client/service/ClientCredentialExpiryEvaluatorTest.java
fineract-core/src/test/java/org/apache/fineract/portfolio/client/service/CredentialExpiryDeterminismTest.java
fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/handler/GLIMBulkRepaymentCommandHandler.java
fineract-provider/src/main/java/org/apache/fineract/infrastructure/bulkimport/importhandler/loanrepayment/LoanRepaymentImportHandler.java
fineract-provider/src/main/java/org/apache/fineract/infrastructure/bulkimport/importhandler/savings/SavingsTransactionImportHandler.java
fineract-provider/src/main/java/org/apache/fineract/infrastructure/bulkimport/service/BulkImportEventListener.java
fineract-provider/src/main/java/org/apache/fineract/portfolio/account/service/AccountTransfersWritePlatformServiceImpl.java
fineract-provider/src/main/java/org/apache/fineract/portfolio/account/starter/AccountConfiguration.java
fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/service/LoanWritePlatformServiceJpaRepositoryImpl.java
fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/starter/LoanAccountConfiguration.java
fineract-provider/src/main/java/org/apache/fineract/portfolio/savings/service/SavingsAccountWritePlatformServiceJpaRepositoryImpl.java
fineract-provider/src/main/java/org/apache/fineract/portfolio/savings/starter/SavingsConfiguration.java
fineract-provider/src/test/java/org/apache/fineract/commands/service/CredentialExpiryAuditKeyRetentionTest.java
fineract-provider/src/test/java/org/apache/fineract/commands/service/CredentialExpiryIdempotencyTest.java
fineract-provider/src/test/java/org/apache/fineract/infrastructure/bulkimport/CredentialExpiryExemptionTest.java
fineract-provider/src/test/java/org/apache/fineract/portfolio/account/service/AccountTransferCreateCredentialExpiryTest.java
fineract-provider/src/test/java/org/apache/fineract/portfolio/account/service/AccountTransferCredentialExpiryGuardTest.java
fineract-provider/src/test/java/org/apache/fineract/portfolio/client/service/CredentialExpiryFailOpenTest.java
fineract-provider/src/test/java/org/apache/fineract/portfolio/loanaccount/service/LoanRepaymentCredentialExpiryGuardTest.java
fineract-provider/src/test/java/org/apache/fineract/portfolio/savings/service/SavingsAccountCredentialExpiryGuardTest.java
fineract-provider/src/test/java/org/apache/fineract/portfolio/savings/service/SavingsChargePostingCredentialExpiryTest.java
fineract-provider/src/test/java/org/apache/fineract/portfolio/savings/service/SavingsInterestPostingCredentialExpiryTest.java
integration-tests/src/test/java/org/apache/fineract/integrationtests/CredentialExpiryFeatureOffTest.java
```

### 3.2 abnk-system (gateway) — `git diff --name-only main..ac09ccee66c5` (7 files)

```text
channels/gateway/src/main/java/ai/amazingbank/gateway/customer/CredentialExpiredException.java
channels/gateway/src/main/java/ai/amazingbank/gateway/customer/CustomerChannelAdvice.java
channels/gateway/src/main/java/ai/amazingbank/gateway/customer/FineractClient.java
channels/gateway/src/main/java/ai/amazingbank/gateway/customer/SavingsController.java
channels/gateway/src/main/java/ai/amazingbank/gateway/transfer/TransferService.java
channels/gateway/src/test/java/ai/amazingbank/gateway/customer/CredentialExpiryGatewayTest.java
channels/gateway/src/test/java/ai/amazingbank/gateway/transfer/TransferControllerTest.java
```

---

## 4. New-object sampling (against the new snapshots)

All queries below were run with `--snapshot` pinned to the new snapshot IDs. Object IDs and file paths are copied from AOS output.

### 4.1 fineract — 11 symbols found (`--snapshot d23ce9b7-76c1-440c-9eac-0ce0a589f92b`)

| # | Symbol (type) | Object id |
|---|---|---|
| 1 | `ClientCredentialExpiredException` (Class) | `cls:org.apache.fineract.infrastructure.core.exception.ClientCredentialExpiredException` |
| 2 | `ClientCredentialExpiredExceptionMapper` (Class) | `cls:org.apache.fineract.infrastructure.core.exceptionmapper.ClientCredentialExpiredExceptionMapper` |
| 3 | `ClientCredentialExpiryEvaluator` (Class) | `cls:org.apache.fineract.portfolio.client.service.ClientCredentialExpiryEvaluator` |
| 4 | `CredentialExpiryGuard` (Interface) | `intf:org.apache.fineract.portfolio.client.service.CredentialExpiryGuard` |
| 5 | `DefaultCredentialExpiryGuard` (Class) | `cls:org.apache.fineract.portfolio.client.service.DefaultCredentialExpiryGuard` |
| 6 | `NoOpCredentialExpiryGuard` (Class) | `cls:org.apache.fineract.portfolio.client.service.NoOpCredentialExpiryGuard` |
| 7 | `ClientIdentifierExpiryView` (Interface) | `intf:org.apache.fineract.portfolio.client.domain.ClientIdentifierExpiryView` |
| 8 | `ClientIdentifierRepository` (Interface) + `findActiveExpiryViewsByClientId` (Method) | `intf:...ClientIdentifierRepository`, `mtd:...ClientIdentifierRepository.findActiveExpiryViewsByClientId(:@Param("clientId")` |
| 9 | `CommandOriginContext` (Class) | `cls:org.apache.fineract.commands.context.CommandOriginContext` |
| 10 | `AbnkCredentialExpiryAutoConfiguration` (Class) | `cls:com.abnk.fineract.localization.identity.config.AbnkCredentialExpiryAutoConfiguration` |
| 11 | `CredentialExpiryProperties` (Class) | `cls:org.apache.fineract.infrastructure.core.config.CredentialExpiryProperties` |

### 4.2 fineract — edges found (call chain proves wiring and interception)

| Edge query | Result |
|---|---|
| `calls` from `DefaultCredentialExpiryGuard.check(:Long)` | `CommandOriginContext.isExempt`, **`ClientCredentialExpiryEvaluator.isExpired(:Long)`** |
| `calls` from `ClientCredentialExpiryEvaluator.isExpired(:Long)` | **`ClientIdentifierRepository.findActiveExpiryViewsByClientId`**, `CredentialExpiryProperties.getGraceDays/getDocumentTypes`, `DateUtils.getBusinessLocalDate`, `ClientIdentifierExpiryView.getDocumentTypeId/getExpiryDate/getStatus`, `isDocumentTypeIncluded` |
| `calledBy` `DefaultCredentialExpiryGuard.check(:Long)` | **`SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit/withdrawal/forceWithdrawal`**, **`LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepaymentWithChargeRefundChargeType`**, **`AccountTransfersWritePlatformServiceImpl.create`** (+ credential-expiry tests) |
| `calledBy` `ClientIdentifierRepository.findActiveExpiryViewsByClientId` | **`ClientCredentialExpiryEvaluator.isExpired(:Long)`** (+ determinism/fail-open/exemption tests) |

Chain confirmed in the graph: `savings/loan/transfer write service → CredentialExpiryGuard.check → ClientCredentialExpiryEvaluator.isExpired → ClientIdentifierRepository.findActiveExpiryViewsByClientId`.

### 4.3 abnk-system — 5 symbols found (`--snapshot f5504451-7ec4-4e55-b2a4-aeda720b8726`)

| # | Symbol (type) | Object id |
|---|---|---|
| 1 | `CredentialExpiredException` (Class) | `cls:ai.amazingbank.gateway.customer.CredentialExpiredException` |
| 2 | `CustomerChannelAdvice` (Class) | `cls:ai.amazingbank.gateway.customer.CustomerChannelAdvice` |
| 3 | `FineractClient` (Class) | `cls:ai.amazingbank.gateway.customer.FineractClient` |
| 4 | `TransferService` (Class) | `cls:ai.amazingbank.gateway.transfer.TransferService` |
| 5 | `SavingsController` (Class) | `cls:ai.amazingbank.gateway.customer.SavingsController` |

Gateway edges: `TransferService.transfer` → `ownershipThenExecute`, `replayFromFineract`, `cacheKey`; `TransferService.postTransaction` → `FineractClient.post(:String:ObjectNode)`; `CustomerChannelAdvice.credentialExpired(:CredentialExpiredException)` is present and exercised by `CredentialExpiryGatewayTest`.

---

## 5. Deviations / pitfalls hit (honest record)

1. **First import attempt was killed by the 120 s shell/tool timeout.** It was launched with `nohup … &`; the client process was terminated during `parse:java`, leaving server job `f6576791-a8bd-4e89-b66d-faa64508d192` at `upload:init` and snapshot `b2385002-…` in `importing`.
   - `POST /api/import/{jobId}/cancel` returned `{"ok":true,"status":"cancelling"}`, but the job could not reach a terminal state because no client was left to upload/commit.
   - A retry with the requested `--commit feature-user1-REQ-001` hit `409 JOB_CONFLICT` (the frozen prior job/snapshot for the same five-tuple). **Deviation:** the successful run used `--commit feature-user1-REQ-001@41d8938f7b01` (same branch pinned to the deployed HEAD) to obtain a distinct five-tuple. No product code or git history was touched.
2. **Zombie cleanup:** the stuck job was advanced with `POST /api/import/upload/{jobId}/commit` (empty `classFirstIds`/`events`) → it completed with the **inherited parent counts 49,695 / 238,116** (not a tiny graph), then the redundant snapshot `b2385002-…` was removed with `DELETE /api/snapshots/{id}` (HTTP 202, queued reclaim). After cleanup, fineract has exactly two complete snapshots: the S2 parent and the new `d23ce9b7`.
3. **Node 24 / better-sqlite3 ABI:** `aos import status|pause`, `aos snapshot delete` crash locally on the missing `better_sqlite3.node`. All job/snapshot control in this run used the server REST endpoints listed in §2.
4. **Build directories changed the bytecode cost.** S2 recorded zero `build/` dirs; S6/S7 left compiled test classes. `parse:bytecode` scanned them (1,226 non-fatal “file does not contain class …” warnings, 332 s). The import still produced expected deltas and no DDL/table change; removing `build/` before a reflow would cut several minutes.
5. **`changedFiles` is empty in the returned stats** even though `incremental: true` and the delta is correct; the actual file set is the one passed via `--files` and recorded in §3. Treat the CLI argument/git diff as authoritative for the file set.
6. **Cross-source default resolution:** after both incremental imports, a query **without** `--snapshot` resolved to the most recent complete snapshot across sources — the gateway snapshot `f5504451` (completed 14:38:28Z, newer than fineract `d23ce9b7` at 14:37:00Z). A fineract symbol queried without `--snapshot` therefore returned `[]` while the same query with `--snapshot d23ce9b7…` returned it. This is expected AOS “most recent complete snapshot” behaviour, not a missing object. Always pin `--snapshot` (as done in §4), or set the active source via `POST /api/snapshots/select`.
7. **Publication:** no resource-center endpoint is available from this environment. `S8-best-practices.md` is written as a publish-ready, self-contained bundle (8 entries, install/use instructions); actual resource-center upload remains a PM/portal action.

---

## 6. S8 gate self-check

- [x] Incremental import completed for **each** involved repo (`fineract`, `abnk-system`); new snapshots `status=complete` with counts consistent with parent inheritance (49,831 vs 49,695; 336 vs 326).
- [x] `--base` parent inheritance used for both repos; `--force` not used; no product code/history changed; nothing pushed/merged.
- [x] New-object sampling passed: **16 symbols** findable in the new snapshots (11 fineract + 5 gateway) and the guarded call chain is present as edges: write services → guard → evaluator → repository.
- [x] `S8-best-practices.md` contains **8** reusable, evidence-backed entries and is packaged for one-click publication.
- [x] Stage log S8 section updated (status/gate/artifacts incl. both new snapshot IDs); **no `signed_off_by`** written by the Worker.
