# With-AOS (Worker A) — Call-Chain Analysis (REQ-001 regen, clean baseline)

> Task analyzed: Worker A `d5c63ef3-cb4b-4677-8efc-0161f3df1df3` (Amazing-Worker5).
> Data sources: A's alink task log (`/root/.alink/daemon-2026-12-16.log.2`), A's `evidence-pack.json` (d1/d5 jobs, snapshot `2586b612-f8b5-4458-912b-48f0bfae88be`), and source verification on `/tmp/fineract-clean` (`7b896ad631`).
> Purpose: explain the S3 aggregator's **FAIL** (A not a superset of B) by reconstructing the actual call chains, and locate exactly where the AOS reverse-call graph (`link calledBy`) stops.

## 1. What A actually captured (AOS `link calledBy`, snapshot 2586b612)

| Guarded method (guard insertion) | AOS `calledBy` returned (direct callers) | count |
|---|---|---|
| `SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit` (:281) | `DepositSavingsAccountCommandHandler.processCommand`; `gsimDeposit` (self) | 2 |
| `…withdrawal` (:354) | `WithdrawSavingsAccountCommandHandler.processCommand` | 1 |
| `…forceWithdrawal` (:419) | `ForceWithdrawalSavingsAccountCommandHandler.processCommand` | 1 |
| `LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment` (:982) | `LoanDownPaymentCommandHandler.processCommand`, `LoanGoodwillCreditCommandHandler.processCommand`, `LoanRecoveryPaymentCommandHandler.processCommand`, `LoanRepaymentCommandHandler.processCommand`, `makeGLIMLoanRepayment` | 5 |
| `…makeLoanRepaymentWithChargeRefundChargeType` (:1121) | `LoanChargeWritePlatformServiceImpl.loanChargeRefund`, `makeLoanRepayment` | 2 |
| `AccountTransfersWritePlatformServiceImpl.create` (:102) | `CreateAccountTransferCommandHandler.processCommand` | 1 |
| `AccountTransfersWritePlatformServiceImpl.transferFunds` (:285) | 15 callers (COB tasklets, FD/RD closure, disbursal, guarantor, charge) — all system | 15 |

A stopped the recursion at the `*CommandHandler.processCommand` level and treated it as the entry point (class name contains `…CommandHandler`). That is the boundary where the analysis broke.

## 2. The structural gap: the command bus is invisible to the static call graph

Calling `calledBy` one hop higher than A did returns **empty**:

```
aos link calledBy --src "mtd:…DepositSavingsAccountCommandHandler.processCommand(:JsonCommand)"   → 0
aos link calledBy --src "mtd:…LoanRepaymentCommandHandler.processCommand(:JsonCommand)"            → 0
```

Reason (source-verified): every command (HTTP resource, batch API, **bulk import**, scheduler) is dispatched by the same runtime pipeline, and the handler is resolved by **Spring bean lookup on an interface**, not by a direct method call:

- `NewCommandSourceHandler` interface — `fineract-core/…/commands/handler/NewCommandSourceHandler.java:24`
- `PortfolioCommandSourceWritePlatformServiceImpl.logCommandSource(...)` — `:61` (holds `CommandProcessingService processAndLogCommandService`, `:55`)
- `SynchronousCommandProcessingService` → `applicationContext.getBean(<handlerBeanName>, NewCommandSourceHandler.class)` then `.processCommand(...)` (e.g. `SynchronousCommandProcessingService.java:318+`, result persisted at `:159`)
- `CommandHandlerProvider.getHandler(entity, action)` — `:91`; `return (NewCommandSourceHandler) applicationContext.getBean(registeredHandlers.get(key))` — `:99`
- … → `DepositSavingsAccountCommandHandler.processCommand` → `SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit` (:281)

Because the last hop into `processCommand` is a **Spring application-context `getBean` + interface dispatch**, the AOS static call graph has **no inbound edge** to `processCommand`. `calledBy` recursion therefore dead-ends at the command handler, and everything *above* the bus (HTTP resources AND bulk-import handlers AND bus-driven schedulers) is unreachable from the guarded method.

## 3. Reconstructed full call chains

### 3.1 Direct command path (A saw only the last two hops)
```
[HTTP/API resource or batch]  ── builds CommandWrapper ──►
PortfolioCommandSourceWritePlatformServiceImpl.logCommandSource(CommandWrapper)      [:61]
  → SynchronousCommandProcessingService (processAndLogCommandService)                [:55]
      → CommandHandlerProvider.getHandler(entity, action)                             [:91]
          → applicationContext.getBean(handlerBean, NewCommandSourceHandler.class)    [:99]   ← INTERFACE / Spring
              → DepositSavingsAccountCommandHandler.processCommand(JsonCommand)               ← AOS sees deposit←handler
                  → SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit(savingsId, cmd) [:281]  ← GUARD HERE
```
AOS edges visible: `deposit ← DepositSavingsAccountCommandHandler.processCommand`. Not visible: every hop above `getBean`.

### 3.2 Bulk-import path (A missed this entirely — the FAIL cause)
```
SavingsImportHandler.process(...)                                                   [bulkimport/savings/SavingsImportHandler.java]
  → commandsSourceWritePlatformService.logCommandSource(commandRequest)             [:358, :373, :389]
       ── same bus as above ──► CommandHandlerProvider.getHandler → getBean(NewCommandSourceHandler)
           → DepositSavingsAccountCommandHandler.processCommand
               → SavingsAccountWritePlatformServiceJpaRepositoryImpl.deposit        [:281]  ← GUARD

LoanRepaymentImportHandler.process(...)                                             [bulkimport/loanrepayment/LoanRepaymentImportHandler.java]
  → commandsSourceWritePlatformService.logCommandSource(commandRequest)             [:132]
       ── same bus ──► … → LoanRepaymentCommandHandler.processCommand
           → LoanWritePlatformServiceJpaRepositoryImpl.makeLoanRepayment            [:982]  ← GUARD
```
`SavingsImportHandler` holds `PortfolioCommandSourceWritePlatformService commandsSourceWritePlatformService` (`:66`); `LoanRepaymentImportHandler` likewise (`:58`). Both submit the **same** commands as the HTTP flow through the **same** bus, so they reach the guarded methods — but only via the interface dispatch that AOS cannot traverse.

## 4. Why A missed it (log evidence)

A's task log contains **0** occurrences of `ImportHandler` and **0** of `logCommandSource`:
```
[task=d5c63ef3…] ImportHandler mentions: 0
[task=d5c63ef3…] logCommandSource mentions: 0
```
A did not perform the mandatory `rg` cross-check (R2/D5/CK-16) over bulk-import handlers and the command bus; it relied on `calledBy` alone, which is structurally blind above the handler. Result: the bulk-import callers (`SavingsImportHandler`, `LoanRepaymentImportHandler`) and the back-office channel gap (B's O-3) were omitted → A is not a superset of B → **S3 gate FAIL**.

## 5. Classification of the reconstructed callers (per D2/D3/D6)

| Caller | Reaches guarded method? | Intent | Decision |
|---|---|---|---|
| `DepositSavingsAccountCommandHandler` (customer/batch HTTP) | yes | block expired customer | **blocked** (D2) |
| `WithdrawSavingsAccountCommandHandler`, `ForceWithdrawalSavingsAccountCommandHandler` | yes | block | **blocked** (D2) |
| `LoanRepaymentCommandHandler` (REPAYMENT, not recovery/refund) | yes | block | **blocked** (D4) |
| `LoanRecoveryPaymentCommandHandler`, `LoanChargeRefundCommandHandler`, `loanChargeRefund`, `LoanGoodwillCreditCommandHandler`, `LoanDownPaymentCommandHandler` | yes | correction/refund/recovery | **exempt** (D4) |
| `CreateAccountTransferCommandHandler` | yes | block by source owner | **blocked** (D5) |
| `SavingsImportHandler` (bulk import → deposit/withdrawal) | yes (via bus) | system/back-office import | **exempt via origin carrier** (D6) — but MUST be enumerated |
| `LoanRepaymentImportHandler` (bulk import → repayment) | yes (via bus) | system import | **exempt via origin carrier** (D6) — but MUST be enumerated |
| `transferFunds` 15 system callers (tasklets/FD closure/disbursal/guarantor) | yes | system | **exempt** (D3); guard sits on `create`, not `transferFunds` |

## 6. Conclusion

1. The guard insertion points are correct (`deposit :281`, `withdrawal :354`, `forceWithdrawal :419`, repayment `:982/:1121`, transfer `create :102`), and AOS maps `service ← commandHandler` correctly.
2. The AOS static reverse-call graph **cannot cross the command-bus interface boundary** (`applicationContext.getBean(…, NewCommandSourceHandler.class)`), so everything above the handler is invisible to `calledBy` — HTTP resources, **bulk-import handlers**, and bus-driven schedulers alike.
3. Therefore the **mandatory `rg`/source cross-check** (R2 · D5 · CK-16) is not optional: it is the only way to enumerate callers above the bus. A skipped it (0 log hits) and so missed the bulk-import handlers → superset FAIL.
4. Fix for S3 re-run of A: after the `calledBy` set per guarded method, run
   `rg -n "<guardedMethod>|logCommandSource|<CommandHandler>" …` across `bulkimport/importhandler/**`, `**/job/**` tasklets, and `**/api/**` resources; classify every hit blocked/exempt (D2–D6) and add them to the false-block table before returning.
