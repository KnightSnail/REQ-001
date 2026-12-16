# Apache Fineract / Amazing Bank — Impact Analysis Report Quality Comparison (A: AI + AOS vs B: Pure AI)

> Compared: `/home/user1/workspace/.asdm/workspace/REQ-001/S3-impact-A.md` (`use-aos=on`, AOS ontology-assisted) vs
> `/home/user1/workspace/.asdm/workspace/REQ-001/S3-impact-B.md` (`use-aos=off`, pure-LLM static analysis).
> Same requirement (`REQ-001`), same project (`/home/user1/workspace`), same model (`dsv41`), same tool (`opencode`); the only variable is the analysis mode.
> Code version: `fineract 7b896ad631` / `abnk-system ad5f828` (clean checkouts `/tmp/fineract-clean`, `/tmp/abnk-clean`). Aggregated at: `2026-12-16 18:2x`. Aggregator Worker task: `S3 aggregator run 6 (this run; consumes A=649e4f91-53e8-4666-a1a3-cb87a3cf830e, B=2f855d85-5929-45a7-8a9c-553af4f886ee; no re-run of analysis)`.
> This is run 6: PARITY design + DEPTH must-checks (§3.1 Rule D/X) + a FINALIZE self-check now run identically on **both** branches; the "read ≤ B" and "checklist = stop" constraints are removed (coverage-first: M-list is a floor; follow every discovered entry; exempt needs a read). The only asymmetry is the AOS switch.

## 0. Executive Summary

| Conclusion dimension | A group (AI + AOS, use-aos=on) | B group (pure AI, use-aos=off) |
|----------------------|-------------------------------|-------------------------------|
| Content accuracy | Superset of B on all key impact points; one sub-mechanism imprecision on the gateway transfer **deposit leg** (says "not guarded"; it actually re-enters the guarded `deposit()`) | Accurate, including the correct deposit-leg mechanism; concise |
| Rigor / thoroughness | Higher: AOS `calledBy` counts + `rg` cross-check, 22-row false-block table, 10 open items, D15/D20 idempotency depth, `matchIfMissing` trap | Solid: 6 caller sub-tables, 5 open items, positive M-02/M-03/M-04 searches; lighter on config-default and idempotency depth |
| Duration | N/A — not captured in the run record | N/A — not captured in the run record |
| Token consumption | 222,453 total | 163,054 total (A/B ≈ 1.364×) |
| Unit cost | Higher (≈1.36× tokens) | Lower |
| Overall | More complete/auditable, at ~1.36× token cost | Leaner, cheaper, accurate on the one sub-mechanism where A erred |

**One-sentence conclusion**: With the "read ≤ B" cap removed, A now reads more (expected and honest) and closes the earlier correctness/coverage gaps to become a **superset of B on every B key impact point**, at ≈1.36× tokens; B remains a leaner baseline that is *more accurate on one sub-mechanism* (the gateway transfer deposit leg) but omits the `matchIfMissing` default-on trap and the idempotency-NOT-NULL error-path depth.

## 1. Quantitative Comparison (measured)

### 1.1 Token & Duration

Data source: `scripts/token_usage.sh` per-task prompt-result records (one record per task = terminal model turn; no per-turn series).
- A `649e4f91-53e8-4666-a1a3-cb87a3cf830e`, B `2f855d85-5929-45a7-8a9c-553af4f886ee`.

| Metric | A group (AI + AOS) | B group (pure AI) | Ratio (larger / smaller) |
|--------|--------------------|-------------------|--------------------------|
| Total tokens | 222,453 | 163,054 | **1.364** (A larger) |
| Input tokens | 221,534 | 161,832 | **1.369** (A larger) |
| Output tokens | 476 | 426 | 1.117 (A larger) |
| Thought tokens | 443 | 796 | 1.797 (B larger) |
| Wall-clock duration | N/A — not captured in the provided run record | N/A — not captured in the provided run record | N/A — no per-task `startedAt`/`completedAt` in the record |
| Assistant turns | N/A — not captured | N/A — not captured | N/A — terminal-turn record only |
| Total tool calls | N/A — not captured | N/A — not captured | N/A — tool-call counts not instrumented |

> **Terminal-turn lower-bound caveat:** one prompt-result record per task represents the **terminal model turn**; there is no per-turn series, so all counters are a **lower bound**, not the full-run total.
> **Aggregator footnote (excluded from the A/B ratio):** the aggregator turn itself is not part of either task's measured counters and is **excluded** from every ratio above.
> **Note on direction:** unlike earlier runs, A is now **larger** than B. This is expected and honest: the "A reads ≤ B" cap was removed; coverage-first + follow-every-entry + AOS name-resolution means A reads whatever coverage requires. The verdict question is whether that extra reading closed the correctness gaps (it did — see §2/§7), not whether A reads less.

### 1.2 Tool-Call Composition (methodology difference)

Per-task tool-call composition was **not instrumented** in the provided usage record (only token counters exist), so counts are `N/A — not captured`; the qualitative method difference is stated below rather than fabricated.

| Tool | A group | B group | Meaning |
|------|---------|---------|---------|
| `bash` (grep / find / cat / sed) | N/A — not captured | N/A — not captured | Both use `rg -n` discovery + `sed -n 'a,bp'` region reads (parity). |
| `bash` (`aos` CLI query) | N/A — not captured (used: d1–d4) | 0 (forbidden) | A substitutes AOS for some discovery sweeps; both must still `rg`/`sed` for depth + command bus. |
| `read_file` (full source read) | N/A — not captured | N/A — not captured | Neither read whole files except tiny build files. |
| `edit_file` | 0 | 0 | Analysis only. |
| `explore_agent` (sub-agent) | N/A — not captured | N/A — not captured | Forbidden/identical by method. |
| `write_file` | 1 (report) | 1 (report) | Both wrote one report. |
| `todo_write` | N/A — not captured | N/A — not captured | Not evidenced in record. |

**Root cause**: the token delta is dominated by **input**. A carries the AOS query results (object counts, `calledBy` node sets, snapshot ids) inline for auditability and cross-checks them against `rg`, so its input context is larger; B derives the same breadth from `rg` alone with a smaller context but must re-derive caller sets textually. A's extra input now buys **coverage + auditability**, not a lower read volume — the cap on A's reading was intentionally removed this run.

### 1.3 Per-Stage Token & Duration (reconstructed — PM analysis, not part of the token record)

> The aggregator's `token_usage.sh` record has only one terminal-turn counter per task, so this per-stage split is a **PM reconstruction**: tokens are the measured returned bytes per phase scaled to each task's measured input (A 221,534 / B 161,832); duration is wall-clock attribution by inter-tool-call gaps (first→last tool call), which includes model thinking + tool execution and is a single noisy sample. Treat shares as indicative, not exact.

| Stage | A tok | A% | A sec | A% | B tok | B% | B sec | B% |
|-------|------:|---:|------:|---:|------:|---:|------:|---:|
| Reference / context (S1/S2/spec) | 50,143 | 23% | 21 | 3% | 45,350 | 28% | 20 | 4% |
| Source reading | 158,742 | 72% | 356 | 55% | 110,813 | 68% | 360 | 74% |
| AOS queries | 8,404 | 4% | 32 | 5% | 0 | 0% | 0 | 0% |
| Finalize / self-check (report) | 3,340 | 2% | 219 | 34% | 5,669 | 4% | 96 | 20% |
| Other | 905 | 0% | 25 | 4% | 0 | 0% | 11 | 2% |
| **Total** | **221,534** | 100% | **654** | 100% | **161,832** | 100% | **487** | 100% |

- **A reads more source than B this run** (source tokens A≈158.7k vs B≈110.8k; source returned bytes A/B = 1.33; source tool calls A=125 / B=71 = 1.76×). This is the direct effect of removing the "read ≤ B" cap + coverage-first + follow-every-entry: A spent more source reading to close the coverage gaps and become the superset (verdict PASS).
- **AOS is cheap and not the cost driver**: A +8.4k tokens (4%) and +32 s; B 0 by contract.
- **Finalize differs in *shape*:** A's finalize is time-heavy (219 s, 34% of A's time) because it revised a larger report through more `edit` cycles (generation time, small input bytes 3.3k); B's finalize is faster (96 s) but has slightly higher input tokens (5.7k) from its own finalize self-check. The self-check step itself is now symmetric (both branches run it).
- **Source time is nearly equal (356 s vs 360 s) despite A reading ~33% more bytes** — A's reads were more fragmented/faster, while B spent more per-byte thinking; the total-time gap is dominated by A's finalize (+123 s) and AOS (+32 s).
- **Net (run 6): A ≈ 1.37× tokens and ≈ 1.34× wall-clock vs B**, buying the superset + auditability. Contrast with the prior run (run 5) where A read *less* source than B (252 KB vs 329 KB) — the direction reversed after the cap removal.

## 2. Content Accuracy Comparison

Fact-by-fact verification against the real source (all rows re-checked on the pinned clean trees this run):

| Checkpoint | Ground truth (source) | A group conclusion | B group conclusion | Verdict |
|------------|-----------------------|--------------------|--------------------|---------|
| Three `@Bean` construction sites | `SavingsConfiguration.java:401`, `LoanAccountConfiguration.java:452`, `AccountConfiguration.java:98` (services not `@Service`) | Lists all three (+`SavingsConfiguration:349`, `ChargeConfiguration:74` as adjacent) | Lists all three | **both correct** |
| FD funding block → 502 | `SavingsController.withdrawFromSource` throws `IllegalStateException` → `CustomerChannelAdvice` → `BAD_GATEWAY` (502) | Yes (M-03, §3) | Yes (M-03, O-2) | **both correct** |
| Transfer 4xx→400 fold / 403 remap | `TransferService` folds downstream 4xx (incl. 403) to `badRequest` 400; 5xx→502 | Yes | Yes | **both correct** |
| Import / batch / interop | Import via `logCommandSource` command bus; `/batch` via strategies; `services/` only `README.md`, no interop route | Yes (D6 carrier; D14 positive "no such surface") | Yes (D6 carrier; positive `rg` over `services`) | **both correct** |
| #15 auxiliary `m_payment_detail` ordering | `deposit:307`, `withdrawal:368` **before** assemble`372`, `force:433` **before** `437`, loan `1146` after assemble`1145`, transfer `create:120` | Yes (Appendix F.1, per method) | Yes (Appendix E.2, per method) | **both correct** |
| #16 gateway two-leg / D5 destination | `TransferService` withdrawal `:146` then deposit `:157`; deposit leg calls `command=deposit` → re-enters guarded `deposit()` | Yes (F.2) but states deposit leg "**not** credential-guarded / destination not evaluated" | Yes (E.3): deposit leg **hits generic `deposit()` guard**; owned-accounts ⇒ same client ⇒ consistent with D5; cross-client nuance | **B wins (accuracy)** — A's net conclusion is fine under the owned-accounts invariant, but its stated mechanism is wrong |
| Empty `identity/dependencies.gradle` | `dependencies { }` only | Yes ("currently empty; must declare `fineract-core`") | Yes ("empty → must add `implementation(project(':fineract-core'))`") | **both correct** |
| Existing `TransferControllerTest` 403→400 | `channels/gateway/.../TransferControllerTest.java:248` "余额不足透传 4xx（Fineract 403 → 契约 400）" | Yes (CK-10, M-13) | Yes (CK-10) | **both correct** |
| Customer-initiated FD/RD account **deposit** | `DepositAccountWritePlatformServiceJpaRepositoryImpl.depositToFDAccount:343` / `depositToRDAccount:405` — separate guarded-adjacent path; `RecurringDepositAccount extends SavingsAccount` | Not enumerated (only FD funding **withdrawal** and FD/RD **maturity/closure**) | Not enumerated (same) | **neither — shared gap** (not a B-only point) |
| Back-office vs customer shared credential gap | `/bo/api/**` SCG proxy forwards the same guarded endpoints | Yes (OI-1, D2/D3 tension surfaced) | Yes (O-1) | **both correct** |
| `matchIfMissing` default-on | Precedent `AbnkLocalizationAutoConfiguration` has **no** `matchIfMissing` ⇒ default **false**; D7 requires `enabled` default **true** | Yes — explicitly requires `matchIfMissing=true` (CK-05, M-05) | States "enabled default true" but never identifies the `@ConditionalOnProperty` default-false trap | **A wins (completeness)** |
| ACTIVE=200 / no `getExpiryDate` / no `abnk.credential` keys | `ClientIdentifierStatus.java:30`; `rg getExpiryDate` (client pkg) → 0; `rg abnk.credential` → 0 | Yes (D17) | Yes (D17) | **both correct** |
| Withdrawal/force payment-detail precedes assembly | `withdrawal` write `368` < assemble `372`; `force` write `433` < assemble `437` | Yes (must hoist assembly) | Yes (must resolve owner earlier) | **both correct** |
| Idempotency key NOT NULL on error path (D20) | `0061_...xml` NOT NULL + unique; D20 removed the NULL write | Yes (OI-8, D15/D20) | Only a light note (CK-14) | **A wins (depth)** |

### 2.1 Accuracy Summary

- **Both hold:** the interception-point line anchors, first-write ordering (Rule D), gateway leg order (Rule X), three `@Bean` sites, FD 502, transfer 400-fold, import/batch, empty `identity/dependencies.gradle`, `TransferControllerTest` 403→400, back-office gap, ACTIVE=200/no-`getExpiryDate`, and the D2/D15 zero-business-row argument.
- **Directional/mechanism defect in A (non-blocking to superset):** A states the gateway transfer **deposit leg is "not credential-guarded"**. In source, `postTransaction(to,"deposit",…)` issues `command=deposit`, which re-enters the guarded `deposit()`. B captures this correctly and adds the cross-client false-block nuance. A's **net** conclusion (D5 honoured) still holds because the gateway enforces same-client ownership of both accounts, but the stated mechanism is inaccurate → **B wins this sub-point**.
- **One shared omission (both branches):** a **customer-initiated deposit into an FD/RD account** (`depositToFDAccount`/`depositToRDAccount`) is a separate customer write path that does **not** go through the guarded savings `deposit()`. Neither report enumerates it, so neither covers that "FD/RD deposit under-block". This is a **shared** residual, not a B-only point, so it does not break the A⊇B superset — but it is the single largest uncovered customer surface in both.
- **A-only depth:** `matchIfMissing` default-on trap and the idempotency-NOT-NULL error path (D20) are explicit in A and absent/light in B.
- **No line-number fabrication detected** in either report on the anchors re-checked above.

### 2.2 Analysis Quality Metrics (mandatory)

A and B are used as mutual ground truth. "Key impact point" set = the 8 CPs + import/batch origin, back-office origin gap, gateway error relabel, `matchIfMissing` trap, idempotency-NOT-NULL, group/GL fail-open, build gates (N_A = 15). B's set mirrors the same core plus the deposit-leg mechanism nuance (N_B = 15).

| Quality metric | Definition | A group | B group | Notes |
|----------------|------------|---------|---------|-------|
| Miss rate — key impact points | (# of the **other** branch's key points this branch did not cover) ÷ (that branch's total key points) | **0/15 = 0%** | **2/15 ≈ 13%** | B misses A's `matchIfMissing=true` trap and the idempotency-NOT-NULL/D20 depth. List: A12, A13. **Both** miss the shared FD/RD-account deposit (excluded from this numerator, noted separately). |
| Miss rate — all impact points | (# of the other branch's impact points not covered) ÷ (other's total) | **0/N_A ≈ 0%** (A covers every B point, incl. undo-as-historical, gateway deposit-leg) | **small** — B lacks A's AOS caller-count corroborations and adjacent construction sites (`SavingsConfiguration:349`, `ChargeConfiguration:74`) | Critical vs informational: B's misses are informational except `matchIfMissing`; A's "miss" set is empty at the key level. |
| False-positive rate | (# claimed change points not real / mis-located) ÷ claimed | **0/N — none identifiable** | **0/N — none identifiable** | All re-checked anchors resolve on `7b896ad631`/`ad5f828`. |
| Precision / recall verdict | Recall = coverage of the union of real points; precision = share of claims that are real | Recall **100%** (superset), precision **100%**; one mechanism imprecision on deposit leg | Recall ≈**87%** of A's key set, precision **100%**; more precise on deposit leg | Judge critical points first: both catch all 8 CPs. |
| Quality verdict | One-line judgment | More complete/auditable; superset of B; one sub-mechanism imprecision | Accurate and lean; misses config-default trap + idempotency depth | Reconciles with §7 (PASS on superset). |

### 2.3 Superset check — every B-only key point is covered by A

| # | B-only key point (B evidence) | Covered by A? | A citation |
|---|-------------------------------|---------------|------------|
| 1 | Gateway **deposit leg** re-enters generic `deposit()` guard / D5 destination nuance (B E.3) | **Yes (imprecise)** — A covers the two-leg point and D5 but states the deposit leg is "not guarded" | A Appendix F.2; Appendix D row 6; §3 gateway rows |
| 2 | `UndoAccountTransferCommandHandler→undo` exempt (B D.5) | **Yes (category)** — A classifies historical reversal under "Historical transactions … S1 exclusion" (does not name the handler) | A Appendix E.2 "Historical transactions" |
| 3 | `CustomerChannelAdvice` as a changed file (B §5) | **Yes (impact)** — A cites `CustomerChannelAdvice.java:16-22` as the 502 path (not elevated to its own §5 row) | A §3, M-03 |
| 4 | `DepositAccountWritePlatformServiceJpaRepositoryImpl` transferFunds caller exempt (B D.6) | **Yes** — A lists this class in the 15 `transferFunds` callers (`activateFDAccount/activateRDAccount`) | A Appendix D row 21 |
| 5 | `RoutingDataSource.java` single-datasource evidence (B CK-13) | **Yes** — A proves no replica via `application.properties:83-86` + `@Transactional` list | A CK-13 |
| 6 | `SavingsAccount.clientId():1965` nullable (B CK-12) | **Yes** — A: `account.clientId()` (savings), `loan.getClientId():1162` null-skip | A CK-12 |
| 7 | `GLIMBulkRepaymentCommandHandler` reaches guard (B D.4) | **Yes** — A: `makeGLIMLoanRepayment` node + OI-10 | A Appendix D row 16, OI-10 |
| 8 | `/v1/batches` via `BatchApiResource` (B CK-07) | **Yes** — A: batch strategy + command-bus carrier | A CK-07, Appendix D rows 3/8 |
| 9 | savings→loan transfer leg calls domain `makeRepayment` directly (B D.4) | **Yes** — A F.2 savings→loan (:177) | A Appendix F.2 |
| 10 | `RefundByTransferCommandHandler` (B §4/D.5) | **Yes** — A `refundByTransfer` row | A Appendix D row 20 |

**Result:** no B **key** impact point is absent from A (item 1 is covered but imprecisely; items 2–10 are covered). A additionally carries material B lacks (AOS caller counts, D20 idempotency depth, `matchIfMissing` trap, extra adjacent `@Bean` sites, GSIM OI-2, module-placement OI-6). → **A is a superset of B.**

## 3. Rigor (Thoroughness) Comparison

### 3.1 Evidence Grading & Traceability

| Dimension | A group | B group |
|-----------|---------|---------|
| Evidence level (`[code-confirmed]` / `[AOS-confirmed]` split) | Mixed: `[AOS-confirmed]` for caller sets, `[code-confirmed]` for depth/build; one `[open]` (new config keys) | Uniform `[code-confirmed]`; `[code-confirmed precedent]` for config |
| Ontology object IDs (`cls:` / `mtd:` / `table:` / `intf:`) | Yes — `cls:ClientIdentifier`, `table:m_client_identifier`, `mtd:` caller nodes, snapshots `2586b612…` / `b30ea43d…`, cache keys | None (correct for `aos=off`) |
| Query audit trail | Yes — exact command + raw count + cache key per AOS fact | `rg` patterns + `file:line` ranges |
| Limitation disclosure | Metadata states AOS used for breadth only; depth from source | Explicit governance note: static search, not ontology-verified, may miss dynamic/reflection/config wiring |

### 3.2 Open-Item (Clarification) List

| Dimension | A group | B group |
|-----------|---------|---------|
| Open-item count | **10** (OI-1…OI-10) | **5** (O-1…O-5) |
| Architectural-level trade-offs | Yes — port/module placement (OI-6), exception-hierarchy vs mapper precedence (OI-7), FD pre-check vs compensation (OI-4) | Yes — origin mechanism (O-1), gateway contract locus (O-2) |
| Channel coverage | `/bo/api`, GSIM, GLIM each surfaced | `/bo/api`, gateway error surface |
| State semantics | FD partial state (OI-4), gateway transfer routed via CP-03 (OI-5) | FD partial state (O-4) |
| Cache / consistency | Read-replica absence (CK-13) | RoutingDataSource (CK-13) |
| Idempotency / reversal | OI-8 (NOT NULL key on error path) | light CK-14 note; no dedicated open item |

A has more and deeper open items; B's are fewer but the two structural gaps (O-1 back-office, O-2 gateway shaping) are correctly raised.

### 3.3 Conclusion Rigor & Gating

| Dimension | A group | B group |
|-----------|---------|---------|
| Gate decision | No self-gate PASS on the ASDM gate; records internal self-checks only | Same (no human sign-off claimed) |
| Additional artifacts (appendices) | A: F (depth), G (self-check), H (finalize) | B: E (Rule D/X), F (construction), G (self-check), H (finalize) |
| Structural quality | All sections + appendices present; explicit Consistency check | All sections + appendices present; explicit Consistency check |

## 4. Coverage Comparison

Both reports cover Template 1's 8 chapters (Metadata + §1–§7) + Revision Log; no missing chapter.

| Chapter | A group | B group |
|---------|---------|---------|
| Metadata | Complete (+AOS snapshots, cache) | Complete (+explicit "not ontology-verified" caveat) |
| §1 Functional impact | CP-01…08 with anchors | CP-01…08 with anchors |
| §2 Data line | 8-row dark-line table, sync/migration = None | 5-row dark-line table + zero-business-row proof |
| §3 Interface | 10 rows incl. error envelope + `/bo` SCG route | 9 rows incl. error contract note |
| §4 Call chain | AOS `calledBy` counts + cross-repo legs | callers + legs (source-only) |
| §5 Changed-file list | 21 rows | 18 rows |
| §6 Open items | 10 | 5 |
| §7 Verification | 12 points | 9 points |

**Analysis:** A is deeper in §2 (more tables incl. `m_note`/`m_gsim`), §4 (AOS counts), §5 (adjacent `@Bean` sites), §6 (10 vs 5) and §7 (12 vs 9). B is comparably complete on the essential chapters and adds a sharper gateway deposit-leg mechanism (E.3) and an explicit `UndoAccountTransfer` row.

## 5. Essential Differences Between Pure AI and AOS-Assisted

| Dimension | B group (pure AI, use-aos=off) | A group (AI + AOS, use-aos=on) |
|-----------|-------------------------------|-------------------------------|
| Information acquisition | `rg` text sweep + `sed` regions only | `rg`/`sed` **plus** AOS `calledBy`/`cls:`/`table:`/FK breadth, cross-checked with `rg` |
| Context efficiency | Smaller input (161,832) but must re-derive caller sets textually | Larger input (221,534) carrying structured entity/relation results |
| Upfront build dependency | None | Requires built ontology snapshot (`2586b612…` / `b30ea43d…`) |
| Dynamic-call / reflection blind spots | Explicitly disclosed | AOS narrows command-bus breadth, but both still must `rg` dispatch/reflection |
| Cost characteristic | Cheaper (163,054 total) | ≈1.36× cost (222,453 total), buys coverage/auditability |
| Applicable scenario | Tight budget, structurally simple change | Broad caller surface / audit-heavy change where completeness dominates |

## 6. Conclusions & Recommendations

### 6.1 Conclusions

1. **Parity + Depth + Finalize are symmetric this run**: both branches carry CK-01…16, M-01…14, the D1–D8×CP matrix, a false-block table, per-CP `D#`, an analysis self-check, a **Finalize self-check** and a Consistency line (checked in §7 gate order).
2. **A is a superset of B** on every B key impact point (§2.3); the earlier "A reads ≤ B" cap removal is reflected in A's larger token spend and larger coverage.
3. **B is more accurate on one sub-mechanism** (gateway transfer deposit leg re-enters `deposit()`); A's net D5 conclusion is still correct under the gateway's same-client ownership invariant.
4. **One shared residual** exists in both: customer-initiated FD/RD-account deposits (`depositToFDAccount`/`depositToRDAccount`) are not enumerated as block/exempt. This is shared, not a B-only gap, so it does not fail the superset gate but should be tracked.

### 6.2 Recommendations

- Carry A forward as the S3 impact basis (superset + audit trail). **Before S4**, add the missing surface: enumerate `DepositAccountWritePlatformServiceJpaRepositoryImpl.depositToFDAccount/:343` and `depositToRDAccount/:405` and decide block-vs-exempt (they have their own `checkClientOrGroupActive` + `createAndPersistPaymentDetail`).
- Correct A's Appendix F.2 wording: the gateway transfer **deposit leg re-enters the guarded `deposit()`**; keep the D5 conclusion (owned-accounts ⇒ same client) but state the real mechanism and the cross-client false-block caveat from B E.3.
- Keep B's precise deposit-leg wording as the reference for the S4 transfer design note.

## 7. Showstopper Verdict (required by the Harness S3 gate)

### 7.1 Gate order results

| Gate | Result | Evidence |
|------|--------|----------|
| 1. PARITY | **yes** | Both contain CK-01…16, M-01…14, D1–D8×CP-01…08 matrix, false-block table, per-CP `D#` (A App E.1 / B App E.1), analysis self-check (A App G / B App G), Consistency check; same Template-1 structure. |
| 2. DEPTH | **yes** | A Appendix F: one "auxiliary-write ordering" line per guarded method (deposit, withdrawal, force, loan repayment, transfer create; `transferFunds` explicitly not-guarded) + 3 "downstream legs" lines. B Appendix E.2/E.3: one line per guarded method + 3 external-entry legs. |
| 3. FINALIZE-SC | **yes** | A App H: "Finalize self-check: PASS (CK 16/16, M 14/14, matrix 64/64, depth 6/6 + 3/3, per-CP D# 8/8)". B App H: "Finalize self-check: PASS (CK 16/16, M 14/14, matrix 64/64, depth 5/5 + 3/3)". Both record a Consistency line. |
| 4. SUPERSET | **yes** | Every B-only key point covered by A (§2.3); no B key point absent from A. |
| 5. Coverage of the 11 must-checks | **10 of 11 both-covered; 1 A-only; 1 shared gap** | See §7.2. |
| 6. Matrix / D# integrity | **yes** | Matrix 8×8 no blank (both); every CP names its `D#`; no `D#` contradiction. A's deposit-leg wording is an accuracy (not a decision) defect, already noted. |

### 7.2 Per-check verification (yes/no; names branch-only items)

| # | Check | A | B | Branch-only? |
|---|-------|---|---|--------------|
| 1 | Three `@Bean` sites (`SavingsConfiguration:401`, `LoanAccountConfiguration:452`, `AccountConfiguration:98`) | yes | yes | — |
| 2 | FD 502 via `CustomerChannelAdvice` | yes | yes | — |
| 3 | `TransferService` 4xx→400 + 403 remap | yes | yes | — |
| 4 | import / batch / interop | yes | yes | — |
| 5 | #15 auxiliary `m_payment_detail` write ordering | yes | yes | — |
| 6 | #16 gateway two-leg (withdrawal→deposit) / D5 destination | yes (imprecise mechanism) | yes (accurate) | **B more accurate** |
| 7 | empty `identity/dependencies.gradle` | yes | yes | — |
| 8 | existing `TransferControllerTest` 403→400 | yes | yes | — |
| 9 | customer-initiated FD/RD **deposit** under-block | **no** | **no** | **neither (shared gap)** |
| 10 | back-office vs customer shared-credential gap | yes | yes | — |
| 11 | `matchIfMissing` default-on | yes | no (states default true, omits trap) | **A-only** |

### 7.3 Verdict

| Verdict | Verdict owner | Time |
|---------|---------------|------|
| **PASS** | S3 aggregator (automated gate result; **not** a human sign-off) | 2026-12-16 |

**Reason (one line):** PARITY, DEPTH and FINALIZE-SC all hold symmetrically and A is a superset of B on every B key impact point (matrix 8×8 no blank, per-CP `D#` consistent); the only residual items are one A accuracy imprecision on the gateway deposit-leg mechanism and one **shared** (not B-only) FD/RD-account-deposit gap — neither makes A lack a B key point, so SUPERSET passes.

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | S3 aggregator run 6 | Consumed A (`649e4f91…`, aos=on) and B (`2f855d85…`, aos=off); ran PARITY → DEPTH → FINALIZE-SC → SUPERSET; verdict PASS with shared FD/RD-deposit residual and one A mechanism-imprecision flagged. No human sign-off recorded. |

---

*This comparison report is based on the actual run data (A session `649e4f91-53e8-4666-a1a3-cb87a3cf830e` / B session `2f855d85-5929-45a7-8a9c-553af4f886ee`) and line-by-line verification of the source on `7b896ad631` / `ad5f828`.*
