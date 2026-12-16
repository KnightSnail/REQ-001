# S7 Deploy Ops Record — REQ-001 round r8

**Requirement**: `REQ-001`
**Deploy version**: `REQ-001-r8` (fineract) + `abnk-gateway:REQ-001-r8`
**Window (UTC)**: 2026-12-16 ~13:58 → ~14:18
**IRON GATE**: reused per PM decision **D21**; original explicit confirmation `user1` (method `ssh`)
**Method**: `$DEPLOY_METHOD` (SSH + docker compose; target `$DEPLOY_TARGET`)
**Outcome**: ✅ **Deployed; startup PASS; live smoke PASS for core + gateway-transfer scope; DB restored; rollback armed/not used**

> No real target address, SSH user, key path, or credential is written here; `<user>:<credential>` is a placeholder.

---

## 1. Baselines (re-verified)

| Repo | Branch | HEAD | Commits off baseline | Clean |
|------|--------|------|----------------------|-------|
| `fineract` | `feature-user1-REQ-001` | `41d8938f7b01025ee39b3abdc49cfd23cc86aea8` | 43 off `abnk/custom@7b896ad631` | yes |
| `abnk-system` | `feature-user1-REQ-001` | `ac09ccee66c5aabfdf07efe8e110312a65cb2c43` | 7 off `main@ad5f828` | yes |

No drift. D20 fix in `SynchronousCommandProcessingService` removes the `setIdempotencyKey(null)` branch (audit row keeps a non-null key).

---

## 2. Build & image artifacts (off-host build → ship → host image)

| Artifact | Source | SHA-256 |
|----------|--------|---------|
| `fineract-provider.war` (`:fineract-war:war`) | `41d8938f7b01` | `830c64f9e2c421c239a7188762010eeca2bed8c9bb73cb30bf097ed508f81dd5` (remote matched) |
| gateway jar (`bootJar`) | `ac09ccee66c5` | `fe40ab16f5f211eff169ca1231ec16b9b7227f06615ee9ff1ae350bf6fdeeedc` (remote matched) |

| Image | Image ID | Created (UTC) |
|-------|----------|--------------|
| `abnk-fineract:REQ-001-r8` | `sha256:8c049caa5d6f73409dc8ffc3aebf6ce613179d344337f88380ba92e80331cc37` | 2026-12-16T14:09:09Z |
| `abnk-gateway:REQ-001-r8` | `sha256:741d7b7ace6095717db9fb767b9f06b8e12c6dea73cb3c198edb321ee1e05147` | tag applied over unchanged runtime+jar (identical layers to r7) |

Commands (summary):
```
# off-host
cd <fineract> && JAVA_HOME=<jdk25> ./gradlew --no-daemon :fineract-war:war
cd <abnk-system>/channels/gateway && JAVA_HOME=<jdk25> ./gradlew --no-daemon bootJar
# ship to target
scp fineract-provider.war  $DEPLOY_TARGET:/root/deploy/fineract-provider.war
scp abnk-gateway-*.jar     $DEPLOY_TARGET:/root/deploy/req001-r8-gateway/app.jar
# on target
docker build -f /root/source/abnk-system/deploy/prod/Dockerfile.fineract -t abnk-fineract:REQ-001-r8 /root/deploy
docker build -f /root/deploy/req001-r8-gateway/Dockerfile -t abnk-gateway:REQ-001-r8 /root/deploy/req001-r8-gateway
```

---

## 3. Configuration applied

Pre-change backups (before edits):
`/root/deploy/req001-r8-backup/{.env,compose-abnk-prod.yaml,fineract-provider.war}.before-r8.20261216220844`

- `.env`: `ABNK_FINERACT_IMAGE=abnk-fineract:REQ-001-r8`, `ABNK_GATEWAY_IMAGE=abnk-gateway:REQ-001-r8`; stale inert `ABNK_CUSTOMERCREDENTIALEXPIRY_*` keys removed.
- `compose-abnk-prod.yaml` → `abnk-fineract.environment`:
  ```yaml
  SPRING_APPLICATION_JSON: '{"abnk":{"credential-expiry":{"enabled":true,"grace-days":0,"document-types":[]}}}'
  ```
- `docker compose ... config --quiet` → `COMPOSE_OK`.
- For AC-07.1 the mapping was temporarily changed to `"enabled":false` and restored to `true`; health checked after each restart.

---

## 4. Deploy execution & health

| Time (UTC) | Action | Result |
|------------|--------|--------|
| 14:09:09 | fineract r8 image built | `8c049caa…` |
| 14:09:37 | compose recreate fineract+gateway | gateway r8 healthy |
| ~14:10 | fineract ready | healthy |
| 14:10:39 | in-container health | **200** `{"status":"UP"}` |
| ~14:11–14:15 | smoke matrix | see §5 |
| 14:14–14:15 | feature-off/on restarts | healthy, health 200 both |
| 14:15:13 | final fineract start (enabled=true) | healthy, health 200 |
| 14:16–14:18 | cleanup + verification | counts/balances baseline |

Only `abnk-fineract` and `abnk-gateway` recreated; `abnk-pg-platform` and the other six containers untouched.

---

## 5. Live smoke commands & raw results

Base: `http://localhost:8080/fineract-provider/api/v1` inside `abnk-fineract`;
headers `-u <user>:<credential>`, `Fineract-Platform-TenantId: default`, `Content-Type: application/json`.

```text
# blocking cases, each run twice: without Idempotency-Key, then with explicit key
POST /savingsaccounts/2/transactions?command=deposit            -> 403 (no hdr) / 403 (key r8-dep-key-001)
POST /savingsaccounts/2/transactions?command=withdrawal         -> 403 (no hdr) / 403 (key r8-wd-key-001)
POST /savingsaccounts/2/transactions?command=force-withdrawal   -> 403 (no hdr) / 403 (key r8-fwd-key-001)
POST /loans/2/transactions?command=repayment                    -> 403 (no hdr) / 403 (key r8-rep-key-001)
POST /accounttransfers (2 -> 3)                                 -> 403 (no hdr) / 403 (key r8-trf-key-001)
# body in all ten: httpStatusCode 403, userMessageGlobalisationCode error.msg.client.credential.expired

POST /savingsaccounts/3/transactions?command=deposit    -> 200 (resourceId 30, +10)
POST /savingsaccounts/3/transactions?command=withdrawal -> 200 (resourceId 31, -5)
POST /loans/3/transactions?command=repayment (date 16 Dec) -> 200 (resourceId 6, -10 outstanding)
POST /accounttransfers (3 -> 1)                          -> 200 (transfer id 3, -5/+5)
POST /savingsaccounts/2?command=postInterest             -> 200 (no txn; zero accrued)
POST /charges (savings fee)                              -> 200 (charge id 1)
POST /savingsaccounts/2/charges (chargeId 1)             -> 200 (account-charge id 1)
POST /savingsaccounts/2/charges/1?command=paycharge      -> 200 (savings txn id 34, type 7, amount 1)
```

### Idempotency-key (D20) evidence (captured before cleanup)
`m_portfolio_command_source` ids **146–155**, all created by the ten blocked requests:

- `idempotency_key` non-null on **10/10** (UUID length 36 for no-header cases; explicit keys `r8-*-key-001` for the others; all ≤ 50).
- `status = 5` (ERROR); `result` contains `httpStatusCode=403` + `error.msg.client.credential.expired`.
- `select count(*) ... where id>143 and idempotency_key is null` → **0**.
- No blocking request returned 5xx (contrast with r7's 500).

### Gateway (inside `abnk-gateway` container, HS256 customer JWT minted with the deployed secret, sub=client 1)
```text
POST http://localhost:8080/abnk/api/v1/accounts/1/transfer  -> 403
body = {"developerMessage":"The client credential required for this command has expired.",
        "httpStatusCode":"403","defaultUserMessage":"...","userMessageGlobalisationCode":"error.msg.client.credential.expired"}
POST http://localhost:8080/abnk/api/v1/savings {productId:1,...} -> 404 {"message":"定期产品不存在"}
```
Transfer 403 pass-through verified (not 400/502). FD-funding NOT-LIVE-VERIFIED: no fixed-deposit product exists (`/fixeddepositproducts` = `[]`), so the request stops at product lookup.

### Feature toggle (AC-07.1)
```text
enabled=false -> restart -> health 200 -> expired deposit = 200 (resourceId 35, not blocked)
enabled=true  -> restart -> health 200 -> expired deposit = 403 (credential expired)
```

### Idempotency replay
```text
same Idempotency-Key r8-dep-key-001 repeated -> 403, same error.msg.client.credential.expired body (no 5xx)
```

---

## 6. DB before/after (cleanup verified)

| Metric | Pre-smoke | After smoke | Final |
|--------|-----------|-------------|-------|
| `m_savings_account_transaction` | 21 | 27 | **21** |
| `m_loan_transaction` | 2 | 3 | **2** |
| `m_payment_detail` | 25 | 29 | **25** |
| `m_client_identifier` | 4 | 4 | **4** |
| `m_portfolio_command_source` | 114 (max 143) | 137 | **114 (max 143)** |
| `m_command` | 2 | 2 | **2** |
| `m_account_transfer_details` / `_transaction` | 0 / 0 | 1 / 1 | **0 / 0** |
| `m_savings_account_charge` / `m_charge` | 0 / 0 | 1 / 1 | **0 / 0** |
| balances acct 1/2/3/4 | 7985 / 110 / 320 / 15 | 7990 / 110 / 320 / 15 | **7985 / 110 / 320 / 15** |
| loan 2 / loan 3 outstanding | 0 / 1035.28 | 0 / 1025.28 | **0 / 1035.28** |
| loan 3 installment-1 interest completed | 0 | 10 | **0** |

Cleanup deleted savings txns 30–35, loan txn 6, payment details 35/36/38/39, transfer rows, test charge definition + account charge, and all command-source rows created this round (including the ten D20 evidence rows), then restored balances/derived totals and the loan schedule. Verified final counts equal the pre-smoke baseline.

---

## 7. Rollback

- **Status: armed, not used.** Startup and all executed smoke cases passed; no 5xx.
- Rolling back (if ever needed): restore `.env` + `compose-abnk-prod.yaml` + WAR from `/root/deploy/req001-r8-backup/*.before-r8.20261216220844`, then `docker compose ... up -d abnk-fineract abnk-gateway`.
- `abnk-fineract:REQ-001-r2` (`sha256:30abf53f15dac8ceb12a927867531462e6c83689791e1561ecd5df9734dd4da7`) and `abnk-gateway:0.1.5` remain available. No DB migration to undo.
- Current: `abnk-fineract:REQ-001-r8` + `abnk-gateway:REQ-001-r8`, healthy, health 200 UP, feature enabled.

---

## 8. Honest limitations

- **TC-13 three-end not fully satisfied**: core fineract + gateway-transfer verified; **mweb** (`abnk-mweb:1.0.1`) and **backoffice** (`abnk-bo:0.1.3`) predate the change and were not rebuilt/verified.
- **Group/GL fail-open**: NOT-LIVE-VERIFIED (no fixture).
- **Gateway FD-funding**: NOT-LIVE-VERIFIED (no fixed-deposit product; 404 before guard).
- **Interest posting**: 200 and not intercepted, but no posting row (zero accrued interest).
- **Test debt**: old `CredentialExpiryIdempotencyTest` first case still asserts the superseded null-release inline (S6 flagged); rewrite at next S5 boundary.
