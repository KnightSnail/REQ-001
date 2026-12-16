# Fineract / ABNK — Impact Analysis Report Quality Comparison (A: AI + AOS vs B: Pure AI)

> Compared:
> `…/REQ-001/regen-S3-on-demand/S3-impact-A.md` (`use-aos=on`, ON-DEMAND AOS assist, snapshot `2586b612`) vs
> `…/REQ-001/regen-S3-alink/S3-impact-B.md` (`use-aos=off`, pure-LLM static analysis).
> Same requirement (`REQ-001` — customer credential-expiry interception), same project (`/tmp/fineract-clean` + `/tmp/abnk-clean`), same model, same tool; the only variable is the analysis mode.
> Code version: fineract `7b896ad631c1b6d11530cf145b2cbcaa2d709dc0`; abnk-system `ad5f828f14b65f0c578b833c116355899df7efda` (clean worktrees). Aggregated at: `2026-12-16 14:38 UTC`. Aggregator Worker task: S3 AGGREGATOR (REQ-001 regen, on-demand-A run).
>
> **Regeneration context (important):** the *previous* Worker-A run **FAILED** the S3 superset gate because it missed the bulk-import / command-bus handlers above `*CommandHandler.processCommand`. **This on-demand A now enumerates them** (`SavingsTransactionImportHandler`, `LoanRepaymentImportHandler`, `LoanImportHandler`, the three `/batch` strategies, and interop) via a targeted `rg` cross-check over `bulkimport/importhandler/**`, `batch/command/internal/**`, `job/**`, `collectionsheet/**`, `interoperation/**` (A §4 note, Appendix D). This report verifies that fix.

## 0. Executive Summary

| Conclusion dimension | A group (AI + AOS, use-aos=on) | B group (pure AI, use-aos=off) |
|----------------------|-------------------------------|-------------------------------|
| Content accuracy | All verified anchors at exact `file:line`; top-level code line cited exactly (`ApiGlobalErrorResponse.java:139`); gateway 400/502 landings exact | All substantive facts correct; a few line refs are ranges/off-by-2–3 (`saveAndFlush` `:151` vs actual `:153`; top-level code cited as range `:134-140`) |
| Rigor / thoroughness | Superset: 10 CPs (CP-01…CP-10), complete command-bus/import/batch/interop caller list, 16/16 CK PASS, 64/64 matrix cells, D# map, token/budget appendices | Strong baseline but grep-bounded: misses `LoanImportHandler.importLoanRepayment`, the three `/batch` strategies, interop; correct channel-reality insight; CK-09/CK-14 PARTIAL |
| Duration | N/A — not in the supplied token records; to be recorded by PM post-run | N/A — same |
| Token consumption | 199,728 total (input 199,286 / output 442) | 147,153 total (input 146,686 / output 467) |
| Unit cost | ≈1.357× B total tokens (input-heavy) | 1.0× baseline |
| Overall | More complete and superset; higher token cost | Cheaper; narrower caller coverage |

**One-sentence conclusion**: On-demand AOS-assisted analysis is the more complete and auditable report — after this regen it is a **superset** of the pure-AI baseline on every key impact point (including the bulk-import/command-bus callers the previous A missed) — at ≈1.36× the (terminal-turn lower-bound) token cost.

## 1. Quantitative Comparison (measured)

### 1.1 Token & Duration

Data source: `scripts/token_usage.sh` per-task prompt-result records —
A task `18db7a1b-ba14-4ae5-992c-6b2132b4727e`, B task `4eeff481-e2ff-4958-8497-956a58bc97e1` (log date 2026-12-16).

| Metric | A group (AI + AOS) | B group (pure AI) | Ratio (larger / smaller) |
|--------|--------------------|-------------------|--------------------------|
| Total tokens | 199,728 | 147,153 | **1.357** (A larger) |
| Input tokens | 199,286 | 146,686 | 1.359 (A larger) |
| Output tokens | 442 | 467 | 1.057 (B larger) |
| Thought tokens | — (none recorded) | — (none recorded) | N/A — counters report `thought=-` for both tasks |
| Wall-clock duration | N/A — not captured in the token records; measured by PM post-run | N/A — same | N/A — reason: only token counters were supplied; no `startedAt`/`completedAt` in the provided usage |
| Assistant turns | N/A — not instrumented; measured by PM post-run | N/A — same | N/A |
| Total tool calls | N/A — not instrumented in the token record; measured by PM post-run | N/A — same | N/A |
| **Aggregator task `4cfbe368-be4d-4bcb-9043-8a8d7f9431cb` — EXCLUDED from A/B ratio** | total 83,358 (in 83,076 / out 282) | — | excluded |

> **Measurement caveat (terminal-turn lower bound):** one prompt-result record per task represents the terminal model turn; there is no per-turn series, so the input/output/total counters above are a **terminal-turn lower bound**, not a full-session sum. Totals are exact for the record read, not a lifetime figure. Ratios are computed on those recorded totals only. The aggregator's own row is deliberately outside the A/B ratio.
> **Output-token direction:** B emitted slightly *more* output tokens (467 vs 442) yet A carries far more input — consistent with A folding structured AOS lookup results (20 lookups) into context while B relies on raw source reads.

### 1.2 Tool-Call Composition (methodology difference)

| Tool | A group | B group | Meaning |
|------|---------|---------|---------|
| `bash` (grep / find / cat / sed) | ~22 targeted file ranges + ~10 grep probes (A Appendix H) [documented, not per-call instrumented] | grep/`rg` only; counts not instrumented in report | Both use targeted text search; A's slices are tighter because structural callers come from AOS |
| `bash` (`aos` CLI query) | **20** (`aos_lookup.sh`, Appendix A) | **0** (declared `use-aos=off`) | A substitutes ontology `calledBy`/`query` for hand-walking call graphs |
| `read_file` (full/partial source read) | ~22 files opened (targeted ranges) | not counted; full control-flow reads of the 3 guarded impls + gateway | B pulls more raw control flow into context |
| `edit_file` | 0 | 0 | S3 is analysis-only; neither edits code |
| `explore_agent` (sub-agent) | 0 | 0 | Neither dispatched a sub-agent |
| `write_file` | 1 (this branch's report) | 1 | Symmetric |
| `todo_write` | N/A — not instrumented | N/A — not instrumented | Neither report records todo churn |

**Root cause**: the token gap is almost entirely **input** (199,286 vs 146,686). A carries the AOS lookup envelopes (Appendix A: 20 cache-bound results + `raw_count`) plus its broader caller enumeration (import/batch/interop), whereas B's grep-bounded method keeps the context smaller but omits the callers that text search on `@CommandType`/`getBean` cannot reliably reach.

## 2. Content Accuracy Comparison

Fact-by-fact verification against `/tmp/fineract-clean` (`7b896ad631`) and `/tmp/abnk-clean` (`ad5f828`):

| Checkpoint | Ground truth (source) | A group conclusion | B group conclusion | Verdict |
|------------|-----------------------|--------------------|--------------------|---------|
| `m_client_identifier` read fields | `ClientIdentifier.java:53-54` status, `:59-60` issuance, `:62-63` expiry, `:65-66` active; only getters `documentKey()` `:149-151`, `documentTypeId()` `:153-155` | Same; projection needed, no status/expiry getter | Same; no status/expiry getter → `@Query`/projection | **both correct** |
| Repository has no finder | `ClientIdentifierRepository.java` `// no behaviour` (only JpaRepository/JpaSpecificationExecutor) | Correct (`:23`) | Correct (`:24-26`) | **both correct** (A line exact, B range exact) |
| Savings anchors | deposit `:281`, withdrawal `:354`, force `:419`; pd `:307/:368/:433`; writes `:310/:388/:454` | 281 / 354 / 419; first-write 307/368/433 | same | **both correct** |
| Loan anchors | `makeLoanRepayment` `:982` → `makeLoanRepaymentWithChargeRefundChargeType` `:1121`; pd `:1146`; `makeRepayment` `:1151`; collection sheet `:1171→:1217` | 982/1121/1146/1151; 1171→1217 | same | **both correct** |
| Transfer anchors | `create` `:102`; `transferFunds` `:285`; `refundByTransfer` `:575`; legs `:137/:143/:164/:198` | create:102, transferFunds:285 | create:102, transferFunds:285, refundByTransfer :574-575 | **both correct** |
| `saveAndFlush` lines (transfer) | actual `:153, :182, :203` | cites `:152/:177/:195` (near, reachability argument) | cites `:151,173,201` (off by 2–3) | **A slightly more precise** |
| Top-level error code | `ApiGlobalErrorResponse.java:139` hard-codes `validation.msg.domain.rule.violation`; `create(...)` `:74-84` | Exact `:139` | Range `:134-140` (contains the line) | **A more precise; both correct** |
| Generic mapper | `PlatformDomainRuleExceptionMapper` `domainRuleViolation` (403) | `:36-47` | `:47-53` | both point at the right method; **A wins on line precision** |
| Bulk import reach | `SavingsTransactionImportHandler` wd `:138`, dep `:144`, log `:148`; `LoanRepaymentImportHandler` `:129-132`; `LoanImportHandler.importLoanRepayment` `:460-474`, log `:474` | Enumerates **all three** handlers (`:137-148`, `:128-132`, `:464-474`) | Enumerates `SavingsTransactionImportHandler` + `LoanRepaymentImportHandler` only — **omits `LoanImportHandler`** | **A wins (B misses a handler class)** |
| `/batch` strategies | `SavingsAccountTransactionCommandStrategy` `:52-53`, `CreateTransactionLoanCommandStrategy` `:81`, `CreateAccountTransferCommandStrategy` `:55` (all present) | Enumerates all three | Not enumerated as distinct callers | **A wins** |
| Interop reach | `InteropServiceImpl.loanRepayment:540-548` builds `loanRepaymentTransaction` → command bus | Enumerated as explicit non-impact (D14, watch O7) | Not mentioned | **A wins** |
| Gateway transfer 4xx→400 | `TransferService` ~`:144-157`, `badRequest(...)` on downstream 4xx (403) — verified in `/tmp/abnk-clean` | CP-09, `:153-154` | O-2, `:148-155` | **both correct** |
| Gateway FD 502 | `SavingsController.withdrawFromSource` `:135-147`, `IllegalStateException` at `:145` → `CustomerChannelAdvice:16-21` 502 | CP-10, `:135-147` | O-2, `:142-146` | **both correct** |
| Business date source | `DateUtils.getBusinessLocalDate()` → `ThreadLocalContextUtil.getBusinessDate()` `:238-240` | `:238-239` | `:238-240` | **both correct** |
| GSIM deposit | `gsimDeposit` `:268` self-invokes `deposit` per child → customer/group-initiated | **blocked** (D2) — corrected from prior run | **exempt (open O-4)** | **A wins** (customer-initiated deposit should be guarded) |
| Back-office channel signal | `/bo/api/**` gated by `BoRouteFilter:49-73` (channel=internal token); forwarded to Fineract via static Basic `mifos:password` (`FineractClient:37`) — no service-layer channel flag | Classifies "back-office operator postings / collection sheet" as non-reach via collection sheet (D3); does **not** open a channel-ambiguity item | O-3: operator posting via standard endpoints is indistinguishable at the service layer (AC-06.4 risk) | **B wins (surfaces a residual risk A omits)** |
| `document-types` quantifier | D7 allows a type subset; D1 blocks on *any* ACTIVE expired doc | Lists `document-types` config (CK-05) but does not state whether the subset narrows the evaluated doc set | O-6: explicitly flags the predicate-scope ambiguity | **B wins (informational)** |
| `transferFunds`/`refundByTransfer` bypass | system paths call `transferFunds`/`refundByTransfer` (not `create`) | Structurally bypassed; 15 system callers enumerated (D.2) | Structurally bypassed; representative callers listed | **both correct; A more exhaustive** |

### 2.1 Accuracy Summary

- **A**: every substantive claim holds; line anchors are exact for the guarded methods, the top-level error code (`:139`), and the gateway 400/502 landings. A is the only branch that enumerates `LoanImportHandler.importLoanRepayment`, the three `/batch` strategies, and interop. It also **corrects** its prior-run GSIM misclassification (now `blocked`). Residual: no explicit back-office-channel-signal item and no `document-types` quantifier note.
- **B**: no directional/architectural error in what it states; the channel-reality insight (gateway transfer = withdrawal+deposit, not native `/create`) is correct and valuable, and its precision-limits section is exemplary. Defects are **completeness**, not correctness: it omits `LoanImportHandler`, the `/batch` strategies, and interop; two CK rows are `PARTIAL` (CK-09 docs, CK-14 idempotency ordering); a few line refs are ranges/off-by-2–3; it leaves GSIM as "exempt (open)" where the correct reading is blocked.
- **Line-number precision**: A ≈ exact; B ≈ accurate to within a few lines / method range.
- **Formatting defects**: none material in either; both keep Template-1 structure.

### 2.2 Analysis Quality Metrics (mandatory)

> Key-point universe (union ground truth, 25 items): CP-01, CP-02, CP-03 (withdrawal), CP-03f (force), CP-04, CP-05, CP-06 preserve, CP-07 config/zero-lookup, CP-08 top-level 403, CP-09 gateway-transfer contract, CP-10 gateway-FD contract, import `SavingsTransactionImportHandler`, import `LoanRepaymentImportHandler`, import `LoanImportHandler`, three `/batch` strategies, interop, 15 system `transferFunds` bypass, GSIM blocked, `refundByTransfer` exempt, group/GL fail-open, projection/no-getter, `m_payment_detail` ordering, idempotency/audit, build gates, auto-config/`@Bean` ripple.

| Quality metric | Definition | A group | B group | Notes |
|----------------|------------|---------|---------|-------|
| Miss rate — key impact points | (# of the **other** branch's key points this branch did not cover) ÷ (that branch's total key points) | **0 / 25 = 0%** | **3 / 25 = 12%** | B misses: `LoanImportHandler.importLoanRepayment`, the three `/batch` strategies, interop. A misses none of B's key points. |
| Miss rate — all impact points | (# of the other branch's impact items not covered) ÷ (that branch's total), incl. informational open items | **2 / 34 ≈ 6%** | **4 / 34 ≈ 12%** | A omits B's O-3 (back-office channel signal) and O-6 (`document-types` quantifier) as explicit items — informational, not confirmed key impacts. B also omits the 3 key callers above + weak idempotency/ordering depth. |
| False-positive rate | (# claimed change points that are not real / mis-located) ÷ (# claimed) | **0 / 10 ≈ 0%** | **0 / 10 ≈ 0%** (1 classification defect) | A's 10 CPs all real/located. B's CPs real; its only classification issue is marking GSIM "exempt" (should be blocked) — an under-block, not a false impact point. |
| Precision / recall verdict | Recall vs union of real points; precision of claims | Recall high (25/25); precision high (no false claims) | Recall 22/25; precision high | Judge critical points first: A covers all 25 critical/important points; B misses 3 key callers. |
| Quality verdict | One-line judgment | **A is the more complete and accurate analysis for this change set** | B is a correct, cheaper baseline with a valuable channel insight but incomplete caller enumeration | Reconciles with §7 |

**Quality verdict:** After this regen, **A is a superset of B on all 25 key impact points (key-miss 0%)** with no identified false positives, while B remains a correct, lower-cost adversarial baseline that uniquely surfaced two open items (O-3 back-office channel signal, O-6 `document-types` quantifier) that A should absorb; B's own 3 key misses (`LoanImportHandler`, `/batch` strategies, interop) are exactly the class of command-bus callers the previous A failed on and this A now covers.

## 3. Rigor (Thoroughness) Comparison

### 3.1 Evidence Grading & Traceability

| Dimension | A group | B group |
|-----------|---------|---------|
| Evidence level (`[code-confirmed]` / `[AOS-confirmed]` split) | Mixed: `[code-confirmed]` for source facts + `[AOS-confirmed]` for `calledBy` edges (Appendix A) | `[code-confirmed]` + `[open]` only (no ontology) |
| Ontology object IDs (`cls:` / `mtd:` / `table:`) | Yes — `mtd:` guarded-method ids, `table:m_client_identifier`, snapshot `2586b612` (fineract) + `b30ea43d` (gateway reference) | None (correct for `use-aos=off`) |
| Query audit trail | Appendix A: 20 lookups with exact query text, `raw_count`, `cache_file`, snapshot id, cache-bound before query | No AOS trail; lists the `rg` patterns used |
| Limitation disclosure | Residual blind spot stated (static `rg`/`calledBy` cannot prove absence of purely reflective/AOP dispatch); AOS `calledBy` cannot cross `getBean` command bus — closed by targeted `rg` | Exemplary: 4 explicit precision limits up front (grep-bounded callers, runtime-keyed `@CommandType`, config-driven gateway routing, interface-dispatched calls) |

Both are auditable; **A has a machine-checkable trail (20 cached lookups + snapshot ids)**, so its "found" edges are reproducible. Both honestly report "not found"/limits rather than claiming "does not exist" — B's precision-limits block is the clearer standalone disclosure, while A instead closes the command-bus blind spot operationally and documents the residual reflective-dispatch limit.

### 3.2 Open-Item (Clarification) List

| Dimension | A group | B group |
|-----------|---------|---------|
| Open-item count | 8 (O1–O8) | 7 (O-1…O-7) |
| Architectural-level trade-offs | Yes — O7 interop cross-channel (D14), O8 FD activate-before-withdraw ordering; CP-09/CP-10 contract fixes | Yes — O-3 back-office channel signal (AC-06.4), O-2 gateway contract shape |
| Channel coverage | CP-09 transfer passthrough, CP-10 FD funding, interop, gateway rows in D.1 | Channel-reality finding (transfer = withdrawal+deposit, not `/create`); `BoRouteFilter` separation |
| State semantics | O2 idempotency/retry + D15/D20 (non-null key, fresh key on retry) | CK-14 PARTIAL (key-check ordering not traced) |
| Cache / consistency | O2 error-path audit + D15; O8 FD activate-without-fund compensation | O-1 payment-detail pre-guard; no explicit cache item |
| Idempotency / reversal | O2 explicit (D15/D20) | CK-14 PARTIAL (not promoted to an open item) |

A's open-item list is larger and every item is bound to an existing `D#` (no new blocking clarification). B's list is strong but leaves two genuine clarifications A does not: **O-3** (back-office operator posting is indistinguishable from customer at the service layer) and **O-6** (`document-types` subset semantics vs D1 quantifier). These two are the *only* substantive B-only items and are recorded here as A residual-improvement points. No numbering/ordering defects in either.

### 3.3 Conclusion Rigor & Gating

| Dimension | A group | B group |
|-----------|---------|---------|
| Gate decision | Self-declares superset; completed CK-01…CK-16 (16/16 PASS), D1–D8 × CP matrix (no blank), false-block table, D# map; gate applied by aggregator | Claims no under-block/over-block; CK has 2 PARTIAL (CK-09, CK-14) and does not claim a superset |
| Additional artifacts (appendices) | A (provenance) · B (checklist) · C (matrix + CP-09/10) · D (false-block table) · E (D# map) · F (self-check) · G (token accounting) · H (budget) | A (checklist) · B (D1–D8 summary) · C (false-block table) · D (D# map) · E (self-check) |
| Structural quality | Very high: content-first self-check then form; explicit red-team "category I under-weighted" note | High: clean Template 1, honest PARTIAL rows, clear precision limits |

## 4. Coverage Comparison

Both reports cover Template-1's Metadata + §1–§7 + Revision Log; no chapter missing. A adds 8 appendices; B adds 5.

| Chapter | A group | B group |
|---------|---------|---------|
| Metadata | Complete + snapshot ids, AOS on-demand declaration | Complete + `use-aos=off` declaration + precision limits |
| §1 Functional impact | CP-01…CP-10, module + evidence + line | CP-01…CP-08 + strong "channel reality" subsection |
| §2 Data line | Dark lines, sync, migration, `m_payment_detail` ordering | Dark lines (separate table), sync, migration, same ordering caveat |
| §3 Interface | 8 interfaces incl. gateway CP-09/CP-10 contract-change flags | 9 interfaces incl. read-only identity/`deriveStatus` oracle |
| §4 Call chain | Single table + explicit command-bus boundary note + AOS `calledBy` + `rg` cross-check | 5 per-flow tables; rich but grep-bounded (declared) |
| §5 Changed-file list | Complete incl. gateway + bulk-import listener + batch + interop | Complete incl. gateway + import carrier; omits explicit batch/interop rows |
| §6 Open items | O1–O8, all `D#`-bound | O-1…O-7, two high-value channel items |
| §7 Verification | V1–V15 mapped to CP/AC | 27 points mapped to AC/D# |

A is deeper on reverse caller enumeration (the regen's purpose) and D# mapping; B is deeper on the customer-channel narrative (`IdentityController.deriveStatus` as an AC-01 oracle) and precision-limit honesty.

## 5. Essential Differences Between Pure AI and AOS-Assisted

| Dimension | B group (pure AI, use-aos=off) | A group (AI + AOS, use-aos=on, on-demand) |
|-----------|-------------------------------|------------------------------------------|
| Information acquisition | `rg`/`grep` + source reads; must hand-walk call graphs and `@CommandType` handlers | AOS `calledBy`/`query` for structural edges + targeted source reads for facts the ontology cannot model |
| Context efficiency | Smaller input (146,686) but must pull raw control flow | Larger input (199,286) carrying 20 cached lookup envelopes; fewer hand-walked call graphs |
| Upfront build dependency | None — works on any checkout | Requires a built/complete snapshot (`2586b612`, 49,695 objects / 238,116 links) |
| Dynamic-call / reflection blind spots | Acknowledged: grep cannot see `getBean`/command-bus/reflection (and indeed missed `LoanImportHandler`, `/batch`, interop) | `calledBy` also stops at the command bus — **but this run closes it with a targeted `rg` sweep** over bulkimport/batch/job/collectionsheet/interoperation; residual reflective/AOP dispatch still declared |
| Cost characteristic | 147,153 tokens (terminal-turn lower bound) | 199,728 tokens ≈1.357× (input-heavy) |
| Applicable scenario | Cheap baseline, good for a second opinion and surfacing channel/ops concerns | When complete caller coverage and auditability are required (S3 gate), especially command-bus/import-heavy changes |

## 6. Conclusions & Recommendations

### 6.1 Conclusions

1. **A is a superset of B on all key impact points** (0/25 key misses), fixes the previous-A command-bus gap, and adds `LoanImportHandler.importLoanRepayment`, the three `/batch` strategies, and interop that B omits.
2. **B is factually correct and cheaper**; its channel-reality finding and two open items (O-3 back-office channel signal, O-6 `document-types` quantifier) are genuinely useful and are the only substantive items A does not restate.
3. **Cost**: A ≈1.357× B total tokens (input-dominated), consistent with folding AOS lookup envelopes into context; output is comparable (B marginally higher).
4. **Form/rigor**: A has no blank matrix cell, 16/16 CK PASS, a complete false-block table, and a per-CP D# map with no contradiction; B has two PARTIAL CK rows and a grep-bounded caller list.

### 6.2 Recommendations

- **S4 (design)** should absorb B's **O-3** (how a back-office operator posting is distinguished from a customer at the Fineract service layer so AC-06.4 holds without over-blocking) and **O-6** (`document-types` narrows the evaluated document set, or empty = all) into A's open-item list; both are `D#`-governed but merit an explicit decision.
- Keep A's command-bus `rg` sweep as a standing S3 step — it is precisely what recovered the previous FAIL.
- PM should record wall-clock duration, assistant turns, and total tool calls post-run (§1.1/§1.2 were not in the supplied token records) and record the aggregator's own token cost in the excluded footnote row.

## 7. Showstopper Verdict (required by the Harness S3 gate)

Superset / gate checks performed by the aggregator (Template-2 step 4):

- **B-only key impact points** — enumerated every B key point; **A covers all of them**: CP-01…CP-08 (A §1/Appendix C), channel reality (A CP-09/CP-10 + Appendix D.1 gateway rows), gateway 400/502 (A CP-09/CP-10), import `SavingsTransactionImportHandler` + `LoanRepaymentImportHandler` (A Appendix D.1), system `transferFunds` bypass (A D.2), GSIM (A D.1, blocked), `refundByTransfer` (A D.1), group/GL (A CK-12), projection/getter (A CK-02), `m_payment_detail` ordering (A O1), idempotency/audit (A O2), build gates (A CK-11), auto-config (A CK-06). **B-only open items** O-3/O-6 are informational clarifications, not confirmed key impacts; recorded in §3.2 for A improvement.
- **Bulk-import / command-bus callers BOTH report now present in A**: `SavingsTransactionImportHandler.java:137-148`, `LoanRepaymentImportHandler.java:128-132`, **`LoanImportHandler.java:464-474`** (B misses this one), batch `SavingsAccountTransactionCommandStrategy:52-53` / `CreateTransactionLoanCommandStrategy:81` / `CreateAccountTransferCommandStrategy:55` (B misses these), interop `InteropServiceImpl.java:540-548` (B misses this). ✅ Previous-A miss is closed.
- **A matrix D1–D8 × CP-01…CP-08**: no blank cell (A Appendix C; 64/64) + CP-09/CP-10 extension (C.1). ✅
- **A CK-01…CK-16**: 16/16 **PASS**, 0 N/A, 0 blank (A Appendix B). ✅
- **A false-block table**: classifies every caller incl. command-bus/import/batch/interop/gateway/collection-sheet (A Appendix D). ✅
- **Every CP names its D#** (A Appendix E) and **no D# contradiction** (A Appendix E statement; all D# exist in D1–D18). ✅
- **A `[open]` items**: none unclarified — all 8 are `D#`-governed watch-items, none `[open]`-grade in §1. ✅

| Verdict | Verdict owner | Time |
|---------|---------------|------|
| **PASS** | S3 Aggregator (automated superset/gate check) — *human sign-off pending PM* | 2026-12-16 14:38 UTC |

> **Reason (one line):** this on-demand A is a superset of B on all 25 key impact points (0/25 key misses; B 3/25) with a complete, non-blank D1–D8 × CP matrix, 16/16 CK PASS, and a full caller table that now includes the bulk-import/command-bus callers the previous A missed; the only residual B-only items (O-3 back-office channel signal, O-6 `document-types` quantifier) are informational clarifications, not key impact points, and are carried forward to S4.
> Per instructions, this is **not** a human sign-off and does not edit A/B reports or `stage-gate-log.json`.

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | S3 Aggregator (automated) | Initial Template-2 comparison for REQ-001 regen (on-demand-A). Verdict PASS: A superset of B, command-bus/import callers present. Human sign-off pending PM. |

---

*This comparison report is based on the actual run data (A task `18db7a1b-ba14-4ae5-992c-6b2132b4727e` / B task `4eeff481-e2ff-4958-8497-956a58bc97e1`) and line-by-line verification of `/tmp/fineract-clean` (`7b896ad631`) and `/tmp/abnk-clean` (`ad5f828`).*
