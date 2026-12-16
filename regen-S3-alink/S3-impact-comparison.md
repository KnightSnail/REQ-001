# Fineract / ABNK-System — Impact Analysis Report Quality Comparison (A: AI + AOS vs B: Pure AI)

> Compared: `regen-S3-alink/S3-impact-A.md` (`use-aos=on`, AOS ontology-assisted) vs
> `regen-S3-alink/S3-impact-B.md` (`use-aos=off`, pure-LLM static analysis).
> Same requirement (`REQ-001`), same project (`/home/user1/workspace`), same model/tool; the only variable is the analysis mode.
> Code version: fineract `7b896ad631c1b6d11530cf145b2cbcaa2d709dc0` (clean `/tmp/fineract-clean`), gateway `ad5f828f14b65f0c578b833c116355899df7efda` (clean `/tmp/abnk-clean`); AOS snapshot fineract `2586b612-f8b5-4458-912b-48f0bfae88be`.
> Aggregated at: `2026-12-16`. Aggregator Worker task: this S3-aggregator task (numeric usage measured by PM post-run — see §1.1 footnote).
> This is a REGENERATION comparison against the CLEAN baseline. The two finished worker reports were consumed as read-only inputs; they were not re-run and not modified.

## 0. Executive Summary

| Conclusion dimension | A group (AI + AOS, use-aos=on) | B group (pure AI, use-aos=off) |
|----------------------|-------------------------------|-------------------------------|
| Content accuracy | High; 19/21 spot-checked facts correct; slight line-anchor imprecision in a few anchors (mapper, getters, `status` field); **misses two real key points** (bulk-import handler callers, back-office operator channel gap) | High; 19/21 correct; line-number mislocations on the API-resource dispatch (`:294/:298/:299` vs real `:314/:316/:317`); **covers all key impact points** |
| Rigor / thoroughness | Very high structure: AOS ids + pinned snapshot + evidence pack + CK matrix (D1–D8 × CP-01…CP-08) + false-block table + self-check | High; source-only `rg`/`file:line`, declared precision limits, honest PARTIAL flags (CK-09, CK-14); grep-bounded caller recall |
| Duration | Not captured in the terminal-turn usage record (see §1.1) | Not captured (see §1.1) |
| Token consumption | total **163,060** (in 162,473 / out 587) | total **147,153** (in 146,686 / out 467) |
| Unit cost | ~8% higher total tokens than B (ratio A/B ≈ 1.108) | baseline |
| Overall | Stronger evidence/auditability and API-line precision, but **not a superset of B** — 2 key impact points missing → gate FAIL | More complete on the exemption/caller surface; weaker line precision and less structured evidence |

**One-sentence conclusion**: AOS materially improves evidence traceability and several line anchors, but the with-AOS report is **not a superset** of the pure-AI baseline — it omits B's back-office operator channel gap and the bulk-import handler callers — so REQ-001 S3 fails the showstopper superset gate at this regeneration despite being the more structured report.

## 1. Quantitative Comparison (measured)

### 1.1 Token & Duration

Data source: alink daemon prompt-result record per task via `scripts/token_usage.sh` — Task A `d5c63ef3-cb4b-4677-8efc-0161f3df1df3`; Task B `4eeff481-e2ff-4958-8497-956a58bc97e1`.

| Metric | A group (AI + AOS) | B group (pure AI) | Ratio (larger / smaller) |
|--------|--------------------|-------------------|--------------------------|
| Total tokens | 163,060 | 147,153 | 1.108 |
| Input tokens | 162,473 | 146,686 | 1.108 |
| Output tokens | 587 | 467 | 1.257 |
| Thought tokens | not recorded (`-`) | not recorded (`-`) | — |
| Wall-clock duration | not captured | not captured | — |
| Assistant turns | not captured | not captured | — |
| Total tool calls | not captured | not captured | — |
| Aggregator task `26103f04-4609-494b-94a9-3c176b4fb95a` (footnote) — **excluded from A/B ratio** | total 96,779 (in 96,479 / out 300) | — | excluded |

> **Caveat (terminal-turn lower bound):** each task has exactly **one** terminal-turn usage record; counters are a **lower bound**, not a cumulative per-turn sum, because the daemon keeps no per-turn series. Token rows are populated (a record exists for both tasks) and are therefore **not** "N/A". The thought counters were not recorded (`-`) in either record. Wall-clock duration, assistant-turn count, and total tool-call count are **not exposed** by the terminal-turn usage record, so they are marked "not captured" rather than estimated. The **aggregator footnote row is explicitly excluded** from the A/B ratio; its measured value (96,779 total) is filled by the PM post-run from `scripts/token_usage.sh` (task `26103f04-4609-494b-94a9-3c176b4fb95a`). Duration/turn data, if the PM later derives them from the run records, should be appended here (D18 forbids fabrication).

### 1.2 Tool-Call Composition (methodology difference)

> Exact per-tool counts are **not captured** by the terminal-turn usage record (no tool-call telemetry in the task record); the cells below are qualitative and trace to each report's declared method, not to fabricated counts.

| Tool | A group | B group | Meaning |
|------|---------|---------|---------|
| `bash` (grep / find / cat / sed) | `rg` reconciliation on clean HEAD (used to re-verify every guard anchor; Appendix C) | dominant method — `rg`/`grep`/`file:line` throughout | B relies entirely on text search; A uses it only to reconcile ontology hits |
| `bash` (`aos` CLI query) | yes — driven by `scripts/s3_evidence_pack.sh` (47-job pack, 18 cache hits per A; snapshot `2586b612`) | **zero** (declared "no `aos` command run") | A gets structured entity/relation/caller results; B gets none |
| `read_file` (full source read) | many, for non-ontology facts (build scripts, mapper landing, tests, gateway) | many (all evidence is a source read) | Both read source; A reserves it for facts the ontology cannot model |
| `edit_file` | 0 | 0 | analysis-only task |
| `explore_agent` (sub-agent) | 0 (single worker) | 0 (single worker) | N/A — both single-worker S3 runs |
| `write_file` | 1 (report) | 1 (report) | symmetric |
| `todo_write` | not captured | not captured | not exposed by the record |

**Root cause**: A front-loads cost into an ontology evidence pack (structured `cls:`/`mtd:`/`table:` results + `calledBy` recursion) and then reads only non-modelable facts, which yields higher auditable provenance and better API-line anchors at ~11% more total tokens. B pulls raw source into context and relies on `rg` recall, which is cheaper on input tokens but grep-bounded and blind to dynamic/command-bus dispatch (the exact place B still beat A on exemptions).

## 2. Content Accuracy Comparison

Fact-by-fact verification against the real clean source (`/tmp/fineract-clean` `7b896ad631`, `/tmp/abnk-clean` `ad5f828`). All 21 checkpoints were re-read line-by-line by the aggregator.

| # | Checkpoint | Ground truth (source) | A group conclusion | B group conclusion | Verdict |
|---|------------|-----------------------|--------------------|--------------------|---------|
| 1 | Business-date source (not `LocalDate.now()`) | `DateUtils.getBusinessLocalDate()` → `ThreadLocalContextUtil.getBusinessDate()` (`DateUtils.java:238-240`) | same (`DateUtils.java:238-240`) | same (`DateUtils.java:238-240`) | both correct |
| 2 | ACTIVE status code | `ClientIdentifierStatus.ACTIVE(200, …)` (`ClientIdentifierStatus.java:27-28`) | ACTIVE=200 | ACTIVE=200 | both correct |
| 3 | No status/expiry getters → projection required | Entity exposes only `documentKey()`/`documentTypeId()` (`ClientIdentifier.java` ~150-155) | correct substance; getter cite `:156-162` (slightly past actual) | correct; cites `:149-155` | both correct (B more precise) |
| 4 | Repository has no query methods | `ClientIdentifierRepository.java:24-26` "// no behaviour" | cites `:22` | cites `:24-26` | both correct (B more precise) |
| 5 | Deposit guard anchors | `:281` method; `:295` `checkClientOrGroupActive`; first write `:307`; `:310` handleDeposit; `:313` save | matches | matches | both correct |
| 6 | Withdrawal guard anchors | `:354`; paymentDetail `:368`; assemble `:372`; active-check `:377`; `:388` handleWithdrawal; `:391` save | matches | matches | both correct |
| 7 | Force-withdrawal guard anchors | `:419`; paymentDetail `:433`; assemble `:437`; active-check `:442`; save `:457` | cites `:419/:433/:437` (complete enough) | cites `:419/:437/:442/:433/:457` | both correct |
| 8 | Loan repayment anchors + D4 predicate | `makeLoanRepayment` `:982`→`:985`; impl `:1121`; paymentDetail `:1146`; `makeRepayment` `:1151`; `@Transactional` `:1119` | matches | matches | both correct |
| 9 | Account-transfer anchors | `create` `:102`; paymentDetail `:120`; handleWithdrawal `:137/:164`; handleDeposit `:143/:198`; `transferFunds` `:285`; `refundByTransfer` `:574` | matches | matches | both correct |
| 10 | Generic error mapper hard-codes code | `ApiGlobalErrorResponse.domainRuleViolation` `:134-140`, string `validation.msg.domain.rule.violation` at `:139`; mapper returns `Status.FORBIDDEN` `:53` | correct | correct | both correct |
| 11 | Dedicated mapper line anchor | `PlatformDomainRuleExceptionMapper.toResponse` `:47`, `Response.status(FORBIDDEN)…` `:53` | cites `:40-49` (stops short of the `:53` landing) | cites `:47-53` | both correct (B more precise) |
| 12 | Build gate exemptions | `build.gradle:603` (Checkstyle `startsWith(':custom:acme:')`), `:827` (SpotBugs), `:568` (licenseHeader), applied `:462`/`:464` | correct | correct | both correct |
| 13 | Auto-config precedent + conditional | `AbnkLocalizationAutoConfiguration` `@AutoConfiguration` + `@ConditionalOnProperty("abnk.localization.enabled")` (~`:23-27`) | correct (`:24-30`) | correct (`:23-27`) | both correct |
| 14 | `expiry_date`/`issuance_date` origin | `0248_add_dates_to_client_identifier.xml:26-29` (`addColumn` issuance_date/expiry_date) | cites changeset `:26-29` | notes columns mapped on entity (no changeset cite) | both correct (A cites DDL) |
| 15 | Gateway FD-funding → 502 | `SavingsController.withdrawFromSource` throws `IllegalStateException` → `CustomerChannelAdvice` 502 | correct (Open #2) | correct (O-2) | both correct |
| 16 | Gateway transfer flattens block to 400 | `TransferService.java:152` comment "实测 403"; `:229` `MeController.ApiError(400,…)` | correct (Open #3) | correct (O-2) | both correct |
| 17 | Gateway transfer = withdrawal+deposit (not `/transfers`) | `TransferService.java:146` (withdrawal), `:157` (deposit), `:210-221` | correct (§3 + App C.2) | correct (channel finding) | both correct |
| 18 | Savings `/transactions` dispatch lines | `SavingsAccountTransactionsApiResource.java:314` deposit, `:316` withdrawal, `:317` force-withdrawal, `:318` postInterestAsOn | cites `:313-320` (accurate) | cites `:294/:298-299` (off ~20 lines) | both correct substance; **A precise, B mislocated** |
| 19 | Bulk-import handlers reach guarded methods | `SavingsTransactionImportHandler.java:137-148` (`savingsAccountWithdrawal/Deposit` + `logCommandSource`); `LoanRepaymentImportHandler.java:128-132` (`repayLoan` + `logCommandSource`) | **not enumerated** in caller table (CK-07 lists only /batch, collection-sheet, GSIM, GLIM) | enumerated (§4.1, §4.3, App C rows 4/10/19) | **B wins** |
| 20 | Back-office operator channel gap (D3/AC-06.4) | Separation exists only at gateway `/bo/api/**` (`BoRouteFilter.java:46-67`); the Fineract service layer has no channel/principal signal — operator deposits hit the same guarded `deposit`/`withdrawal` | asserts "administrative paths bypass customer guard (D3)" with no evidence of a distinct admin path | O-3 flags it as a high-degree gap (same service, same principal) | **B wins** |
| 21 | Collection-sheet bulk repayment bypasses guard | `CollectionSheetWritePlatformServiceJpaRepositoryImpl.java:131` → `makeLoanBulkRepayment`; `LoanWritePlatformServiceJpaRepositoryImpl.java:1217` direct `makeRepayment` | correct | correct | both correct |

### 2.1 Accuracy Summary

- **Both branches are strongly correct on the mechanical facts** (guard anchors, first-write lines, business-date source, ACTIVE=200, the hard-coded `validation.msg.domain.rule.violation`, build-gate exemptions, gateway 502/400 reshaping). No directional errors on the core interception design in either report.
- **Line-number precision**: A wins on the API-resource dispatch anchors (`SavingsAccountTransactionsApiResource.java:313-320` correct vs B's `:294/:298/:299`, off by ~20 lines) and cites the 0248 changeset. B wins on the `PlatformDomainRuleExceptionMapper` anchor (`:47-53` vs A's `:40-49`), the getter range (`:149-155` vs A's `:156-162`), and the repository range (`:24-26` vs A's `:22`). A's `ClientIdentifier` `status` field cite (`:56`) is off; the field is at `:54`. None are directional errors; all are ±2–20 line locality defects.
- **A minor self-description mismatch**: A describes `evidence-pack.json` as "47 jobs / 18 cache hits", but the pack JSON carries `schema s3-evidence-pack/v1`, `snapshot 2586b612`, `dimensions=8`, `checklist=16`, `matrix=8`, `gaps=[]` (no `jobs`/`cache_hits` counters). The pack exists and corroborates A's structure with **0 gaps**, but the "47 jobs / 18 cache hits" numbers are not present as such — an informational provenance imprecision, not a false claim.
- **Depth of assertions**: A is deeper on structure (per-CP D# mapping, D1–D8 × CP-01…CP-08 matrix, explicit false-block table, self-check appendix). B is deeper on the **exemption/channel reality** (import handlers, back-office channel gap) and on the "gateway does not call `/transfers`; transfer is withdrawal+deposit" insight, which A also independently reached.
- **Missing key points in A**: (i) **bulk-import handler callers** (`SavingsTransactionImportHandler`, `LoanRepaymentImportHandler`) that reach the guarded methods via the command bus — a checklist-mandated "complete caller list" gap (CK-07/CK-16); (ii) the **back-office operator channel gap** (B O-3) that threatens D3/AC-06.4 because operators post through the same guarded service methods.

### 2.2 Analysis Quality Metrics (mandatory)

> A and B are used as mutual ground truth; every difference is classified as a **real impact point**, an **informational difference**, or a **false claim**. Denominators use the *other* branch's impact-point inventory per the metric definition; A's key inventory (10) and B's key inventory (12) differ because B adds the two points above.

| Quality metric | Definition | A group | B group | Notes |
|----------------|------------|---------|---------|-------|
| Miss rate — key impact points | (# of the **other** branch's key impact points this branch did not cover) ÷ (that branch's total key points) | **2/12 = 16.7%** | **0/10 = 0%** | A misses B's (K11) import-handler callers and (K12) back-office channel gap. B misses none of A's key points. |
| Miss rate — all impact points | (# of the other branch's impact points not covered) ÷ (other branch's total) | **3/15 ≈ 20%** | **0/14 = 0%** | Adds the informational miss (B O-6 `document-types` quantifier semantics). B's only A-side gap — the AOS `Table.columns` staleness — is **N/A for a non-ontology mode**, not a real miss. |
| False-positive rate | (# claimed change points not real / mislocated) ÷ (# claimed) | **0 / ~24 = 0%** — none identifiable | **0 / ~22 = 0%** — none identifiable | Minor **line-locality** defects noted in §2.1 are not false change points; no branch invented a non-existent flow. |
| Precision / recall verdict | Recall = coverage of union of real points; precision = share of claims that are real | Precision **high** (all claimed flows real); recall **~10/12 key (83%)** — misses import-handler + back-office | Precision **high**; recall **12/12 key (100%)**; weaker line anchors | Critical points first: both nail the core 5 guards; the divergence is on exemption/caller completeness. |
| Quality verdict | One-line judgment reconciled with §7 | More structured and better API-line-anchored, but **incomplete as a superset** (2 key points missing) → fail gate | More complete/accurate on the exemption & caller surface; slightly weaker line precision → gate favorable | Reconciled with §7 verdict = **FAIL** for A's superset gate. |

**Quality verdict:** Neither report is a clean superset winner on *every* axis: A is the stronger **evidence artifact** (ontology ids, pinned snapshot, matrix, self-check) and more precise on the API-resource dispatch, while B is the stronger **coverage** baseline on the exemption surface (import-handler callers, back-office operator channel gap). Because the superset gate requires A to cover every B key point **and** A does not (2 key points missing) and A's caller enumeration is incomplete (CK-07/CK-16 "complete caller list" unmet), **A fails the S3 showstopper gate**. B acted as an effective adversarial baseline that exposed the two residual A gaps.

## 3. Rigor (Thoroughness) Comparison

### 3.1 Evidence Grading & Traceability

| Dimension | A group | B group |
|-----------|---------|---------|
| Evidence level (`[code-confirmed]` / `[AOS-confirmed]` split) | Almost all `[code-confirmed]`; several `(source-only in both modes)` rows for build/deps/imports/serialization; claims cite pack job names + raw counts | All `[code-confirmed]` (a few `[open]`); every row cites an exact `rg` pattern or `file:line` |
| Ontology object IDs (`cls:` / `mtd:` / `table:` / `intf:`) | Yes — `cls:ClientIdentifier`, `table:m_client_identifier`, `mtd:…deposit/withdrawal/…`, pinned snapshot `2586b612` | None (mode forbids it) |
| Query audit trail | Evidence pack `regen-S3-alink/evidence-pack.json` (snapshot + command + cache key per job); `dimensions=8`, `checklist=16`, `matrix=8`, `gaps=[]` verified by aggregator | Declared precision limits + `rg` patterns listed in CK-16/App C preamble |
| Limitation disclosure | Discloses AOS `calledBy` overload merge (§12), stale `Table.columns`, and "source-only in both modes" facts | Discloses 4 precision limits up front (grep-bounded, runtime `@CommandType` dispatch, config-driven gateway routing, interface dispatch) |

**Analysis**: A is materially more **auditable** — every conclusion traces to a pinned AOS id/snapshot plus a source anchor, and the pack is a real, gap-free artifact. B is more **honest about its own blind spots** (it explicitly marks CK-09 and CK-14 PARTIAL and names runtime dispatch as a recall limit), and it converts those limits into correct verdicts rather than "does not exist". Notably, A's structured `calledBy` recursion **missed** the command-bus/import callers that B found by grep — an over-trust in direct-call ontology edges (import handlers dispatch indirectly through `commandsSourceWritePlatformService.logCommandSource`).

### 3.2 Open-Item (Clarification) List

| Dimension | A group | B group |
|-----------|---------|---------|
| Open-item count | **8** (#1 AOS stale table; #2 FD-funding 502; #3 gateway flattens code; #4 `/batch` bypass; #5 GLIM; #6 GSIM; #7 idempotency position; #8 token accounting) | **7** (O-1 paymentDetail precedes guard; O-2 gateway reshape; O-3 back-office channel; O-4 GSIM; O-5 `@CommandType` recall; O-6 `document-types` semantics; O-7 JPQL alias) |
| Architectural-level trade-offs | Yes — transfer guard in `create` vs `transferFunds`; D6 origin carrier for batch/GSIM/GLIM (#2,#4,#5,#6) | Yes — **O-3 back-office vs customer at the service layer** (the higher-severity trade-off) + O-1 payment-detail order |
| Channel coverage | Strong on gateway FD (502, #2) and transfer flatten (#3); **misses the back-office operator channel gap** | O-3 captures the gateway `/bo/api/**`-only separation and the service-layer blind spot |
| State semantics | Covered (ACTIVE=200, null never expires, grace arithmetic) | Covered (same, plus `document-types` quantifier question O-6) |
| Cache / consistency | AOS `Table.columns` staleness (#1) — honest | N/A (no ontology cache); states read/transaction relationship |
| Idempotency / reversal | #7 (guard vs idempotency-key position; D15) | CK-14 PARTIAL (same concern, openly flagged); App C notes refund/compensation |

**Analysis**: B's open-item set is narrower in count but **higher in architectural value** — O-3 (back-office channel) is the single most consequential item neither branch resolves, and only B raised it. A has more items and a clean numbering, but item #7 duplicates the idempotency concern B marked PARTIAL, and A's signaling of "back-office is exempt via administrative paths" (§ Appendix A / CK-15) is an **unsupported assertion** — no distinct administrative path exists for the four guarded flows (verified: operators use the same `/transactions` endpoints; separation is only at gateway `BoRouteFilter.java:46-67`).

### 3.3 Conclusion Rigor & Gating

| Dimension | A group | B group |
|-----------|---------|---------|
| Gate decision | Claims CK-01…CK-16 all PASS and superset-ready; **but CK-07/CK-16 PASS is not justified** (import-handler callers omitted → "complete caller list" unmet) | Claims PASS-with-gaps; explicitly PARTIAL on CK-09/CK-14 and honest about grep-bounded recall |
| Additional artifacts (appendices) | Appendix A (CK-15 enumeration), B (D1–D8 × CP matrix), C (false-block table + overload resolution), D (self-check), E (CP→D# mapping) | Appendix A (CK table), B (dimension coverage), C (false-block table), D (CP→D# mapping), E (self-check) |
| Structural quality | Higher: denser matrices, explicit provenance, self-check record | Solid: complete Template-1 structure; fewer matrices, more narrative honesty |

## 4. Coverage Comparison

Both reports cover Template 1's 8 chapters (Metadata + §1–§7) + revision log; no chapter missing.

| Chapter | A group | B group |
|---------|---------|---------|
| Metadata | Complete (snapshot, pack, clean worktrees, method) | Complete (commit ids, `use-aos=off` declaration, precision limits) |
| §1 Functional impact | 8 CPs + explicit non-impact families, D#-mapped | 8 CPs + "channel reality" architectural finding; D#-mapped in App D |
| §2 Data line | 2.1 table + AOS-staleness open item + 2.2/2.3 None-with-reason | 2.1 table + paymentDetail caveat + 2.2/2.3 None-with-reason |
| §3 Interface | Fineract endpoints + gateway transfer/FD + batch exemption + contract-change flag | Fineract endpoints + gateway transfer/FD + identity-projection reuse + contract-change flag |
| §4 Call chain | Upstream/downstream per flow; `transferFunds` unguarded rationale | Upstream/downstream per flow; **plus import handlers and gateway legs** |
| §5 Changed-file list | 11 rows + explicit non-changes | 13 rows incl. gateway + import origin carrier |
| §6 Open items | 8 items | 7 items incl. the back-office channel item |
| §7 Verification | 13 points | 27 points |

**Analysis**: A is deeper in cross-cutting matrices (Appendix B) and D# provenance; B is deeper in §4 call-chain recall (import handlers, gateway orchestration) and §7 verification breadth. The material coverage gap is on the **exemption/caller surface** (A §4/§6 vs B §4/§6/O-3).

## 5. Essential Differences Between Pure AI and AOS-Assisted

| Dimension | B group (pure AI, use-aos=off) | A group (AI + AOS, use-aos=on) |
|-----------|-------------------------------|-------------------------------|
| Information acquisition | `rg`/`grep` + source reads; finds indirect callers only if the symbol is greppable | Ontology `calledBy` recursion + projection/table/class ids; strong on direct service callers, **blind to command-bus/import dispatch** unless reconciled by grep |
| Context efficiency | Pulls raw source; cheaper input, more line-locality slips | Returns structured relation results; better anchors on modelled facts; ~11% more tokens |
| Upfront build dependency | None | Requires a completed AOS snapshot (`2586b612`, built 2026-12-16) + evidence pack |
| Dynamic-call / reflection blind spots | Declared (runtime `@CommandType`, config routing, interface dispatch); still found import handlers via `rg` | Assumes direct-call completeness → **missed** import handler callers and the back-office channel gap |
| Cost characteristic | 147k tokens (lower) | 163k tokens (higher by ~8%) |
| Applicable scenario | Fast, cheap first-pass that is good at adversarial exemption hunting | Best when auditability/provenance and stable anchors matter; must be complemented by `rg` reconciliation for indirect callers |

## 6. Conclusions & Recommendations

### 6.1 Conclusions

1. Both A and B are accurate on the core mechanics of CP-01…CP-08 (guard anchors, predicate, business-date source, error code landing, gateway reshaping) with ~0 false change points.
2. **A is not a superset of B**: it omits (a) the bulk-import handler callers `SavingsTransactionImportHandler` / `LoanRepaymentImportHandler`, and (b) the back-office operator channel gap (B O-3) — both verified against source. A's assertion that back-office is "exempt via administrative paths" is unsupported; separation exists only at the gateway `/bo/api/**` filter.
3. AOS buying power is real: better API-line anchors, D1–D8 × CP matrix, honest pack provenance, pinned snapshot. Its weakness is over-trusting direct `calledBy` edges and thus under-recalling indirect (command-bus/import) callers.
4. B's pure-AI baseline was cheaper (~8% fewer tokens) and more complete on the exemption surface, but less precise on some dispatch line numbers.

### 6.2 Recommendations

- **Do not enter S4 on this A report as-is.** Rework A to add the two missing key points before the gate can pass.
- **A rework checklist**: (i) add `SavingsTransactionImportHandler` (`:137-148`) and `LoanRepaymentImportHandler` (`:128-132`) to the false-block table and CK-07/CK-16 as blocked-by-command-bus callers exempted via the D6 origin carrier; (ii) add the back-office operator channel open item (same service, same principal; D3/AC-06.4 at risk) and route it to a clarification; (iii) fix minor line anchors (mapper `:47-53`, getters `:150-155`, repo `:24-26`, `status` field `:54`); (iv) reconcile the "47 jobs / 18 cache hits" prose with the actual pack schema.
- Keep the AOS mode: its provenance and matrix are valuable — but always pair ontology `calledBy` with an `rg` reconciliation of command-bus/import callers.
- D18: token accounting is done (§1.1); PM to fill the aggregator footnote value post-run.

## 7. Showstopper Verdict (required by the Harness S3 gate)

Gate evaluation executed by the aggregator:

| Gate condition | Result |
|----------------|--------|
| **Superset — every B key impact point covered by A** | **FAIL** — A misses B's back-office operator channel gap (O-3) and the bulk-import handler callers (`SavingsTransactionImportHandler`, `LoanRepaymentImportHandler`); A's back-office "administrative paths" claim is unsupported |
| A cross-cutting matrix: one row per D1–D8, one column per CP-01…CP-08, no blank cell | **PASS** — Appendix B has 8 rows × 8 columns, every cell evidenced or explicit "N/A because" |
| A checklist CK-01…CK-16 all PASS / N/A-with-reason, no blank | **PASS (form)** — all 16 rows filled; **note**: CK-07/CK-16 PASS is not fully justified (incomplete caller list) |
| A false-block table classifies every caller | **FAIL** — the table classifies the callers it lists, but the caller **set is incomplete** (import handlers absent), so not "every caller" |
| Every CP names the D# it implements; none contradicts a binding D | **PASS** — Appendix E maps CP→D#; no contradiction with D1–D18 |
| A's `[open]` items all clarified | **FAIL** — A's 8 open items are unresolved (no human answers recorded) |

Per Template-2 §7: *B has a key impact point missing from A → verdict FAIL; rework the analysis; must not enter S4.*

| Verdict | Verdict owner | Time |
|---------|---------------|------|
| **FAIL** | Aggregator (REQ-001 regen); human sign-off pending | 2026-12-16 |

**Reason (one line):** A is not a superset of B — it omits the bulk-import handler callers and the back-office operator channel gap (B O-3) and its caller enumeration (CK-07/CK-16) is therefore incomplete — so the S3 showstopper gate fails pending A rework and human sign-off (not signed by any person).

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | S3 Aggregator (REQ-001 regen) | Compared clean-baseline A (`use-aos=on`) vs B (`use-aos=off`); 21 source-verified checkpoints; token §1.1 per `scripts/token_usage.sh` (A 163,060 / B 147,153); verdict **FAIL** (A not a superset — import-handler callers + back-office channel gap missing). No human sign-off; A/B reports and `stage-gate-log.json` untouched. |

---

*This comparison report is based on the terminal-turn run data (A task `d5c63ef3-cb4b-4677-8efc-0161f3df1df3` / B task `4eeff481-e2ff-4958-8497-956a58bc97e1`) and line-by-line verification of the clean source (`7b896ad631` / `ad5f828`). It is pending human review and is not a sign-off.*
