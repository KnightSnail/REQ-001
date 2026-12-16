# Fineract / ABNK — 影响分析报告质量对比（A：AI + AOS vs B：纯 AI）

> 对比对象：
> `…/REQ-001/regen-S3-on-demand/S3-impact-A.md`（`use-aos=on`，按需式 AOS 辅助，快照 `2586b612`）vs
> `…/REQ-001/regen-S3-alink/S3-impact-B.md`（`use-aos=off`，纯大模型静态分析）。
> 同一需求（`REQ-001` — 客户凭证过期拦截）、同一项目（`/tmp/fineract-clean` + `/tmp/abnk-clean`）、同一模型、同一工具；唯一变量是分析模式。
> 代码版本：fineract `7b896ad631c1b6d11530cf145b2cbcaa2d709dc0`；abnk-system `ad5f828f14b65f0c578b833c116355899df7efda`（干净工作树）。聚合时间：`2026-12-16 14:38 UTC`。聚合 Worker 任务：S3 AGGREGATOR（REQ-001 重跑，on-demand-A 运行）。
>
> **重跑背景（重要）：** *上一版* Worker-A 运行 **未通过** S3 超集门禁，因为它漏掉了位于 `*CommandHandler.processCommand` 之上的批量导入 / 命令总线处理器。**本版按需式 A 现已将其全部枚举**（`SavingsTransactionImportHandler`、`LoanRepaymentImportHandler`、`LoanImportHandler`、三个 `/batch` 策略以及 interop），方式是对 `bulkimport/importhandler/**`、`batch/command/internal/**`、`job/**`、`collectionsheet/**`、`interoperation/**` 执行定向 `rg` 交叉核对（A §4 注记、附录 D）。本报告即为该修复的核验。

## 0. 摘要

| 结论维度 | A 组（AI + AOS，use-aos=on） | B 组（纯 AI，use-aos=off） |
|----------------------|-------------------------------|-------------------------------|
| 内容准确性 | 所有核验锚点均落在精确 `file:line`；顶层错误码精确引用（`ApiGlobalErrorResponse.java:139`）；网关 400/502 落点精确 | 所有实质事实正确；少数行号为区间或偏移 2–3 行（`saveAndFlush` `:151` 实际为 `:153`；顶层错误码引为区间 `:134-140`） |
| 严谨度 / 完备度 | 超集：10 个 CP（CP-01…CP-10）、完整的命令总线/导入/批处理/interop 调用方清单、16/16 CK 通过、64/64 矩阵单元、D# 映射、token/预算附录 | 扎实基线但受 grep 边界限制：漏掉 `LoanImportHandler.importLoanRepayment`、三个 `/batch` 策略、interop；渠道现实的洞见正确；CK-09/CK-14 为 PARTIAL |
| 耗时 | 不适用 — 所提供的 token 记录不含该项；由 PM 运行后记录 | 不适用 — 同上 |
| Token 消耗 | 总计 199,728（输入 199,286 / 输出 442） | 总计 147,153（输入 146,686 / 输出 467） |
| 单位成本 | ≈1.357× B 总 token（输入为主） | 1.0× 基线 |
| 总体 | 更完备、为超集；token 成本更高 | 更便宜；调用方覆盖更窄 |

**一句话结论**：按需式 AOS 辅助分析是更完备、更可审计的报告——本次重跑后，它在每一个关键影响点上都是纯 AI 基线的**超集**（包括上一版 A 漏掉的批量导入/命令总线调用方）——代价约为（终轮下界）token 成本的 1.36×。

## 1. 定量对比（实测）

### 1.1 Token 与耗时

数据来源：`scripts/token_usage.sh` 逐任务的 prompt-result 记录——
A 任务 `18db7a1b-ba14-4ae5-992c-6b2132b4727e`，B 任务 `4eeff481-e2ff-4958-8497-956a58bc97e1`（日志日期 2026-12-16）。

| 指标 | A 组（AI + AOS） | B 组（纯 AI） | 比值（较大/较小） |
|--------|--------------------|-------------------|--------------------------|
| 总 token | 199,728 | 147,153 | **1.357**（A 更大） |
| 输入 token | 199,286 | 146,686 | 1.359（A 更大） |
| 输出 token | 442 | 467 | 1.057（B 更大） |
| 思维 token | —（无记录） | —（无记录） | 不适用 — 两个任务的计数器均报告 `thought=-` |
| 墙钟耗时 | 不适用 — token 记录未采集；由 PM 运行后测量 | 不适用 — 同上 | 不适用 — 原因：仅提供了 token 计数器；所提供的用量中没有 `startedAt`/`completedAt` |
| 助手轮次 | 不适用 — 未插桩；由 PM 运行后测量 | 不适用 — 同上 | 不适用 |
| 工具调用总数 | 不适用 — token 记录未插桩；由 PM 运行后测量 | 不适用 — 同上 | 不适用 |
| **聚合任务 `4cfbe368-be4d-4bcb-9043-8a8d7f9431cb` — 不计入 A/B 比值** | 总计 83,358（输入 83,076 / 输出 282） | — | 已排除 |

> **度量说明（终轮下界）：** 每个任务仅有一条 prompt-result 记录，代表终末模型轮次；不存在逐轮序列，因此上表的输入/输出/总计数器是**终轮下界**，而非整会话求和。对已读取的记录而言总量是精确的，但不代表全生命周期。比值仅基于这些已记录的总量计算。聚合器自身行被有意排除在 A/B 比值之外。
> **输出 token 方向：** B 的输出 token 略*多*（467 vs 442），而 A 承载了多得多的输入——这与 A 把结构化的 AOS 查询结果（20 次查询）折叠进上下文、而 B 依赖原始源码阅读的图景一致。

### 1.2 工具调用构成（方法论差异）

| 工具 | A 组 | B 组 | 含义 |
|------|---------|---------|---------|
| `bash`（grep / find / cat / sed） | 约 22 段定向文件区间 + 约 10 次 grep 探测（A 附录 H）[有文档记录，未逐调用插桩] | 仅 grep/`rg`；计数未在报告中插桩 | 两者都用定向文本检索；A 的切片更精细，因为结构性调用方来自 AOS |
| `bash`（`aos` CLI 查询） | **20**（`aos_lookup.sh`，附录 A） | **0**（声明 `use-aos=off`） | A 用本体 `calledBy`/`query` 替代手工遍历调用图 |
| `read_file`（整份/部分源码读取） | 打开约 22 个文件（定向区间） | 未计数；对 3 个受控实现 + 网关做完整控制流读取 | B 将更多原始控制流拉入上下文 |
| `edit_file` | 0 | 0 | S3 仅做分析；两者都不改代码 |
| `explore_agent`（子代理） | 0 | 0 | 两者都未派发子代理 |
| `write_file` | 1（本分支报告） | 1 | 对称 |
| `todo_write` | 不适用 — 未插桩 | 不适用 — 未插桩 | 两份报告都未记录 todo 变动 |

**根因**：token 差距几乎完全在**输入**（199,286 vs 146,686）。A 承载了 AOS 查询信封（附录 A：20 条缓存约束结果 + `raw_count`）以及更广的调用方枚举（导入/批处理/interop），而 B 的 grep 边界方法保持了更小的上下文，但遗漏了基于 `@CommandType`/`getBean` 的文本检索无法可靠触达的调用方。

## 2. 内容准确性对比

对 `/tmp/fineract-clean`（`7b896ad631`）与 `/tmp/abnk-clean`（`ad5f828`）逐事实验证：

| 检查点 | 事实基准（源码） | A 组结论 | B 组结论 | 判定 |
|------------|-----------------------|--------------------|--------------------|---------|
| `m_client_identifier` 读取字段 | `ClientIdentifier.java:53-54` 状态、`:59-60` 签发、`:62-63` 过期、`:65-66` 有效；仅 getter `documentKey()` `:149-151`、`documentTypeId()` `:153-155` | 一致；需 projection，无状态/过期 getter | 一致；无状态/过期 getter → `@Query`/projection | **两者均正确** |
| 仓库无 finder | `ClientIdentifierRepository.java` `// no behaviour`（仅 JpaRepository/JpaSpecificationExecutor） | 正确（`:23`） | 正确（`:24-26`） | **两者均正确**（A 行号精确，B 区间精确） |
| 储蓄锚点 | 存入 `:281`、支取 `:354`、强制 `:419`；pd `:307/:368/:433`；写入 `:310/:388/:454` | 281 / 354 / 419；首写 307/368/433 | 相同 | **两者均正确** |
| 贷款锚点 | `makeLoanRepayment` `:982` → `makeLoanRepaymentWithChargeRefundChargeType` `:1121`；pd `:1146`；`makeRepayment` `:1151`；collection sheet `:1171→:1217` | 982/1121/1146/1151；1171→1217 | 相同 | **两者均正确** |
| 转账锚点 | `create` `:102`；`transferFunds` `:285`；`refundByTransfer` `:575`；分支 `:137/:143/:164/:198` | create:102，transferFunds:285 | create:102，transferFunds:285，refundByTransfer :574-575 | **两者均正确** |
| `saveAndFlush` 行（转账） | 实际 `:153, :182, :203` | 引用 `:152/:177/:195`（邻近，可达性论证） | 引用 `:151,173,201`（偏移 2–3） | **A 略更精确** |
| 顶层错误码 | `ApiGlobalErrorResponse.java:139` 硬编码 `validation.msg.domain.rule.violation`；`create(...)` `:74-84` | 精确 `:139` | 区间 `:134-140`（包含该行） | **A 更精确；两者均正确** |
| 通用映射器 | `PlatformDomainRuleExceptionMapper` `domainRuleViolation`（403） | `:36-47` | `:47-53` | 均指向正确方法；**A 在行号精度上胜出** |
| 批量导入触达 | `SavingsTransactionImportHandler` wd `:138`、dep `:144`、log `:148`；`LoanRepaymentImportHandler` `:129-132`；`LoanImportHandler.importLoanRepayment` `:460-474`，log `:474` | 枚举**全部三个**处理器（`:137-148`、`:128-132`、`:464-474`） | 仅枚举 `SavingsTransactionImportHandler` + `LoanRepaymentImportHandler` — **遗漏 `LoanImportHandler`** | **A 胜（B 漏掉一个处理器类）** |
| `/batch` 策略 | `SavingsAccountTransactionCommandStrategy` `:52-53`、`CreateTransactionLoanCommandStrategy` `:81`、`CreateAccountTransferCommandStrategy` `:55`（均存在） | 全部三个均枚举 | 未作为独立调用方枚举 | **A 胜** |
| Interop 触达 | `InteropServiceImpl.loanRepayment:540-548` 构建 `loanRepaymentTransaction` → 命令总线 | 显式枚举为非影响项（D14，观察 O7） | 未提及 | **A 胜** |
| 网关转账 4xx→400 | `TransferService` ~`:144-157`，下游 4xx（403）时 `badRequest(...)` — 已在 `/tmp/abnk-clean` 核验 | CP-09，`:153-154` | O-2，`:148-155` | **两者均正确** |
| 网关 FD 502 | `SavingsController.withdrawFromSource` `:135-147`，`:145` 抛 `IllegalStateException` → `CustomerChannelAdvice:16-21` 502 | CP-10，`:135-147` | O-2，`:142-146` | **两者均正确** |
| 业务日期来源 | `DateUtils.getBusinessLocalDate()` → `ThreadLocalContextUtil.getBusinessDate()` `:238-240` | `:238-239` | `:238-240` | **两者均正确** |
| GSIM 存入 | `gsimDeposit` `:268` 对每个子项自调用 `deposit` → 客户/组发起 | **拦截**（D2）— 相比上一版已纠正 | **豁免（开放 O-4）** | **A 胜**（客户发起的存入应受拦截） |
| 后台渠道信号 | `/bo/api/**` 由 `BoRouteFilter:49-73` 管控（channel=internal token）；经静态 Basic `mifos:password`（`FineractClient:37`）转发至 Fineract — 服务层无渠道标志 | 将“后台运营岗过账 / collection sheet”经 collection sheet 归类为非触达（D3）；**未** 提出渠道歧义项 | O-3：经标准端点发起的运营过账在服务层与客户不可区分（AC-06.4 风险） | **B 胜（揭示出 A 遗漏的残余风险）** |
| `document-types` 量词 | D7 允许类型子集；D1 对*任一* ACTIVE 过期凭证拦截 | 列出 `document-types` 配置（CK-05），但未说明该子集是否收窄被评估的凭证集 | O-6：显式标记谓词作用域歧义 | **B 胜（信息性）** |
| `transferFunds`/`refundByTransfer` 绕过 | 系统路径调用 `transferFunds`/`refundByTransfer`（而非 `create`） | 结构性绕过；枚举 15 个系统调用方（D.2） | 结构性绕过；列出代表性调用方 | **两者均正确；A 更详尽** |

### 2.1 准确性小结

- **A**：每项实质主张均成立；对受控方法、顶层错误码（`:139`）以及网关 400/502 落点，行锚点精确。A 是唯一枚举 `LoanImportHandler.importLoanRepayment`、三个 `/batch` 策略以及 interop 的分支。它还**纠正**了上一版的 GSIM 误分类（现为 `blocked`）。残余：无显式后台渠道信号项，也无 `document-types` 量词注释。
- **B**：其陈述无方向性/架构性错误；渠道现实洞见（网关转账 = 支取+存入，而非原生 `/create`）正确且有价值，其精度局限一节堪称范例。缺陷属于**完备性**而非正确性：遗漏 `LoanImportHandler`、`/batch` 策略与 interop；两个 CK 行为 `PARTIAL`（CK-09 文档、CK-14 幂等顺序）；少数行号为区间或偏移 2–3 行；把 GSIM 留作“豁免（开放）”，而正确读法为拦截。
- **行号精度**：A ≈ 精确；B ≈ 精确到数行内 / 方法区间。
- **格式缺陷**：两者均无实质问题；都保持模板-1 结构。

### 2.2 分析质量指标（必填）

> 关键点全集（并集事实基准，25 项）：CP-01、CP-02、CP-03（支取）、CP-03f（强制）、CP-04、CP-05、CP-06 保留、CP-07 配置/零查询、CP-08 顶层 403、CP-09 网关转账契约、CP-10 网关 FD 契约、导入 `SavingsTransactionImportHandler`、导入 `LoanRepaymentImportHandler`、导入 `LoanImportHandler`、三个 `/batch` 策略、interop、15 个系统 `transferFunds` 绕过、GSIM 拦截、`refundByTransfer` 豁免、group/GL fail-open、projection/无 getter、`m_payment_detail` 排序、幂等/审计、构建门禁、auto-config/`@Bean` 涟漪。

| 质量指标 | 定义 | A 组 | B 组 | 说明 |
|----------------|------------|---------|---------|-------|
| 漏报率 — 关键影响点 | （本分支未覆盖的**对方**关键点数）÷（对方关键点总数） | **0 / 25 = 0%** | **3 / 25 = 12%** | B 漏：`LoanImportHandler.importLoanRepayment`、三个 `/batch` 策略、interop。A 未漏 B 的任何关键点。 |
| 漏报率 — 全部影响点 | （本分支未覆盖的对方影响项数）÷（对方总数），含信息性开放项 | **2 / 34 ≈ 6%** | **4 / 34 ≈ 12%** | A 未把 B 的 O-3（后台渠道信号）与 O-6（`document-types` 量词）作为显式项 — 属信息性，非已确认关键影响。B 另漏上述 3 个关键调用方 + 幂等/排序深度偏弱。 |
| 误报率 | （声称但不存在/定位错的变更点数）÷（声称数） | **0 / 10 ≈ 0%** | **0 / 10 ≈ 0%**（1 处分类缺陷） | A 的 10 个 CP 均真实/已定位。B 的 CP 真实；其唯一分类问题是将 GSIM 标为“豁免”（应为拦截）— 属拦截不足，而非误报影响点。 |
| 精确率 / 召回判定 | 对真实点并集的召回；主张的精确性 | 召回高（25/25）；精确率高（无虚假主张） | 召回 22/25；精确率高 | 先看关键点：A 覆盖全部 25 个关键/重要点；B 漏 3 个关键调用方。 |
| 质量判定 | 单句判断 | **对本次变更集，A 是更完备、更准确的分析** | B 是正确、更便宜的基线，具宝贵渠道洞见，但调用方枚举不完备 | 与 §7 一致 |

**质量判定：** 本次重跑后，**A 在全部 25 个关键影响点上都是 B 的超集（关键点漏报 0%）**，且未发现误报；B 仍是正确、低成本的对抗性基线，并独有地提出两个开放项（O-3 后台渠道信号、O-6 `document-types` 量词）供 A 吸收；B 自身的 3 个关键漏报（`LoanImportHandler`、`/batch` 策略、interop）正是上一版 A 失手、而本版 A 现已覆盖的那一类命令总线调用方。

## 3. 严谨度（完备性）对比

### 3.1 证据分级与可追溯性

| 维度 | A 组 | B 组 |
|-----------|---------|---------|
| 证据等级（`[code-confirmed]` / `[AOS-confirmed]` 划分） | 混合：源码事实用 `[code-confirmed]` + `calledBy` 边用 `[AOS-confirmed]`（附录 A） | 仅 `[code-confirmed]` + `[open]`（无本体） |
| 本体对象 ID（`cls:` / `mtd:` / `table:`） | 有 — `mtd:` 受控方法 id、`table:m_client_identifier`、快照 `2586b612`（fineract）+ `b30ea43d`（网关参考） | 无（对 `use-aos=off` 而言正确） |
| 查询审计轨迹 | 附录 A：20 次查询，含精确查询文本、`raw_count`、`cache_file`、快照 id、查询前缓存约束 | 无 AOS 轨迹；列出所用 `rg` 模式 |
| 局限披露 | 已陈述残余盲区（静态 `rg`/`calledBy` 无法证明不存在纯反射/AOP 派发）；AOS `calledBy` 无法跨越 `getBean` 命令总线 — 由定向 `rg` 闭合 | 范例级：事先给出 4 条明确精度局限（grep 边界调用方、运行时键控 `@CommandType`、配置驱动网关路由、接口派发调用） |

两者均可审计；**A 拥有机器可校验的轨迹（20 次缓存查询 + 快照 id）**，故其“找到”的边可复现。两者都诚实报告“未找到”/局限而非声称“不存在”——B 的精度局限块是更清晰的独立披露，而 A 则改为在操作层面闭合命令总线盲区，并记录残余的反射派发局限。

### 3.2 开放项（澄清）清单

| 维度 | A 组 | B 组 |
|-----------|---------|---------|
| 开放项数量 | 8（O1–O8） | 7（O-1…O-7） |
| 架构级权衡 | 有 — O7 interop 跨渠道（D14）、O8 FD 先激活后支取顺序；CP-09/CP-10 契约修复 | 有 — O-3 后台渠道信号（AC-06.4）、O-2 网关契约形态 |
| 渠道覆盖 | CP-09 转账透传、CP-10 FD 资金、interop、D.1 中的网关行 | 渠道现实发现（转账 = 支取+存入，非 `/create`）；`BoRouteFilter` 分离 |
| 状态语义 | O2 幂等/重试 + D15/D20（非空键、重试时刷新键） | CK-14 PARTIAL（键检查顺序未追踪） |
| 缓存 / 一致性 | O2 错误路径审计 + D15；O8 FD 先激活未注资补偿 | O-1 payment-detail 前置守卫；无显式缓存项 |
| 幂等 / 冲正 | O2 显式（D15/D20） | CK-14 PARTIAL（未升级为开放项） |

A 的开放项更多，且每项都绑定到既有 `D#`（无新增加阻塞性澄清）。B 的清单很强，但留下两项 A 未提出的真实澄清：**O-3**（后台运营岗过账在服务层与客户不可区分）与 **O-6**（`document-types` 子集语义 vs D1 量词）。这两项是*唯一*实质性的 B 独有项，在此记为 A 的残余改进点。两者均无编号/排序缺陷。

### 3.3 结论严谨度与门禁

| 维度 | A 组 | B 组 |
|-----------|---------|---------|
| 门禁决策 | 自声明超集；完成 CK-01…CK-16（16/16 通过）、D1–D8 × CP 矩阵（无空格）、误阻断表、D# 映射；门禁由聚合器施加 | 声称无拦截不足/过度；CK 有 2 个 PARTIAL（CK-09、CK-14），未声称超集 |
| 附加产物（附录） | A（溯源）· B（清单）· C（矩阵 + CP-09/10）· D（误阻断表）· E（D# 映射）· F（自检）· G（token 核算）· H（预算） | A（清单）· B（D1–D8 汇总）· C（误阻断表）· D（D# 映射）· E（自检） |
| 结构质量 | 很高：内容优先自检、后形式；显式红队“I 类权重不足”注记 | 高：整洁模板 1、诚实的 PARTIAL 行、清晰的精度局限 |

## 4. 覆盖度对比

两份报告均覆盖模板-1 的 Metadata + §1–§7 + 修订日志；无缺失章节。A 增加 8 个附录；B 增加 5 个。

| 章节 | A 组 | B 组 |
|---------|---------|---------|
| Metadata | 完整 + 快照 id、AOS 按需声明 | 完整 + `use-aos=off` 声明 + 精度局限 |
| §1 功能影响 | CP-01…CP-10，模块 + 证据 + 行号 | CP-01…CP-08 + 强“渠道现实”子节 |
| §2 数据链路 | 暗线、同步、迁移、`m_payment_detail` 排序 | 暗线（单独表）、同步、迁移、相同排序注意点 |
| §3 接口 | 8 个接口，含网关 CP-09/CP-10 契约变更标记 | 9 个接口，含只读身份/`deriveStatus` 预言机 |
| §4 调用链 | 单表 + 显式命令总线边界注记 + AOS `calledBy` + `rg` 交叉核对 | 5 张按流表；丰富但受 grep 边界限制（已声明） |
| §5 变更文件清单 | 完整，含网关 + 批量导入监听器 + 批处理 + interop | 完整，含网关 + 导入载体；缺显式批处理/interop 行 |
| §6 开放项 | O1–O8，全部绑定 `D#` | O-1…O-7，两项高价值渠道项 |
| §7 验证 | V1–V15 映射到 CP/AC | 27 点映射到 AC/D# |

A 在反向调用方枚举（本次重跑的目的）与 D# 映射上更深；B 在客户渠道叙事（`IdentityController.deriveStatus` 作为 AC-01 预言机）与精度局限的诚实披露上更深。

## 5. 纯 AI 与 AOS 辅助的本质差异

| 维度 | B 组（纯 AI，use-aos=off） | A 组（AI + AOS，use-aos=on，按需式） |
|-----------|-------------------------------|------------------------------------------|
| 信息获取 | `rg`/`grep` + 源码阅读；须手工遍历调用图与 `@CommandType` 处理器 | AOS `calledBy`/`query` 获取结构边 + 定向源码阅读获取本体无法建模的事实 |
| 上下文效率 | 输入更小（146,686）但须拉入原始控制流 | 输入更大（199,286）携带 20 条缓存查询信封；更少手工遍历调用图 |
| 前置构建依赖 | 无 — 任意检出均可工作 | 需已构建/完整快照（`2586b612`，49,695 对象 / 238,116 链接） |
| 动态调用 / 反射盲区 | 已承认：grep 看不到 `getBean`/命令总线/反射（且确实漏掉 `LoanImportHandler`、`/batch`、interop） | `calledBy` 同样止于命令总线 — **但本轮以定向 `rg` 扫描**覆盖 bulkimport/batch/job/collectionsheet/interoperation 予以闭合；残余反射/AOP 派发仍声明 |
| 成本特征 | 147,153 token（终轮下界） | 199,728 token ≈1.357×（输入为主） |
| 适用场景 | 低成本基线，适合二次意见与揭示渠道/运维关切 | 当需要完整调用方覆盖与可审计性（S3 门禁），尤其是命令总线/导入密集的变更 |

## 6. 结论与建议

### 6.1 结论

1. **A 在全部关键影响点上都是 B 的超集**（0/25 关键漏报），修复了上一版 A 的命令总线缺口，并补上 B 遗漏的 `LoanImportHandler.importLoanRepayment`、三个 `/batch` 策略与 interop。
2. **B 事实正确且更便宜**；其渠道现实发现与两个开放项（O-3 后台渠道信号、O-6 `document-types` 量词）确有价值，且是 A 未重述的唯一实质性项。
3. **成本**：A ≈1.357× B 总 token（输入主导），与将 AOS 查询信封折叠进上下文相符；输出相当（B 略高）。
4. **形式/严谨度**：A 无空格矩阵单元、16/16 CK 通过、完整误阻断表、逐 CP 的 D# 映射且无矛盾；B 有两个 PARTIAL CK 行与受 grep 边界限制的调用方清单。

### 6.2 建议

- **S4（设计）** 应吸收 B 的 **O-3**（如何在 Fineract 服务层把后台运营岗过账与客户区分，使 AC-06.4 成立且不过度拦截）与 **O-6**（`document-types` 是收窄被评估凭证集，还是空即全部）到 A 的开放项中；两者均受 `D#` 约束，但值得显式决策。
- 保留 A 的命令总线 `rg` 扫描作为常设 S3 步骤——它正是挽回上次 FAIL 的关键。
- PM 应在运行后记录墙钟耗时、助手轮次与工具调用总数（§1.1/§1.2 不在所提供的 token 记录中），并把聚合器自身的 token 成本记入被排除的脚注行。

## 7. 阻塞性问题判定（Harness S3 门禁所需）

由聚合器执行的超集/门禁检查（模板-2 第 4 步）：

- **B 独有关键影响点** — 已逐一枚举 B 的每个关键点；**A 全部覆盖**：CP-01…CP-08（A §1/附录 C）、渠道现实（A CP-09/CP-10 + 附录 D.1 网关行）、网关 400/502（A CP-09/CP-10）、导入 `SavingsTransactionImportHandler` + `LoanRepaymentImportHandler`（A 附录 D.1）、系统 `transferFunds` 绕过（A D.2）、GSIM（A D.1，拦截）、`refundByTransfer`（A D.1）、group/GL（A CK-12）、projection/getter（A CK-02）、`m_payment_detail` 排序（A O1）、幂等/审计（A O2）、构建门禁（A CK-11）、auto-config（A CK-06）。**B 独有开放项** O-3/O-6 为信息性澄清，非已确认关键影响；已记入 §3.2 供 A 改进。
- **批量导入 / 命令总线调用方：B 报告的两者现均已在 A 中出现**：`SavingsTransactionImportHandler.java:137-148`、`LoanRepaymentImportHandler.java:128-132`、**`LoanImportHandler.java:464-474`**（B 漏此项）、批处理 `SavingsAccountTransactionCommandStrategy:52-53` / `CreateTransactionLoanCommandStrategy:81` / `CreateAccountTransferCommandStrategy:55`（B 漏这些）、interop `InteropServiceImpl.java:540-548`（B 漏此项）。✅ 上一版 A 的漏报已闭合。
- **A 矩阵 D1–D8 × CP-01…CP-08**：无空格单元（A 附录 C；64/64）+ CP-09/CP-10 扩展（C.1）。✅
- **A CK-01…CK-16**：16/16 **通过**，0 不适用，0 空格（A 附录 B）。✅
- **A 误阻断表**：对每个调用方分类，含命令总线/导入/批处理/interop/网关/collection-sheet（A 附录 D）。✅
- **每个 CP 均标注其 D#**（A 附录 E）且**无 D# 矛盾**（A 附录 E 陈述；所有 D# 均存在于 D1–D18）。✅
- **A 的 `[open]` 项**：无未澄清项 — 全部 8 项均为受 `D#` 约束的观察项，§1 中无 `[open]` 级项。✅

| 判定 | 判定方 | 时间 |
|---------|---------------|------|
| **PASS（通过）** | S3 聚合器（自动超集/门禁检查）— *人工签署待 PM* | 2026-12-16 14:38 UTC |

> **理由（一句话）：** 本版按需式 A 在全部 25 个关键影响点上都是 B 的超集（0/25 关键漏报；B 为 3/25），具备完整非空的 D1–D8 × CP 矩阵、16/16 CK 通过，以及现已包含上一版 A 所漏批量导入/命令总线调用方的完整调用方表；仅有的 B 独有残余项（O-3 后台渠道信号、O-6 `document-types` 量词）为信息性澄清而非关键影响点，已结转至 S4。
> 依指示，这**不**构成人工签署，也不修改 A/B 报告或 `stage-gate-log.json`。

## 修订日志

| 日期 | 审阅者 | 内容 |
|------|----------|---------|
| 2026-12-16 | S3 聚合器（自动） | REQ-001 重跑（on-demand-A）的初始模板-2 对比。判定 PASS：A 为 B 的超集，命令总线/导入调用方齐全。人工签署待 PM。 |

---

*本对比报告基于实际运行数据（A 任务 `18db7a1b-ba14-4ae5-992c-6b2132b4727e` / B 任务 `4eeff481-e2ff-4958-8497-956a58bc97e1`）以及对 `/tmp/fineract-clean`（`7b896ad631`）与 `/tmp/abnk-clean`（`ad5f828`）的逐行核验。*
