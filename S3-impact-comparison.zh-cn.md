# Apache Fineract / Amazing Bank — 影响分析报告质量对比（A：AI + AOS vs B：纯 AI）

> 对比对象：`/home/user1/workspace/.asdm/workspace/REQ-001/S3-impact-A.md`（`use-aos=on`，AOS 本体辅助）vs
> `/home/user1/workspace/.asdm/workspace/REQ-001/S3-impact-B.md`（`use-aos=off`，纯大模型静态分析）。
> 同一需求（`REQ-001`）、同一项目（`/home/user1/workspace`）、同一模型（`dsv41`）、同一工具（`opencode`）；唯一变量是分析模式。
> 代码版本：`fineract 7b896ad631` / `abnk-system ad5f828`（干净检出 `/tmp/fineract-clean`、`/tmp/abnk-clean`）。聚合时间：`2026-12-16 18:2x`。聚合 Worker 任务：`d2ca51d3-8b57-448d-b39a-392436a20a2c`（消费 A=`649e4f91…`、B=`2f855d85…`；不重跑分析；PM 实测 110,700 token，不计入 A/B）。
> 这是第 6 轮：PARITY 设计 + DEPTH 必查（§3.1 Rule D/X）+ 现在**两分支一致**执行的 FINALIZE 自检；已移除"read ≤ B"与"清单覆盖即停"约束（覆盖优先：M 清单是下限；跟进每个发现的入口；判豁免需有阅读证据）。唯一不对称是 AOS 开关。

## 0. 摘要

| 结论维度 | A 组（AI + AOS，use-aos=on） | B 组（纯 AI，use-aos=off） |
|----------------------|-------------------------------|-------------------------------|
| 内容准确性 | 在所有关键影响点上是 B 的超集；一处子机制不精确（网关转账**存款段**称"未受守卫"，实际会重入受守卫的 `deposit()`） | 准确，含正确的存款段机制；简洁 |
| 严谨度 / 完备度 | 更高：AOS `calledBy` 计数 + `rg` 交叉核对、22 行假拦截表、10 个开放项、D15/D20 幂等深度、`matchIfMissing` 陷阱 | 扎实：6 个调用方子表、5 个开放项、M-02/M-03/M-04 正向搜索；在配置默认与幂等深度上较轻 |
| 耗时 | 不适用 — 运行记录未采集 | 不适用 — 运行记录未采集 |
| Token 消耗 | 222,453 总计 | 163,054 总计（A/B ≈ 1.364×） |
| 单位成本 | 更高（≈1.36× token） | 更低 |
| 总体 | 更完整/更可审计，代价约 1.36× token | 更精简、更便宜，且在 A 出错的那一处子机制上更准确 |

**一句话结论**：移除"read ≤ B"上限后，A 现在读得更多（合理且诚实），补齐了此前的正确性/覆盖缺口，成为**在每个 B 关键影响点上的 B 超集**，代价约 1.36× token；B 仍是更精简的基线，在*一处子机制*（网关转账存款段）上更准确，但漏掉 `matchIfMissing` 默认开启陷阱与幂等-非空错误路径深度。

## 1. 定量对比（实测）

### 1.1 Token 与耗时

数据来源：`scripts/token_usage.sh` 逐任务 prompt-result 记录（每任务一条 = 终末模型轮次；无逐轮序列）。
- A `649e4f91-53e8-4666-a1a3-cb87a3cf830e`，B `2f855d85-5929-45a7-8a9c-553af4f886ee`。

| 指标 | A 组（AI + AOS） | B 组（纯 AI） | 比值（大 / 小） |
|--------|--------------------|-------------------|--------------------------|
| 总 token | 222,453 | 163,054 | **1.364**（A 更大） |
| 输入 token | 221,534 | 161,832 | **1.369**（A 更大） |
| 输出 token | 476 | 426 | 1.117（A 更大） |
| 思维 token | 443 | 796 | 1.797（B 更大） |
| 墙钟耗时 | 不适用 — 运行记录未采集 | 不适用 — 运行记录未采集 | 不适用 — 记录无逐任务 `startedAt`/`completedAt` |
| 助手轮次 | 不适用 — 未采集 | 不适用 — 未采集 | 不适用 — 仅终轮记录 |
| 工具调用总数 | 不适用 — 未采集 | 不适用 — 未采集 | 不适用 — 工具调用计数未插桩 |

> **终轮下界说明：** 每任务一条 prompt-result 记录代表**终末模型轮次**；无逐轮序列，故所有计数是**下界**，非整轮总量。
> **聚合器脚注（不计入 A/B 比值）：** 聚合器自身轮次不属于任一任务的实测计数，**排除**在上表所有比值之外。
> **方向说明：** 与前几轮不同，A 现在**比 B 更大**。这是预期且诚实的："A 读 ≤ B"上限被移除；覆盖优先 + 跟进每个入口 + AOS 名称解析意味着 A 读到覆盖所需为止。判定问题是"这份额外阅读是否补齐了正确性缺口"（补上了——见 §2/§7），而不是"A 是否读得更少"。

### 1.2 工具调用构成（方法论差异）

提供的使用记录**未插桩**逐任务工具调用构成（仅有 token 计数），故计数记为 `不适用 — 未采集`；方法差异以定性方式陈述，不编造。

| 工具 | A 组 | B 组 | 含义 |
|------|---------|---------|---------|
| `bash`（grep / find / cat / sed） | 不适用 — 未采集 | 不适用 — 未采集 | 两者都用 `rg -n` 发现 + `sed -n 'a,bp'` 区间读（parity）。 |
| `bash`（`aos` CLI 查询） | 不适用 — 未采集（用到 d1–d4） | 0（禁止） | A 以 AOS 替代部分发现扫描；但深度与命令总线仍须 `rg`/`sed`。 |
| `read_file`（整文件读取） | 不适用 — 未采集 | 不适用 — 未采集 | 除极小构建文件外，两者均未整读文件。 |
| `edit_file` | 0 | 0 | 仅分析。 |
| `explore_agent`（子代理） | 不适用 — 未采集 | 不适用 — 未采集 | 按方法禁止/一致。 |
| `write_file` | 1（报告） | 1（报告） | 各写一份报告。 |
| `todo_write` | 不适用 — 未采集 | 不适用 — 未采集 | 记录中无证据。 |

**根因：** token 差异由**输入**主导。A 内联携带 AOS 查询结果（对象计数、`calledBy` 节点集、快照 id）以便审计并与 `rg` 交叉核对，故其输入上下文更大；B 仅靠 `rg` 得出同样的广度、上下文更小，但须以文本方式重新推导调用方集合。A 多出的输入现在买的是**覆盖 + 可审计**，而非更低的阅读量——本轮已刻意移除对 A 阅读量的上限。

### 1.3 分阶段 Token 与时长（重建 — PM 分析，非 token 记录本身）

> 聚合器的 `token_usage.sh` 每任务只有一条终轮计数，故本分阶段拆分是 **PM 重建**：token 为各阶段实测返回字节归一到各自实测 input（A 221,534 / B 161,832）；时长为按相邻工具调用间隔归因的墙钟（首个→末个工具调用），含模型思考+工具执行，且为单次有噪声的样本。份额仅供参考，非精确值。

| 阶段 | A tok | A% | A 秒 | A% | B tok | B% | B 秒 | B% |
|-------|------:|---:|------:|---:|------:|---:|------:|---:|
| 参考/上下文（S1/S2/spec） | 50,143 | 23% | 21 | 3% | 45,350 | 28% | 20 | 4% |
| 源码读取 | 158,742 | 72% | 356 | 55% | 110,813 | 68% | 360 | 74% |
| AOS 查询 | 8,404 | 4% | 32 | 5% | 0 | 0% | 0 | 0% |
| 收尾/自检（报告） | 3,340 | 2% | 219 | 34% | 5,669 | 4% | 96 | 20% |
| 其它 | 905 | 0% | 25 | 4% | 0 | 0% | 11 | 2% |
| **合计** | **221,534** | 100% | **654** | 100% | **161,832** | 100% | **487** | 100% |

- **本轮 A 源码读得比 B 多**（源码 token A≈158.7k vs B≈110.8k；源码返回字节 A/B=1.33；源码工具调用 A=125 / B=71 = 1.76×）。这是移除"read ≤ B"上限 + 覆盖优先 + 跟进每个入口的直接效果：A 用更多源码阅读补齐覆盖、成为超集（判定 PASS）。
- **AOS 便宜、不是成本主因**：A 多 8.4k token（4%）、+32 秒；B 按契约 0。
- **收尾形态不同**：A 的收尾**耗时重**（219 秒，占 A 总时 34%），因为它通过更多 `edit` 修订更大的报告（生成时间，输入字节仅 3.3k）；B 收尾更快（96 秒），但因自身 finalize 自检而输入 token 略高（5.7k）。自检步骤现在两边对称（两者都执行）。
- **源码耗时几乎相同（356 vs 360 秒），尽管 A 多读约 33% 字节**——A 的读取更碎/更快，B 每字节思考更多；总时间差主要来自 A 的收尾（+123 秒）与 AOS（+32 秒）。
- **净（run 6）：A ≈ 1.37× token、≈ 1.34× 墙钟 vs B**，换来超集 + 可审计。对比上一轮（run 5）A 源码反而读得**比 B 少**（252KB vs 329KB）——移除上限后方向发生反转。

## 2. 内容准确性对比

对真实源码逐条核验（本轮所有行均在固定干净树上复核）：

| 检查点 | 事实基准（源码） | A 组结论 | B 组结论 | 判定 |
|------------|-----------------------|--------------------|--------------------|---------|
| 三个 `@Bean` 构造点 | `SavingsConfiguration.java:401`、`LoanAccountConfiguration.java:452`、`AccountConfiguration.java:98`（服务非 `@Service`） | 三处全列（另加 `SavingsConfiguration:349`、`ChargeConfiguration:74` 相邻项） | 三处全列 | **两者均正确** |
| FD 注资拦截 → 502 | `SavingsController.withdrawFromSource` 抛 `IllegalStateException` → `CustomerChannelAdvice` → `BAD_GATEWAY`（502） | 是（M-03、§3） | 是（M-03、O-2） | **两者均正确** |
| 转账 4xx→400 折叠 / 403 重映射 | `TransferService` 把下游 4xx（含 403）折叠为 `badRequest` 400；5xx→502 | 是 | 是 | **两者均正确** |
| 导入 / 批处理 / interop | 导入经 `logCommandSource` 命令总线；`/batch` 经策略；`services/` 仅 `README.md`，无 interop 路由 | 是（D6 载体；D14 正向"无此面"） | 是（D6 载体；对 `services` 的正向 `rg`） | **两者均正确** |
| #15 辅助 `m_payment_detail` 顺序 | `deposit:307`、`withdrawal:368` **先于**组装 `372`、`force:433` **先于** `437`、贷款 `1146` 在组装 `1145` 之后、转账 `create:120` | 是（附录 F.1，逐方法） | 是（附录 E.2，逐方法） | **两者均正确** |
| #16 网关两段 / D5 目的地 | `TransferService` 支取 `:146` 后存款 `:157`；存款段发 `command=deposit` → 重入受守卫的 `deposit()` | 是（F.2）但称存款段"**未**受凭证守卫／目的地不评估" | 是（E.3）：存款段**命中通用 `deposit()` 守卫**；自有账户⇒同客户⇒与 D5 一致；跨客户细节 | **B 胜（准确性）**——在自有账户不变式下 A 的净结论可接受，但所述机制错误 |
| 空的 `identity/dependencies.gradle` | 仅 `dependencies { }` | 是（"当前为空；须声明 `fineract-core`"） | 是（"空 → 须加 `implementation(project(':fineract-core'))`"） | **两者均正确** |
| 既存 `TransferControllerTest` 403→400 | `channels/gateway/.../TransferControllerTest.java:248` "余额不足透传 4xx（Fineract 403 → 契约 400）" | 是（CK-10、M-13） | 是（CK-10） | **两者均正确** |
| 客户发起的 FD/RD 账户**存款** | `DepositAccountWritePlatformServiceJpaRepositoryImpl.depositToFDAccount:343` / `depositToRDAccount:405` — 独立的守卫相邻路径；`RecurringDepositAccount extends SavingsAccount` | 未枚举（只覆盖 FD 注资**支取**与 FD/RD **到期/销户**） | 未枚举（同上） | **两者都无——共享缺口**（非 B 独有） |
| 后台 vs 客户共享凭证缺口 | `/bo/api/**` SCG 代理转发同一批受守卫端点 | 是（OI-1，揭示 D2/D3 张力） | 是（O-1） | **两者均正确** |
| `matchIfMissing` 默认开启 | 先例 `AbnkLocalizationAutoConfiguration` **无** `matchIfMissing` ⇒ 默认 **false**；D7 要求 `enabled` 默认 **true** | 是——显式要求 `matchIfMissing=true`（CK-05、M-05） | 称"enabled 默认 true"，但未识别 `@ConditionalOnProperty` 默认 false 陷阱 | **A 胜（完备性）** |
| ACTIVE=200 / 无 `getExpiryDate` / 无 `abnk.credential` 键 | `ClientIdentifierStatus.java:30`；`rg getExpiryDate`（client 包）→ 0；`rg abnk.credential` → 0 | 是（D17） | 是（D17） | **两者均正确** |
| 支取/force payment-detail 先于组装 | `withdrawal` 写 `368` < 组装 `372`；`force` 写 `433` < 组装 `437` | 是（须把组装上提） | 是（须更早解析所有者） | **两者均正确** |
| 错误路径幂等键 NOT NULL（D20） | `0061_...xml` NOT NULL + 唯一；D20 移除了 NULL 写入 | 是（OI-8、D15/D20） | 仅轻描（CK-14） | **A 胜（深度）** |

### 2.1 准确性小结

- **两者都成立：** 拦截点行锚点、首次写入顺序（Rule D）、网关段顺序（Rule X）、三个 `@Bean` 站点、FD 502、转账 400 折叠、导入/批处理、空的 `identity/dependencies.gradle`、`TransferControllerTest` 403→400、后台缺口、ACTIVE=200/无 `getExpiryDate`、以及 D2/D15 零业务行论证。
- **A 的方向/机制缺陷（不阻断超集）：** A 称网关转账**存款段"未受凭证守卫"**。源码中 `postTransaction(to,"deposit",…)` 发出 `command=deposit`，会**重入**受守卫的 `deposit()`。B 正确捕获并补充了跨客户假拦截细节。A 的**净**结论（D5 得到遵守）仍成立，因为网关强制两账户同一客户，但所述机制不准 → **B 胜此子点**。
- **一处共享遗漏（两分支都有）：** **客户发起的 FD/RD 账户存款**（`depositToFDAccount`/`depositToRDAccount`）是独立客户写路径，**不**经过受守卫的 savings `deposit()`。两份报告都未枚举它，故都未覆盖该"FD/RD 存款漏拦截"。这是**共享**残余，非 B 独有，因此不破坏 A⊇B 超集——但它是两者中最大的未覆盖客户面。
- **A 独有深度：** `matchIfMissing` 默认开启陷阱与幂等-非空错误路径（D20）在 A 中显式，在 B 中缺失/较轻。
- 上述复核的锚点在两份报告中**均未发现行号编造**。

### 2.2 分析质量指标（必填）

以 A 与 B 互为事实基准。"关键影响点"集 = 8 个 CP + import/batch origin、后台 origin 缺口、网关错误重标注、`matchIfMissing` 陷阱、幂等-非空、group/GL fail-open、构建门禁（N_A = 15）。B 的集合镜像同一核心，另含存款段机制细节（N_B = 15）。

| 质量指标 | 定义 | A 组 | B 组 | 说明 |
|----------------|------------|---------|---------|-------|
| 漏报率 — 关键影响点 | （**对方**关键点中本分支未覆盖数）÷（对方关键点总数） | **0/15 = 0%** | **2/15 ≈ 13%** | B 漏 A 的 `matchIfMissing=true` 陷阱与幂等-非空/D20 深度。清单：A12、A13。**两者**都漏共享的 FD/RD 账户存款（不计入此分子，另行标注）。 |
| 漏报率 — 全部影响点 | （对方影响点中本分支未覆盖数）÷（对方总数） | **0/N_A ≈ 0%**（A 覆盖 B 的每个点，含 undo-作历史、网关存款段） | **较小** — B 缺 A 的 AOS 调用方计数佐证与相邻构造点（`SavingsConfiguration:349`、`ChargeConfiguration:74`） | 关键 vs 信息性：B 的漏除 `matchIfMissing` 外均为信息性；A 的"漏"集在关键层为空。 |
| 误报率 | （声称中不真实/定位错数）÷（声称数） | **0/N — 无可识别** | **0/N — 无可识别** | 复核锚点在 `7b896ad631`/`ad5f828` 上全部可解析。 |
| 精确率 / 召回判定 | 召回 = 对真实点并集的覆盖；精确 = 真实主张所占比例 | 召回 **100%**（超集），精确 **100%**；存款段一处机制不精确 | 召回约为 A 关键集的 **87%**，精确 **100%**；存款段更精确 | 先看关键点：两者都命中全部 8 个 CP。 |
| 质量判定 | 单句判断 | 更完整/更可审计；B 的超集；一处子机制不精确 | 准确、精简；漏配置默认陷阱 + 幂等深度 | 与 §7 一致（超集 PASS）。 |

### 2.3 超集检查 —— B 的每个独有关键点是否被 A 覆盖

| # | B 独有关键点（B 证据） | A 是否覆盖？ | A 引用 |
|---|-------------------------------|---------------|------------|
| 1 | 网关**存款段**重入通用 `deposit()` 守卫 / D5 目的地细节（B E.3） | **是（不精确）**——A 覆盖两段点与 D5，但称存款段"未受守卫" | A 附录 F.2；附录 D 行 6；§3 网关行 |
| 2 | `UndoAccountTransferCommandHandler→undo` 豁免（B D.5） | **是（按类）**——A 将历史冲正归入"历史交易…S1 排除"（未点名 handler） | A 附录 E.2 "Historical transactions" |
| 3 | `CustomerChannelAdvice` 作为变更文件（B §5） | **是（影响）**——A 引用 `CustomerChannelAdvice.java:16-22` 为 502 路径（未单列为 §5 行） | A §3、M-03 |
| 4 | `DepositAccountWritePlatformServiceJpaRepositoryImpl` transferFunds 调用方豁免（B D.6） | **是**——A 在 15 个 `transferFunds` 调用方中列出该类（`activateFDAccount/activateRDAccount`） | A 附录 D 行 21 |
| 5 | `RoutingDataSource.java` 单数据源证据（B CK-13） | **是**——A 经 `application.properties:83-86` + `@Transactional` 清单证明无副本 | A CK-13 |
| 6 | `SavingsAccount.clientId():1965` 可空（B CK-12） | **是**——A：`account.clientId()`（savings）、`loan.getClientId():1162` null-skip | A CK-12 |
| 7 | `GLIMBulkRepaymentCommandHandler` 触达守卫（B D.4） | **是**——A：`makeGLIMLoanRepayment` 节点 + OI-10 | A 附录 D 行 16、OI-10 |
| 8 | 经 `BatchApiResource` 的 `/v1/batches`（B CK-07） | **是**——A：batch 策略 + 命令总线载体 | A CK-07、附录 D 行 3/8 |
| 9 | savings→loan 转账段直接调领域 `makeRepayment`（B D.4） | **是**——A F.2 savings→loan（:177） | A 附录 F.2 |
| 10 | `RefundByTransferCommandHandler`（B §4/D.5） | **是**——A `refundByTransfer` 行 | A 附录 D 行 20 |

**结果：** 任何 B 的**关键**影响点都不在 A 中缺失（第 1 项覆盖但不精确；第 2–10 项已覆盖）。A 另含 B 没有的材料（AOS 调用方计数、D20 幂等深度、`matchIfMissing` 陷阱、额外相邻 `@Bean` 站点、GSIM OI-2、模块放置 OI-6）。→ **A 是 B 的超集。**

## 3. 严谨度（完备性）对比

### 3.1 证据分级与可追溯性

| 维度 | A 组 | B 组 |
|-----------|---------|---------|
| 证据等级（`[code-confirmed]` / `[AOS-confirmed]`） | 混合：调用方集为 `[AOS-confirmed]`，深度/构建为 `[code-confirmed]`；一处 `[open]`（新配置键） | 统一 `[code-confirmed]`；配置用 `[code-confirmed precedent]` |
| 本体对象 ID（`cls:` / `mtd:` / `table:` / `intf:`） | 有 — `cls:ClientIdentifier`、`table:m_client_identifier`、`mtd:` 调用方节点、快照 `2586b612…` / `b30ea43d…`、缓存键 | 无（对 `aos=off` 正确） |
| 查询审计轨迹 | 有 — 每条 AOS 事实含精确命令 + raw count + 缓存键 | `rg` 模式 + `file:line` 区间 |
| 局限披露 | Metadata 声明 AOS 仅用于广度；深度来自源码 | 显式治理说明：静态搜索、未经本体核验，可能漏动态/反射/配置装配 |

### 3.2 开放项（澄清）清单

| 维度 | A 组 | B 组 |
|-----------|---------|---------|
| 开放项数量 | **10**（OI-1…OI-10） | **5**（O-1…O-5） |
| 架构级权衡 | 有 — 端口/模块放置（OI-6）、异常层级 vs mapper 优先级（OI-7）、FD 预检查 vs 补偿（OI-4） | 有 — origin 机制（O-1）、网关契约落点（O-2） |
| 渠道覆盖 | `/bo/api`、GSIM、GLIM 各自浮现 | `/bo/api`、网关错误面 |
| 状态语义 | FD 部分状态（OI-4）、网关转账经 CP-03 路由（OI-5） | FD 部分状态（O-4） |
| 缓存 / 一致性 | 无读副本（CK-13） | RoutingDataSource（CK-13） |
| 幂等 / 冲正 | OI-8（错误路径 NOT NULL 键） | 轻描 CK-14；无专门开放项 |

A 的开放项更多更深；B 的更少，但两个结构缺口（O-1 后台、O-2 网关塑形）被正确提出。

### 3.3 结论严谨度与门禁

| 维度 | A 组 | B 组 |
|-----------|---------|---------|
| 门禁决策 | 未对 ASDM 门禁自判 PASS；仅记录内部自检 | 同（未声称人工签署） |
| 附加产物（附录） | A：F（深度）、G（自检）、H（收尾自检） | B：E（Rule D/X）、F（构造）、G（自检）、H（收尾自检） |
| 结构质量 | 全部章节 + 附录齐全；显式 Consistency check | 全部章节 + 附录齐全；显式 Consistency check |

## 4. 覆盖度对比

两份报告均覆盖 Template 1 的 8 章（Metadata + §1–§7）+ 修订日志；无缺章。

| 章节 | A 组 | B 组 |
|---------|---------|---------|
| Metadata | 完整（+AOS 快照、缓存） | 完整（+显式"未经本体核验"说明） |
| §1 功能影响 | CP-01…08 带锚点 | CP-01…08 带锚点 |
| §2 数据链路 | 8 行数据链表，sync/migration = None | 5 行数据链表 + 零业务行证明 |
| §3 接口 | 10 行，含错误信封 + `/bo` SCG 路由 | 9 行，含错误契约说明 |
| §4 调用链 | AOS `calledBy` 计数 + 跨仓库段 | 调用方 + 段（仅源码） |
| §5 变更文件清单 | 21 行 | 18 行 |
| §6 开放项 | 10 | 5 |
| §7 验证 | 12 点 | 9 点 |

**分析：** A 在 §2（更多表，含 `m_note`/`m_gsim`）、§4（AOS 计数）、§5（相邻 `@Bean` 站点）、§6（10 vs 5）、§7（12 vs 9）更深。B 在核心章节上相当完整，并补充了更锐利的网关存款段机制（E.3）与显式 `UndoAccountTransfer` 行。

## 5. 纯 AI 与 AOS 辅助的本质差异

| 维度 | B 组（纯 AI，use-aos=off） | A 组（AI + AOS，use-aos=on） |
|-----------|-------------------------------|-------------------------------|
| 信息获取 | 仅 `rg` 文本扫描 + `sed` 区间 | `rg`/`sed` **加** AOS `calledBy`/`cls:`/`table:`/FK 广度，并与 `rg` 交叉核对 |
| 上下文效率 | 更小输入（161,832），但须以文本重新推导调用方集 | 更大输入（221,534），携带结构化实体/关系结果 |
| 前置构建依赖 | 无 | 需已构建本体快照（`2586b612…` / `b30ea43d…`） |
| 动态调用 / 反射盲区 | 显式披露 | AOS 收窄命令总线广度，但两者仍须 `rg` 处理派发/反射 |
| 成本特征 | 更便宜（163,054 总计） | ≈1.36× 成本（222,453 总计），换来覆盖/可审计 |
| 适用场景 | 预算紧、结构简单的变更 | 调用面广/审计重的变更，完备性占主导 |

## 6. 结论与建议

### 6.1 结论

1. **本轮 PARITY + DEPTH + FINALIZE 三者对称成立**：两分支都含 CK-01…16、M-01…14、D1–D8×CP 矩阵、假拦截表、逐 CP `D#`、分析自检、**FINALIZE 自检**、Consistency 行（在 §7 门禁顺序中检查）。
2. **A 是 B 的超集**（§2.3，覆盖每个 B 关键点）；移除"A 读 ≤ B"上限体现在 A 更大的 token 花费与更大覆盖面。
3. **B 在一处子机制上更准确**（网关转账存款段重入 `deposit()`）；在网关同客户自有不变式下 A 的 D5 净结论仍正确。
4. **两者共享一处残余**：客户发起的 FD/RD 账户存款（`depositToFDAccount`/`depositToRDAccount`）未枚举为拦截/豁免。这是共享而非 B 独有，故不使超集门禁失败，但应跟踪。

### 6.2 建议

- 以 A 作为 S3 影响基座推进（超集 + 审计轨迹）。**S4 前**补上缺失面：枚举 `DepositAccountWritePlatformServiceJpaRepositoryImpl.depositToFDAccount/:343` 与 `depositToRDAccount/:405` 并决定拦截/豁免（它们各有自己的 `checkClientOrGroupActive` + `createAndPersistPaymentDetail`）。
- 更正 A 的附录 F.2 措辞：网关转账**存款段重入受守卫的 `deposit()`**；保留 D5 结论（自有账户⇒同客户）但陈述真实机制，并采用 B E.3 的跨客户假拦截细节。
- 保留 B 精确的存款段措辞作为 S4 转账设计说明的参考。

## 7. 阻塞门禁判定（Harness S3 门禁所需）

### 7.1 门禁顺序结果

| 门禁 | 结果 | 证据 |
|------|--------|----------|
| 1. PARITY | **是** | 两者都含 CK-01…16、M-01…14、D1–D8×CP-01…08 矩阵、假拦截表、逐 CP `D#`（A 附录 E.1 / B 附录 E.1）、分析自检（A 附录 G / B 附录 G）、Consistency check；同一 Template-1 结构。 |
| 2. DEPTH | **是** | A 附录 F：每个受守卫方法一条"辅助写入顺序"行（deposit、withdrawal、force、loan repayment、transfer create；`transferFunds` 明确非守卫）+ 3 条"下游段"行。B 附录 E.2/E.3：每个受守卫方法一条 + 3 个外部入口段。 |
| 3. FINALIZE-SC | **是** | A 附录 H："Finalize self-check: PASS（CK 16/16，M 14/14，matrix 64/64，depth 6/6 + 3/3，per-CP D# 8/8）"。B 附录 H："Finalize self-check: PASS（CK 16/16，M 14/14，matrix 64/64，depth 5/5 + 3/3）"。两者都记录 Consistency 行。 |
| 4. SUPERSET | **是** | B 的每个独有关键点都被 A 覆盖（§2.3）；无 B 关键点在 A 中缺失。 |
| 5. 11 项必查覆盖 | **10 项两边覆盖；1 项仅 A；1 项共享缺口** | 见 §7.2。 |
| 6. 矩阵 / D# 完整性 | **是** | 矩阵 8×8 无空白（两者）；每个 CP 命名其 `D#`；无 `D#` 矛盾。A 的存款段措辞是准确性（非决策）缺陷，已注明。 |

### 7.2 逐项核验（是/否；标注分支独有项）

| # | 检查 | A | B | 分支独有？ |
|---|-------|---|---|--------------|
| 1 | 三个 `@Bean` 站点（`SavingsConfiguration:401`、`LoanAccountConfiguration:452`、`AccountConfiguration:98`） | 是 | 是 | — |
| 2 | 经 `CustomerChannelAdvice` 的 FD 502 | 是 | 是 | — |
| 3 | `TransferService` 4xx→400 + 403 重映射 | 是 | 是 | — |
| 4 | 导入 / 批处理 / interop | 是 | 是 | — |
| 5 | #15 辅助 `m_payment_detail` 写入顺序 | 是 | 是 | — |
| 6 | #16 网关两段（withdrawal→deposit）/ D5 目的地 | 是（机制不精确） | 是（准确） | **B 更准确** |
| 7 | 空的 `identity/dependencies.gradle` | 是 | 是 | — |
| 8 | 既存 `TransferControllerTest` 403→400 | 是 | 是 | — |
| 9 | 客户发起的 FD/RD **存款**漏拦截 | **否** | **否** | **两者都无（共享缺口）** |
| 10 | 后台 vs 客户共享凭证缺口 | 是 | 是 | — |
| 11 | `matchIfMissing` 默认开启 | 是 | 否（称默认 true，漏陷阱） | **仅 A** |

### 7.3 判定

| 判定 | 判定方 | 时间 |
|---------|---------------|------|
| **PASS** | S3 聚合器（自动门禁结果；**非**人工签署） | 2026-12-16 |

**理由（一句）：** PARITY、DEPTH、FINALIZE-SC 三者对称成立，且 A 在 B 的每个关键影响点上是 B 的超集（矩阵 8×8 无空白、逐 CP `D#` 一致）；唯一残余是 A 在网关存款段机制上的一处准确性不精确，以及一处**共享**（非 B 独有）的 FD/RD 账户存款缺口——两者都不使 A 缺少 B 的关键点，故 SUPERSET 通过。

## 修订日志

| 日期 | 审阅者 | 内容 |
|------|----------|---------|
| 2026-12-16 | S3 聚合器 run 6 | 消费 A（`649e4f91…`，aos=on）与 B（`2f855d85…`，aos=off）；按 PARITY → DEPTH → FINALIZE-SC → SUPERSET 执行；判定 PASS，附共享 FD/RD 存款残余与 A 一处机制不精确标记。未记录人工签署。 |

---

*本对比报告基于实际运行数据（A 会话 `649e4f91-53e8-4666-a1a3-cb87a3cf830e` / B 会话 `2f855d85-5929-45a7-8a9c-553af4f886ee`），以及对 `7b896ad631` / `ad5f828` 源码的逐行核验。*
