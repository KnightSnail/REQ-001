# AmazingBank — Release Notes

**Requirement**: `REQ-001` — Customer credential (identity-document) expiry interception
**Version**: `REQ-001-r8` (deploy round; r7 burned after its defect roll-back)
**Gateway image**: `abnk-gateway:REQ-001-r8`
**Date**: 2026-12-16
**Status**: ✅ **Deployed and live-smoked — gate PASS with documented live-verification limitations** (see §11)
**Branch**: `feature-user1-REQ-001` (fineract + abnk-system)
**Target**: `$DEPLOY_TARGET` (resolved privately from `deploy-target.json`; never printed in this artifact)
**Deploy method**: `$DEPLOY_METHOD` (SSH + docker compose per private `deploy-config.json`)
**IRON GATE**: reused for r8 per PM decision **D21** (same requirement/scope/target/method; only the defect fix differs). Original explicit confirmation: `user1`, method `ssh`.

> Public-safe: no real target address, SSH user, key path, or credential appears here. Commands use `$DEPLOY_TARGET` / `$DEPLOY_METHOD` and `<user>:<credential>` placeholders.

---

## 1. Baseline Information

| Repo | Deploy baseline (dev-branch HEAD) | Commits vs baseline | Worktree |
|------|-----------------------------------|---------------------|----------|
| `fineract` | `41d8938f7b01025ee39b3abdc49cfd23cc86aea8` (`41d8938f7b01`) | 43 commits off `abnk/custom@7b896ad631` | clean |
| `abnk-system` | `ac09ccee66c5aabfdf07efe8e110312a65cb2c43` (`ac09ccee66c5`) | 7 commits off `main@ad5f828` | clean |

Re-verified at Phase B start; no drift. Only these commits were built and deployed.

---

## 2. Sensitive-Information Audit

| Check | Scope | Result |
|-------|-------|--------|
| Targeted scan for target address, SSH key path/user fields, credential/secret tokens, literal basic-auth principal | Public REQ-001 artifacts (S1–S7, redline), private JSON excluded | **0 hits** |
| Exact action audit pattern (IPv4 shape / remote-shell / credential keyword / private-key header) | Same, S4 section-number headings filtered as known false positives | **0 real hits** |
| Phase-B re-audit after rebuilding artifacts | Same | **PASS** |

Earlier in this requirement one regenerated S3 working copy (`regen-S3-alink/S3-impact-B.md`) had a literal demo basic-auth principal; it was replaced with `<fineract-user>:<credential>` during the r7 round and the re-audit is clean. No infrastructure secret and no target credential is present in any public artifact.

---

## 3. Changes (r8 = r7 feature + D20 defect fix)

- **Feature (fineract core/provider/custom-abnk identity)** — deterministic read-only `ClientCredentialExpiryEvaluator` over a narrow projection (`identifierId, documentTypeId, expiryDate, status`; JPQL alias `identifierId`, not reserved `id`); `CredentialExpiryGuard` SPI with default/no-op impls; `ClientCredentialExpiredException` + `@Provider` mapper → **HTTP 403** with top-level `userMessageGlobalisationCode = error.msg.client.credential.expired` and a generic non-PII message; guard wired into savings deposit/withdrawal/force-withdrawal, loan repayment and savings-source account transfers **after assembly, before the first business write**; interest/charge posting, `/batch`, bulk import/listener and GLIM repayment exempt; `CommandOriginContext` exemption carrier cleared in `finally`; independent auto-configuration bound to `abnk.credential-expiry.*`.
- **Gateway (abnk-system)** — shared 403 predicate; `TransferService` passes the downstream 403 body through verbatim for this code; FD-funding withdrawal surfaces a dedicated gateway exception mapped by `CustomerChannelAdvice` to 403 with the same body; all other error mappings unchanged.
- **D20 defect fix (the r7 blocker)** — `SynchronousCommandProcessingService.persistFinalErrorResult` no longer calls `setIdempotencyKey(null)` for `ClientCredentialExpiredException`. The audit row keeps a **non-null** idempotency key (UUID when no client header, or the client-supplied key), so the live `m_portfolio_command_source.idempotency_key NOT NULL` constraint is satisfied and the blocked flow returns **403 instead of 500**. No schema/Liquibase change. Unit coverage: `CredentialExpiryAuditKeyRetentionTest` (real `persistFinalErrorResult`, non-null retention). S6: **109/109** tests pass.

---

## 4. Configuration Keys and Defaults (live mapping)

| Key | Type | Default | r8 live value |
|-----|------|---------|---------------|
| `abnk.credential-expiry.enabled` | boolean | `true` | `true` |
| `abnk.credential-expiry.grace-days` | int | `0` | `0` |
| `abnk.credential-expiry.document-types` | `List<Integer>` | empty = all | `[]` |

Explicit mapping in `compose-abnk-prod.yaml` on `abnk-fineract` (resolves Phase A risk R-1):

```yaml
SPRING_APPLICATION_JSON: '{"abnk":{"credential-expiry":{"enabled":true,"grace-days":0,"document-types":[]}}}'
```

The three stale inert `ABNK_CUSTOMERCREDENTIALEXPIRY_*` keys were removed from `.env`. For AC-07.1 the same mapping was toggled to `"enabled":false` (restart), tested, then restored to `true` (restart); health verified after each restart.

---

## 5. Migrations / Data

- **No migration.** Deploy diff has no Liquibase/SQL/DDL/config-file change; `m_client_identifier` already has `issuance_date`/`expiry_date`; no backfill/seed. Blocked requests persist zero business rows (one audit row).
- The D20 fix is code-only and avoids writing NULL into `m_portfolio_command_source.idempotency_key`.

---

## 6. Build & Deploy Artifacts

| Artifact | Source | Digest |
|----------|--------|--------|
| `fineract-provider.war` (`:fineract-war:war`, JDK 25 / Gradle 9.7.1) | `41d8938f7b01` | sha256 `830c64f9e2c421c239a7188762010eeca2bed8c9bb73cb30bf097ed508f81dd5` |
| gateway jar (`./gradlew bootJar`) | `ac09ccee66c5` | sha256 `fe40ab16f5f211eff169ca1231ec16b9b7227f06615ee9ff1ae350bf6fdeeedc` |
| `abnk-fineract:REQ-001-r8` | WAR above | image id `sha256:8c049caa5d6f73409dc8ffc3aebf6ce613179d344337f88380ba92e80331cc37` |
| `abnk-gateway:REQ-001-r8` | jar above | image id `sha256:741d7b7ace6095717db9fb767b9f06b8e12c6dea73cb3c198edb321ee1e05147` |

Builds ran off-host (no JDK/Gradle on the target), artifacts were shipped (remote SHA-256 matched), then images were assembled on the target. Only `abnk-fineract` and `abnk-gateway` were recreated; PostgreSQL and the other six containers were untouched.

---

## 7. Startup Gate (PASS)

- `abnk-fineract:REQ-001-r8` → **healthy**; in-container `GET /fineract-provider/actuator/health` → **HTTP 200** `{"groups":["liveness","readiness"],"status":"UP"}` with the feature **enabled**.
- No JPQL/EclipseLink parse or alias exception; the reserved-word `id` failure mode of an earlier round is not present.
- `abnk-gateway:REQ-001-r8` → **healthy**.

---

## 8. Live Smoke Matrix (raw HTTP, executed 2026-12-16)

Fixtures: business date `2026-12-15`; expired customer `client 2` / savings `account 2`; valid customer `client 3` / savings `account 3` / active loan `loan 3`; gateway customer subject `client 1` (expired) owning accounts 1 and 4. Blocking cases were run **twice**: without an `Idempotency-Key` header and with an explicit header.

| # | Case | No-header | Explicit key | Body / effect |
|---|------|-----------|--------------|---------------|
| a | Expired savings **deposit** | **403** | **403** | top-level `error.msg.client.credential.expired`; zero savings txns; balance unchanged |
| b | Expired savings **withdrawal** | **403** | **403** | same code; zero txns; balance unchanged |
| c | Expired savings **force-withdrawal** | **403** | **403** | same code; zero txns; balance unchanged |
| d | Expired **loan repayment** (`loan 2`) | **403** | **403** | same code; zero loan txns; outstanding unchanged |
| e | Expired **account transfer** (2→3) | **403** | **403** | same code; zero transfer rows; both balances unchanged |
| f | Valid customer: deposit / withdrawal / repayment / transfer | **200 / 200 / 200 / 200** | — | all persisted; balances moved as expected (see §9) |
| g1 | Expired customer **interest posting** (`postInterest`) | **200** | — | not intercepted; no posting row because accrued interest for the account was zero |
| g2 | Expired customer **fee posting** (charge applied + `paycharge`) | **200** | — | not intercepted; savings txn created (type 7, amount 1) |
| h | Group/GL fail-open | — | — | **NOT-LIVE-VERIFIED** — no group/GL fixture exists; no fixture created |
| i1 | Gateway **transfer** (expired client) | **403** | — | same body/code passed through (not 400/502) |
| i2 | Gateway **FD-funding withdrawal** | — | — | **NOT-LIVE-VERIFIED** — no fixed-deposit product exists (`/fixeddepositproducts` = `[]`); the endpoint returns 404 “product not found” before the withdrawal guard |
| j | Feature-off → deposit, then restore → deposit | OFF **200**, ON **403** | — | AC-07.1 live: disabled did not block; restored to enabled and blocked again; health 200 both times |
| k | Idempotency replay (same key as an earlier blocked deposit) | **403** | — | same 403 body replayed; **no 5xx** |

### Idempotency-key / audit-row evidence (D20)
Ten blocked requests produced ten `m_portfolio_command_source` rows (ids 146–155):

- `idempotency_key` was **non-null on every row** (no-header cases got 36-char UUIDs; explicit-key cases kept the supplied key), length 13–36 ≤ 50.
- Every row had `status = 5` (ERROR) and a result payload containing `httpStatusCode=403` + `userMessageGlobalisationCode=error.msg.client.credential.expired`.
- Query `count(*) where id>143 and idempotency_key is null` → **0**.
- No HTTP 5xx was returned by any blocking case.

The audit rows were captured as evidence and then removed by cleanup (§10) to restore the pre-smoke DB state.

### Zero-write / balance evidence (blocked flows)
`savings_txn` 21→21, `loan_txn` 2→2, `payment_detail` 25→25, `account_transfer_details` 0→0, and balances `acct2=110`, `acct3=320`, `loan2 outstanding=0` remained unchanged across the ten blocked requests.

---

## 9. Valid-Customer Movements (before cleanup)

| Flow | HTTP | Effect |
|------|------|--------|
| deposit account 3 +10 | 200 | resource id 30; balance 320→330 |
| withdrawal account 3 −5 | 200 | resource id 31; balance 330→325 |
| loan 3 repayment 10 | 200 | loan txn 6; outstanding 1035.28→1025.28 |
| transfer account 3 → account 1, 5 | 200 | transfer id 3; acct3 −5, acct1 +5 |

All rows were later removed and derived values restored (§10).

---

## 10. Cleanup — DB restored to pre-smoke baseline

| Metric | Pre-smoke (this round) | Final | 
|--------|------------------------|-------|
| `m_savings_account_transaction` | 21 | **21** |
| `m_loan_transaction` | 2 | **2** |
| `m_payment_detail` | 25 | **25** |
| `m_client_identifier` | 4 | **4** |
| `m_portfolio_command_source` | 114 (max id 143) | **114 (max id 143)** |
| `m_command` | 2 | **2** |
| `m_account_transfer_details` / `_transaction` | 0 / 0 | **0 / 0** |
| `m_savings_account_charge` / `m_charge` | 0 / 0 | **0 / 0** |
| balances acct 1/2/3/4 | 7985 / 110 / 320 / 15 | **7985 / 110 / 320 / 15** |
| loan 2 / loan 3 outstanding | 0 / 1035.28 | **0 / 1035.28** |
| loan 3 schedule installment-1 interest completed | 0 | **0** |

Cleanup removed this round's savings txns (ids 30–35), loan txn 6, payment details 35/36/38/39, transfer rows, the test charge definition + account charge, 23 command-source rows (valid flows, toggles, and the 10 blocked audit rows), and restored balances/derived totals and the loan schedule. No product/office/seed data was altered.

---

## 11. Limitations / Honest Caliber

- **Three-end TC-13 is NOT fully satisfied.** Only the **core fineract** and the **gateway transfer** path were exercised. **mweb** and **backoffice** images (`abnk-mweb:1.0.1`, `abnk-bo:0.1.3`) predate this change and were **not** rebuilt; no UI prompt/document-update or backoffice-handling end was verified.
- **Group/GL fail-open (case h)**: NOT-LIVE-VERIFIED — no group/GL fixture exists. D13 fail-open is covered by unit tests only.
- **Gateway FD-funding (case i2)**: NOT-LIVE-VERIFIED — no fixed-deposit product exists; the request stops at 404 product lookup before the withdrawal guard. Gateway **transfer** 403 pass-through was verified live.
- **Interest posting (g1)**: returned 200 and was not intercepted, but no posting row was created because the account had zero accrued interest.
- **Test debt (not a product defect)**: S6 flags the old `CredentialExpiryIdempotencyTest` first case as stale (asserts the superseded null-release inline). It should be rewritten/removed at the next S5 boundary.

---

## 12. Rollback

- **Armed, NOT used.** r8 startup and all executed smoke cases passed.
- Previous rollback-able image `abnk-fineract:REQ-001-r2` (sha `30abf53f…4da7`) and `abnk-gateway:0.1.5` remain on the host.
- Pre-change backups: `/root/deploy/req001-r8-backup/{.env,compose-abnk-prod.yaml,fineract-provider.war}.before-r8.20261216220844`.
- No DB migration was applied, so a rollback is image + `.env`/compose revert + recreate; the DB needs no schema undo.
- Current running state: `abnk-fineract:REQ-001-r8` + `abnk-gateway:REQ-001-r8`, both healthy, in-container health 200 UP, feature enabled.

---

## 13. Verification Summary

| Check | Status |
|-------|--------|
| Sensitive-info audit (public artifacts) | ✅ PASS |
| S6 regression gate | ✅ PASS (109/109) |
| Builds/shipping (off-host) | ✅ WAR + jar shipped, SHA matched |
| Startup with feature enabled | ✅ healthy, health 200, no alias error |
| Expired: deposit/withdrawal/force-withdrawal/repayment/transfer (no header + explicit key) | ✅ 403 × 10, code correct, no 5xx |
| Audit row keeps non-null idempotency key | ✅ 10/10 rows non-null (D20) |
| Zero business rows + balances unchanged on block | ✅ |
| Valid customer four flows | ✅ 200 × 4 |
| Interest / charge posting not intercepted | ✅ 200; charge posting row created |
| Feature-off / feature-on toggle | ✅ 200 then 403; health verified |
| Idempotency replay | ✅ 403 same body, no 5xx |
| Gateway transfer 403 pass-through | ✅ 403 same body |
| Group/GL fail-open | ⚠️ NOT-LIVE-VERIFIED |
| Gateway FD-funding 403 pass-through | ⚠️ NOT-LIVE-VERIFIED (no FD product) |
| mweb / backoffice three-end | ⚠️ NOT covered (images predate change) |
| DB restored to pre-smoke counts/balances | ✅ |

**Gate outcome: PASS for the deployed core + gateway-transfer scope**, with the explicit live-verification limitations above. Human sign-off is recorded by the PM (not written by this worker).

---

## 14. Artifacts

- This Release Note: `.asdm/workspace/REQ-001/S7-release-note.md`
- Deploy Ops Record: `.asdm/workspace/REQ-001/S7-deploy-ops-record.md`
- Stage log: `.asdm/workspace/REQ-001/stage-gate-log.json` (S7 section)
