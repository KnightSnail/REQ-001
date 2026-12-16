# Fineract / ABNK — S3 Impact Analysis Quality Comparison — REQ-001 REGEN (A: AI + AOS vs B: Pure AI)

> Compared: `./S3-impact-A.md` (`use-aos=on`, snapshot `2586b612` clean baseline) vs `./S3-impact-B.md` (`use-aos=off`, pure-LLM static analysis).
> Same requirement (`REQ-001`), same **clean** baseline (`fineract 7b896ad631` = `abnk/custom`; `abnk-system ad5f828`), same change points (CP-01…CP-08). Only variable = analysis mode. Aggregated: 2026-12-16 (regen run). Aggregator: this regeneration task.
> Machine artifact for A: `evidence-pack.json` (`s3-evidence-pack/v1`).

## 0. Executive Summary

| Dimension | A (AI + AOS) | B (pure AI) |
|---|---|---|
| Content accuracy | high; exact caller attribution (15 `transferFunds` callers, `gsimDeposit`/`loanChargeRefund` aliases) | high on anchors, lower on caller completeness |
| Rigor / thoroughness | 16/16 CK, matrix complete, false-block table exact | CK mostly PASS, 5 rows PARTIAL (build/import/group/idempotency/callers) |
| Duration | N/A (manual regen) | N/A (manual regen) |
| Token consumption | N/A — no alink task records | N/A — no alink task records |
| Unit cost | not comparable in this run | not comparable in this run |
| Overall | superset on caller enumeration; structural ground truth | competitive on line anchors; weaker on dynamic-caller completeness |

**One-sentence conclusion:** Both branches agree on every change point and the guard placement; AOS adds deterministic completeness of the reverse caller set (the `transferFunds` 15-caller fan-out and the `gsimDeposit`/`chargeRefund` aliases), which is exactly the surface pure-AI can only bound with `rg`.

## 1. Quantitative Comparison (measured)

### 1.1 Token & Duration

Data source: none — this is a **manual regeneration task**, not an alink Worker dispatch, so no task ids exist for `scripts/token_usage.sh` to read.

| Metric | A (AI + AOS) | B (pure AI) | Ratio |
|---|---|---|---|
| Total tokens | N/A — reason: no alink task record (manual regen) | N/A — same | N/A |
| Input / Output / Thought | N/A — same reason | N/A — same | N/A |
| Wall-clock duration | approximate; not instrumented (manual regen) | approximate; not instrumented | N/A |
| Total tool calls | A: 18 AOS jobs (14 cache hits) + source reads | B: `rg`/read only | not comparable |

> `N/A` here is **not** a `NO_USAGE_RECORD` case and **not** "not exposed": it is that this regeneration created **no alink task ids at all**, so there is no prompt-result record. Per D18/template, a real Worker run must populate this from `scripts/token_usage.sh`; that is out of scope for a manual regen and must not be fabricated.

### 1.2 Tool-Call Composition (methodology)

| Tool | A | B | Meaning |
|---|---|---|---|
| `aos` (query/link/count) | 18 jobs (14 cache hits) | 0 | A uses ontology relations; B forbidden |
| `rg`/`grep` | few anchor re-checks | primary (36 refs, handlers) | B's only structural tool |
| source reads | non-ontology facts (build, mapper, config) | same | both need source for D3/D4/D6/D7 |
| `s3_evidence_pack.sh` | 1 (builds compact pack) | 0 | A's deterministic extraction layer |

**Root cause:** A pulls structured relations (`calledBy` 15-caller set) from the graph; B must reconstruct the reverse set from text, which is why B's CK-16 is PARTIAL.

## 2. Content Accuracy Comparison

| Checkpoint | Ground truth | A | B | Verdict |
|---|---|---|---|---|
| deposit entry | `DepositSavingsAccountCommandHandler` | exact id + alias `gsimDeposit` | handler via `rg :40`; alias inferred | A |
| transfer shared writer | `transferFunds` many system callers | **exact 15 callers** | 36 static refs, ~10 files, dynamic gap flagged | A |
| FD/RD withdrawal is a different service | `DepositAccountWritePlatformServiceJpaRepositoryImpl.withdrawal` | implied by placement | explicit `WithdrawalFixedDepositAccountCommandHandler:41` | B (nice catch) |
| expiry/status columns | `ClientIdentifier:53-54,62-63` | source-read | source-read | both |
| business-date source | `DateUtils:238` | source-read | source-read | both |
| error contract | dedicated mapper needed (D8) | `PlatformDomainRuleExceptionMapper:44`+`ApiGlobalErrorResponse:74` | same | both |

### 2.1 Accuracy Summary
Both are accurate on the anchors. A is more complete on the caller graph; B surfaces the FD/RD "different service" nuance explicitly. No directional errors; no mis-located change points found in either.

### 2.2 Analysis Quality Metrics

| Metric | Definition | A | B | Notes |
|---|---|---|---|---|
| Miss rate — key points | other branch's key points not covered | 0/8 | 0/8 | both cover all 8 CPs |
| Miss rate — all points | incl. informational | low | low (misses exact caller count) | B's CK-16 PARTIAL |
| False positives | claimed CPs that are not real | 0/8 | 0/8 | both defensible |
| Precision/recall | recall of real impact points / precision | recall high, precision high | recall high on anchors, lower on dynamic callers | A wins completeness |
| Quality verdict | | more complete/auditable | strong anchors, weaker reverse-graph | A superset |

**Quality verdict:** A superset of B on the key impact points (recall 8/8 CPs; 15/15 `transferFunds` callers enumerated vs B's grep-bounded set); B is a valid adversarial baseline and contributed the FD/RD withdrawal distinction.

## 3. Rigor (Thoroughness) Comparison

### 3.1 Evidence Grading & Traceability

| Dimension | A | B |
|---|---|---|
| Evidence level | AOS ids + snapshot + command + `file:line`; `evidence-pack.json` cache-bound | `rg`/`file:line` only |
| Ontology object IDs | yes (`cls:`/`mtd:`/`intf:`/`table:`) | none (forbidden) |
| Query audit trail | cache files `/tmp/aos-REQ-001-*` + pack | none |
| Limitation disclosure | blind spots noted (overload/reflection) | explicit precision-gap note |

### 3.2 Open-Item List

| Dimension | A | B |
|---|---|---|
| Open-item count | 2 (legacy constant, gradle edge) | 3 (+ dynamic caller completeness) |
| Architectural trade-offs | SPI placement (D9) | same |
| Channel coverage | gateway enumerated from snapshot | gateway via rg |
| Bypass/idempotency | carried (D6/D15) | partial (CK-14 partial) |

### 3.3 Conclusion Rigor & Gating

| Dimension | A | B |
|---|---|---|
| Gate decision | PASS-ready (matrix complete) | PASS with PARTIAL flags |
| Additional artifacts | matrix, false-block table, D# map, pack | checklist skeleton, static false-block |

## 4. Coverage Comparison

| Chapter | A | B |
|---|---|---|
| Metadata | complete (snapshot ids) | complete (no snapshot) |
| §1 Functional | full | full |
| §2 Data line | projection-only proof | projection-only |
| §3 Interface | gateway + core | gateway + core |
| §4 Call chain | AOS exact | static, gap noted |
| §5 Changed files | complete | complete |
| §6 Open items | 2 | 3 |
| §7 Verification | V1–V11 | V1–V11 |

## 5. Essential Differences

| Dimension | B (pure AI) | A (AI + AOS) |
|---|---|---|
| Info acquisition | text search | graph relations |
| Context efficiency | reads many refs | compact pack (projected) |
| Upfront dependency | none | needs a complete snapshot |
| Dynamic/reflection blind spots | present | closed for `calledBy`/`mtd:` |
| Cost | cheap setup | snapshot + round-trips |
| Applicable scenario | quick pass | showstopper completeness |

## 6. Conclusions & Recommendations

### 6.1 Conclusions
1. Both branches agree on all change points and the guard **placement** (guard the customer command methods, not shared `transferFunds`).
2. AOS's decisive advantage here is **deterministic reverse-caller completeness** (15 `transferFunds` callers, `gsimDeposit`, `loanChargeRefund`).
3. B's static pass still contributes: it flags the FD/RD withdrawal using a different service and marks caller completeness as a residual risk.

### 6.2 Recommendations
- Ship A as the authoritative changed-file source for S4/S5/S6; keep B's FD/RD nuance in §5.
- Resolve A's open item on `dependencies.gradle` project edges (D9) at S4 before coding.
- For a true token/duration comparison, run this as an alink Worker dispatch (A/B/aggregator task ids) and fill §1.1 from `scripts/token_usage.sh` (D18).

## 7. Showstopper Verdict

- B has a key impact point missing from A → none found (A superset, 8/8 CPs, 15/15 `transferFunds` callers).
- A's `[open]` items not all clarified → none blocking for S3; the two A open items are design-time (SPI gradle edge, legacy constant) carried to S4, not S3 verdict blockers.
- **Verdict: PASS.**

| Verdict | Verdict owner | Time |
|---|---|---|
| PASS (technical; pending human sign-off) | Aggregator (REQ-001 regen) | 2026-12-16 (regen) |

## Revision Log

| Date | Reviewer | Content |
|------|----------|---------|
| 2026-12-16 | Aggregator (regen) | A/B comparison of the clean-baseline regeneration; verdict PASS (technical). Human sign-off not written. |
