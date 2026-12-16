# S2 Graph Overview — Subdomain Graph Construction

> Requirement: **REQ-001** — Customer credential expiry interception
> Stage: **S2 (Knowledge Engineering / Subdomain Graph)**
> Worker: `worker_de_ids.s2_knowledge`  Generated: 2026-12-16T12:20Z
> AOS CLI: `0.1.0` (server mode). Snapshots are stored server-side under AOS, not in the requirement workspace.

## 1. Reuse-vs-Rebuild Decision

| Item | Decision | Reason |
|---|---|---|
| Primary repo `fineract` | **REUSE** snapshot `2586b612-f8b5-4458-912b-48f0bfae88be` | `status=complete`, clean (no prior-implementation contamination), built at `sourceVersion=head` for the current clean baseline HEAD `7b896ad631`, and coverage-adequate for every S1 target subdomain. No import was run. |
| Supplementary repo `abnk-system` (gateway) | **REUSE** snapshot `b30ea43d-cd7d-443a-964f-b41f896b0dec` | `status=complete`; covers the gateway classes cited by S1 items 02/05/08. Snapshot built 2026-12-12, newer than repo HEAD `ad5f828` (last commit 2026-11-17), so it is current. No import was run. |

No `aos import start` was executed. The fineract worktree is clean and contains **zero** `build/` directories (`find /home/user1/workspace/fineract -maxdepth 3 -type d -name build` → 0), so there is no stale compiled output in play.

## 2. Snapshot Statistics

### Primary — fineract
| Field | Value |
|---|---|
| Snapshot ID | `2586b612-f8b5-4458-912b-48f0bfae88be` |
| sourceId | `fineract` |
| sourceVersion | `head` (repo HEAD `7b896ad631`, worktree clean) |
| status | `complete` |
| Object count | **49,695** |
| Link count | **238,116** |
| Created / Completed | 2026-12-16T11:57:07Z / 2026-12-16T12:03:42Z |
| Reused | **yes** (no rebuild) |

Object totals (`aos count`, snapshot `2586b612`): Package 1154 · Class 8052 · Interface 918 · Method 39303 · Table 200 · Mapper 0 · Dependency 66 · Module 1 · Repository 1.

### Supplementary — abnk-system (gateway)
| Field | Value |
|---|---|
| Snapshot ID | `b30ea43d-cd7d-443a-964f-b41f896b0dec` |
| sourceId | `abnk-system` |
| sourceVersion | `head` (repo HEAD `ad5f828`, last commit 2026-11-17) |
| status | `complete` |
| Object count / Link count | **326 / 1191** |
| Created | 2026-12-12T15:08:38Z |
| Reused | **yes** (no rebuild) |

## 3. Repository List

| Repo | Path | Snapshot | Role in REQ-001 |
|---|---|---|---|
| `fineract` | `/home/user1/workspace/fineract` | `2586b612-…ae88be` | Core posting / domain layer: client identity, savings, loan, account transfer, charge, configuration, and the `custom/abnk` localization module. |
| `abnk-system` | `/home/user1/workspace/abnk-system` | `b30ea43d-…6b0dec` | Customer gateway layer (controllers/filters/error shaping) referenced by S1 items 02/05/08. |

## 4. Contamination Check (mandatory)

Evidence from `aos count` / `aos query` on snapshot `2586b612`:

| Probe | Result | Verdict |
|---|---|---|
| `Class name~=ClientCredential` | **0** | clean |
| `Table name~=ClientCredential` | **0** | clean |
| `Package name~=ClientCredential` | **0** | clean |
| `Class name~=CredentialExpiry` / `CredentialIntercept` / `ExpiryInterceptor` / `IdentityExpiry` / `DocumentExpiry` / `ExpiredDocument` | **0 / 0 / 0 / 0 / 0 / 0** | clean |
| `Class name~=ClientIdentifier` | 25 (real domain/handler/data/service classes, e.g. `ClientIdentifier`, `ClientIdentifierData`, `ClientIdentifierWritePlatformServiceJpaRepositoryImpl`) | present, legitimate |
| `Class name~=Localization` under `custom/abnk` | 2 (`AbnkLocalizationStarterMarker`, `AbnkLocalizationAutoConfiguration`) — matches repo (identity dir holds only `build.gradle`/`dependencies.gradle`) | present, legitimate |
| `Class filePath~=custom/abnk` | 2 | matches source exactly |

Conclusion: the baseline snapshot contains no classes/artifacts from a prior implementation of this feature. Existing `*Credential*` symbols (15 methods / 5 classes) are unrelated upstream items (SMTP/S3 credentials, auth `BadCredentialsExceptionMapper`), not feature contamination.

The only custom module beyond `custom/abnk` is `custom/acme` (21 classes, an existing example module), which is expected repo content, not feature contamination.

## 5. Subdomain Coverage Confirmation (real query counts)

All counts below were produced by `aos count` / `aos query` against snapshot `2586b612-f8b5-4458-912b-48f0bfae88be`. No values are estimated.

| S1 target subdomain | Coverage probe (actual AOS query) | Count | Covered |
|---|---|---|---|
| Customer / KYC identity | `Package name~=portfolio.client` | 15 | yes |
| | `Class name~=ClientIdentifier` | 25 | yes |
| | `Table name~=m_client` | 8 | yes |
| | `Table name~=m_client_identifier` | 1 | yes |
| Savings | `Package name~=portfolio.savings` | 20 | yes |
| | `Table name~=m_savings` | 11 | yes |
| | `Table name~=m_savings_account` | 7 | yes |
| | `Table name~=m_savings_account_transaction` | 1 | yes |
| Lending | `Package name~=portfolio.loanaccount` | 64 | yes |
| | `Table name~=m_loan` | 24 | yes |
| | `Table name~=m_loan_transaction` | 2 | yes |
| Accounts / Transfers | `Package name~=portfolio.account` | 20 | yes |
| | `Table name~=m_account_transfer` | 4 | yes |
| | `Table name~=m_account_transfer_transaction` | 1 | yes |
| Charge | `Package name~=portfolio.charge` | 10 | yes |
| | `Table name~=m_charge` | 1 | yes |
| Configuration / properties | `Package name~=infrastructure.configuration` | 9 | yes |
| | `Class name~=FineractProperties` | 61 | yes |
| Custom localization (`fineract/custom/abnk`) | `Package name~=com.abnk` | 1 | yes |
| | `Class name~=AbnkLocalization` | 2 | yes |
| | `Class filePath~=custom/abnk` | 2 | yes |
| **Mapper (MyBatis)** | `count Mapper` / `query Mapper` | **0** | N/A (see note) |

Key service classes confirmed present: `SavingsAccountWritePlatformServiceJpaRepositoryImpl` (2), `LoanWritePlatformServiceJpaRepositoryImpl` (3), `AccountTransfersWritePlatformServiceImpl` (1), `SavingsAccountPostInterestServiceImpl` (1), `ChargeWritePlatformServiceJpaRepositoryImpl` (1), `ClientIdentifierWritePlatformServiceJpaRepositoryImpl` (1).

**Mapper = 0 note (not fabricated, not a gap):** the fineract tree contains **no** `*Mapper.xml` (`find . -name "*Mapper.xml"` → 0); persistence is JPA/Spring-Data based, so AOS Mapper objects are legitimately zero. MyBatis Mapper coverage is therefore "not applicable" for this repo.

**Supplementary gateway coverage** (`aos count` on snapshot `b30ea43d`): `Package name~=gateway` = 7; classes present — `IdentityController` (2), `TransferController` (2), `TransferService` (1), `CustomerChannelAdvice` (1), `FineractClient` (1), `BoRouteFilter` (2), `SavingsController` (1).

## 6. Open Items

1. **Known historical gap — `m_client_identifier` table columns are incomplete in the ontology.** Actual `aos query Table --where "name=m_client_identifier"` returns 9 columns: `id, client_id, document_type_id, document_key, description, createdby_id, lastmodifiedby_id, created_date, lastmodified_date`. The columns `issuance_date` and `expiry_date` (and `status`, `active`) are **absent** from the Table object, even though the JPA entity `ClientIdentifier.java` maps them (`@Column(name="issuance_date")` line 59, `@Column(name="expiry_date")` line 62) and Liquibase changeset `fineract-provider/src/main/resources/db/changelog/tenant/parts/0248_add_dates_to_client_identifier.xml` adds them via `ALTER`. The AOS DDL parser appears to have ingested only the initial schema (`0001_initial_schema.xml`) and missed the later `ALTER TABLE`. S3/S5/S6 must treat the `Table.columns` for `m_client_identifier` as stale and rely on `ClientIdentifier.java` + changeset 0248 for the expiry/issuance/status fields. **Not invented or patched here; recorded as an open item.**
2. **Supplementary gateway snapshot is a separate source.** The primary graph is table-referenced to fineract snapshot `2586b612`; abnk-system snapshot `b30ea43d` is current (snapshot 2026-12-12 > last commit 2026-11-17) but is a distinct sourceId, so cross-repo links between gateway and fineract are not fused in a single snapshot. If S3 requires cross-repo link traversal, an aggregate import spanning both repos would be needed (not performed here to honor reuse-first).
3. No other coverage gaps identified for the S1 target subdomains.

## 7. S2 Gate Self-Check

- [x] Complete, coverage-adequate snapshot exists — existing `2586b612` reused; reuse-vs-rebuild decision recorded above; no needless rebuild.
- [x] `aos snapshot list` shows snapshot status `complete`.
- [x] Single-repo primary import not applicable to rebuild; supplementary multi-repo objects spot-checked non-zero (gateway packages/classes present).
- [x] Packages/tables/classes of all S1 subdomains imported with non-zero counts (Mapper N/A — repo has no MyBatis XML).
- [x] No build timeout/failure to record (no build run).
- [x] Contamination check passed (ClientCredential = 0; no feature classes).
- [x] Known DDL column gap documented honestly as an open item.
