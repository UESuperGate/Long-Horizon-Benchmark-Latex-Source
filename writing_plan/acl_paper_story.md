# HM-LHBench → ACL 论文包装方案（Story + 论文骨架）

> [!IMPORTANT]
> 本文档只放在对话产物目录，**未写入你的工作区**。论文中所有实验数字均为占位符 `[XX]`——仓库中 `agent_result` 尚未启动，历史 GLM-5.3 / MiniMax-M3 结果已被项目自身判定为无效，不能直接引用。

---

## 0. 一句话结论

**不要把它包装成"又一个鸿蒙 benchmark"**——2026 年已有 OpenHarmony Bench、ArkEval、ArkRepoBench、A2HTrans、HMOS-Migrator 等工作，单纯"鸿蒙 + 长程 + 真机"已不新。

**建议的核心 story：把每道题定义为"跨生态的特性演进迁移（cross-ecosystem feature co-evolution）"**——给定上游 Android 应用在两个真实 release tag 之间的演进（相当于一份"平行语料中的源语言 diff"），要求 Agent 在低资源目标生态（ArkTS/ArkUI）的对应工程上**复现同一段演进**，并用**平台无关的语义状态预言（oracle）在两端、两个版本上做四向校准**来判定行为等价。

这个定义同时占住三个 ACL 审稿人会认可的点：

| 角度 | 与 NLP 的连接 | 你仓库里已有的支撑 |
|---|---|---|
| **Delta translation**（翻译"变化"而非翻译"程序"） | 机器翻译 / 低资源跨语言迁移；平行文本作为参考 | 38 题均来自真实 release 区间：`audits/full_client_inventory_20261210/task-upgrade-matrix.json` |
| **Platform-agnostic semantic oracle + 四向校准** | 评测有效性（construct validity）、参考译文质量 | `benchmark_tasks/*/transitions.json`（given/event/expected/invariants）；Android/ArkTS base 0/N、final N/N |
| **评测有效性的负面结论** | "plausible but wrong" 输出、benchmark 高估 | README 中"源码一致性 ≠ 运行时语义"、`not_scored ≠ fail`、test double 绕过生产逻辑等历史审计 |

---

## 1. 相关工作地图与定位（为什么这个 story 站得住）

> [!WARNING]
> 下表中 2025–2026 年的条目来自联网检索摘要，**引用前请逐篇核实标题、作者、arXiv 号与数字**。

| 方向 | 代表工作 | 他们做了什么 | 留下的空白（= 你的切入点） |
|---|---|---|---|
| Issue 级代码 Agent | SWE-bench (Jimenez et al., ICLR'24)、SWE-bench Multimodal、Multi-SWE-bench、SWE-PolyBench | 单 issue、单 commit、以单元测试为判定 | 任务短、Python/主流语言、易饱和与污染 |
| 长程 / 版本级演进 | **SWE-EVO**（release 级 Python 演进，SOTA 约 21–25%）、**RoadmapBench**（多目标版本升级）、FeatureLoop（需求演进多阶段）、Commit0 | 把任务从 issue 拉长到 release | **均为同一语言、同一生态内的演进**；没有"参考实现在另一生态"的设定 |
| 仓库级代码翻译 | TransCoder (Rozière et al., 2020)、RepoTransBench、RustRepoTrans、MigrationBench、"Lost in Translation" (Pan et al., ICSE'24) | 把整个项目从语言 A 译到 B，用测试验证 | 翻译的是**静态快照**，不是**演进增量**；测试通常只在目标端跑，**未验证 oracle 本身在源端成立** |
| Android→鸿蒙迁移 | **A2HTrans**（14 个 App 的 agentic 迁移）、**HMOS-Migrator**（录制交互回放验证）、ArkTrans（声明式 UI 迁移）、A2H Converter、ATH（GUI 测试迁移） | 提出迁移**方法/流水线** | 是方法论文，缺**可复现、带校准 oracle 的公共评测** |
| 鸿蒙 / ArkTS 评测 | **OpenHarmony Bench**（153 任务、真机驱动，发现构建成功率 95–100% 但任务完成 48–58%）、ArkEval（ArkTS 程序修复）、ArkRepoBench（仓库级补全） | 鸿蒙单生态内的开发 / 修复 / 补全 | **没有跨生态参考实现**；oracle 只由鸿蒙端定义 |
| 评测有效性 | Agentic Benchmark Checklist (Zhu et al., 2025)、UTBoost (ACL'25)、"SWE-bench Illusion"、PatchDiff 类研究 | 指出测试不足、过拟合 gold patch、记忆污染导致高估 | 多为对已有 benchmark 的事后审计；**你可以在构造阶段就内建"双实现交叉校准"** |
| 长时程能力 / 记忆 / 多智能体 | METR time-horizon (2025)、Lost in the Middle (Liu et al., TACL'24)、MemGPT、MetaGPT、ChatDev (ACL'24)、SWE-agent、OpenHands | 长任务能力度量、上下文管理、多角色协作 | 缺少能**稳定拉开**这些机制差距的高难度、低污染任务 |

**定位句（可直接用于 Intro 最后一段）：**
> Unlike prior long-horizon benchmarks that evolve a codebase *within* one ecosystem, and unlike repository-level translation benchmarks that translate a *static snapshot*, we evaluate whether agents can transfer a *real upstream evolution* across ecosystems, judged by an oracle that is itself validated on two independent human implementations.

---

## 2. 候选 Story 对比与推荐

| 方案 | 标题方向 | 优点 | 风险 | 推荐度 |
|---|---|---|---|---|
| **A. 跨生态特性共演进（推荐）** | *Keeping Up with Upstream: Benchmarking Coding Agents on Cross-Ecosystem Feature Co-Evolution* | 定义新颖、有真实产业需求（多端 App 跟随上游发版）、天然低污染、能和 MT/低资源迁移类比 | 需要说明鸿蒙 base 的真实性（见 §7） | ★★★★★ |
| B. 鸿蒙长程开发 benchmark | *HM-LHBench: Long-Horizon Coding Agents on HarmonyOS* | 和 IPD 计划书一致 | 与 OpenHarmony Bench 高度撞车；对 ACL 偏工程 | ★★ |
| C. 评测有效性为主 | *Compiles, Conforms, but Doesn't Behave: Runtime-Calibrated Evaluation of Coding Agents* | 方法论贡献强，ACL 评测方向受欢迎 | 需要大量对照实验证明"高估"量级；单独成文偏薄 | ★★★（作为 A 的第二贡献） |

**最终建议：A 为主线，C 作为第二大贡献嵌入**（一个 benchmark + 一个评测方法论发现），IPD 中的"四大机制消融"作为分析部分。

---

## 3. 论文骨架（ACL long paper，8 页正文 + 不限页 Limitations/Ethics/Appendix）

### Title（候选）
1. **Keeping Up with Upstream: Can Coding Agents Port Real Feature Evolutions to a Low-Resource Ecosystem?**
2. *Delta, Not Snapshot*: Benchmarking Cross-Ecosystem Feature Co-Evolution for Coding Agents
3. *CoEvoBench*: Translating Software Evolution from Android to HarmonyOS

### Abstract（草稿，数字待填）

> Coding agents now resolve a majority of issue-level tasks in popular benchmarks, yet real software teams face a harder, recurring problem: keeping a port of an application in sync with its upstream as it evolves. We introduce **[NAME]**, a benchmark of **38** cross-ecosystem co-evolution tasks mined from real release intervals of four production Android applications (Element X, Signal, WordPress, Wikipedia). Each task pairs an upstream evolution — on average **[468]** first-party source files touched between two release tags — with a HarmonyOS/ArkTS project at the corresponding base state, and asks an agent to reproduce the evolution in a low-resource language and UI paradigm. Behaviour is judged by **544** platform-agnostic semantic test cases over **122** checkpoints, executed through real UI on both platforms; every case is **four-way calibrated** so that it fails on both base implementations and passes on both final implementations, validating the oracle against two independent implementations. Evaluating **[N]** agent configurations, we find that the strongest system completes only **[XX]%** of checkpoints, that build success overstates behavioural success by **[XX]** points, and that source-level conformance checks overestimate scores by **[XX]%** relative to runtime execution. Ablations show that **[access to the upstream diff / context compression / multi-agent decomposition]** change scores by **[XX]** points, with failures dominated by **[cross-file state propagation and lifecycle mapping]**. We release the public split, harness and calibration evidence.

> [!NOTE]
> "468 个文件"是 `task-upgrade-matrix.json` 中 base→final **全部一方源码变化**的均值（范围 44–2096），包含与任务无关的改动。论文中应改报"任务相关文件数"，需另行统计（见 §8）。

### 1 Introduction（段落级写作提纲）

1. **现象**：Issue 级 benchmark 正在饱和、分数趋同；SWE-EVO/RoadmapBench 证明 release 级任务能拉开差距，但都局限在同一生态。
2. **真实问题**：多端产品（Android/iOS/HarmonyOS）需要持续把上游新特性移植到其他端；新生态（ArkTS）是**低资源语言**，预训练数据少、API 与生命周期差异大。这是一个"翻译变化"的问题，而非翻译一个快照。
3. **评测难点**：(i) 行为等价如何判定——两端代码结构完全不同，无法用 diff 或单元测试；(ii) oracle 本身可能错——测试过拟合 gold、或因环境缺失"假失败"；(iii) "能编译 / 源码看起来对" ≠ "运行时行为对"。
4. **我们的做法**：release 区间挖掘 → 平台无关的状态转移契约（given / event / expected / invariants）→ 两端真机 UI 驱动 → 四向校准。
5. **主要发现**（待实验填充，预设 3 条）：构建成功显著高估；源码一致性检查显著高估；提供上游 diff 的帮助有限 / 甚至诱导直译。
6. **贡献列表**（见下）。

### Contributions（建议写 3 条）
1. **Task formulation**：首次将"跨生态特性共演进"形式化为 Agent 评测任务，并基于 4 个生产级应用的 64 个真实 release 版本构建 38 个任务、122 个 checkpoint、544 个用例。
2. **Calibrated cross-platform oracle**：提出平台无关的语义状态契约 + 四向校准协议（Android/ArkTS × base/final），并给出 `not_scored`（观测缺失）与 `fail`（语义错误）分离、受控服务边界（`mock_pass` vs `dual_pass`）等有效性规则。
3. **Empirical findings**：对 [N] 种 Agent 配置的系统评测与消融，量化"构建 / 源码一致性 / 运行时语义"三层指标之间的高估差距，并给出失败类型学。

### 2 Related Work
按 §1 的表格写四段：长程代码 Agent 评测；仓库级代码翻译与平台迁移；鸿蒙/低资源语言代码评测；评测有效性。每段最后一句落到"我们的区别"。

### 3 Task Formulation
- 形式化：给定上游 Android 版本对 \(A_b \rightarrow A_f\)、目标端工程 \(H_b\)、自然语言需求 \(R\)（由 release 证据整理），Agent 产出 \(\hat{H}_f\)；评测函数 \(\text{Score}(\hat{H}_f) = \frac{1}{|C|}\sum_{c \in C} \mathbb{1}[\text{run}(\hat{H}_f, c) \models c.\text{expected} \wedge c.\text{invariants}]\)。
- 输入设定（作为实验变量）：仅需求 \(R\)；\(R\) + \(A_b\) 源码；\(R\) + \(A_b\) + 上游 diff \(A_f - A_b\)。这直接对应 MT 中"有无平行参考"的问题。
- 多 checkpoint：每题 3–5 个 checkpoint 顺序推进，后续阶段复跑先前断言（回归）。

### 4 Benchmark Construction
- **4.1 源项目与版本选择**：4 个应用、64 个 Android 提交；选取标准（活跃度、许可证、特性边界清晰）。
- **4.2 任务挖掘**：release 证据 → 需求说明（`requirement.md`）→ 状态转移契约（`transitions.json`，每个 case 关联 Android 生产代码与上游测试作为证据）。
- **4.3 目标端工程**：鸿蒙 base 的构造方式、规模、所用原生依赖（Matrix Rust SDK、libsignal、RingRTC 等的 OHOS 移植）。
- **4.4 运行时 oracle 与驱动**：Android ContentProvider / ArkTS Ability 状态捕获协议；真实 UI 驱动（real_ui）；隐藏绑定与只读注入。
- **4.5 四向校准与质量控制**：base 必须因目标语义缺失而失败（而非因登录/环境/控件缺失）；final 必须全部通过；黄金解多轮重复运行的不稳定率；受控服务规则（同一契约、不按平台/任务特判）。
- **4.6 统计**：表 1（项目 × 任务 × checkpoint × 用例 × 涉及文件 × LOC）。

### 5 Experimental Setup
- **Agent 配置**（建议 6–10 个）：2–3 个闭源前沿模型 + 2–3 个开源模型；框架覆盖 OpenHands / SWE-agent 类单 Agent + 一个多 Agent 框架；统一 1h 预算、离线沙箱、锁定 SDK 23 与 ohpm 镜像。
- **指标三层**：Build@1；源码一致性分（作为对照，不作为主指标）；**运行时语义 checkpoint 通过率（主指标）**；回归保持率；token / 时间成本。
- **公开 / 隐藏划分**：与 IPD 一致做 Dev/Hidden 切分，报告两者差距以说明污染风险低。

### 6 Results & Analysis（建议的 5 个 RQ）
| RQ | 问题 | 需要的实验 |
|---|---|---|
| RQ1 | 前沿 Agent 能完成多少跨生态演进？ | 主表：各配置 × 4 项目 |
| RQ2 | 构建 / 源码一致性指标高估多少？ | 同一批产物三层指标对比（你们已有的历史经验可直接变成量化结论） |
| RQ3 | 上游参考（Android 源码 / diff）是帮助还是陷阱？ | 三种输入设定消融；统计"Android API 直译"类失败 |
| RQ4 | 长程机制是否起作用？ | IPD 四机制中选 2 个：上下文压缩开关、多 Agent 拆解开关 |
| RQ5 | 失败在哪里？ | 人工标注 100+ 失败轨迹：生命周期映射、跨文件状态传递、异步/并发、平台 API 幻觉、回归破坏 |

### 7 Limitations / Ethics（ACL 必需，建议主动写）
- 鸿蒙 base 是任务范围工程而非完整客户端（仓库自身审计已承认）；外部服务部分由受控服务替代。
- 仅 4 个应用、单一目标生态；结论向 iOS 等生态的外推有限。
- 许可证：Signal-Android 与 Element X Android 为 AGPL-3.0、WordPress-Android 为 GPL-2.0、Wikipedia Android 为 Apache-2.0（**请核实**），派生 benchmark 的再发布方式需合规审查。
- 测试账户、私有服务均为隔离测试数据，无真实用户数据。

---

## 4. 图表规划

| 编号 | 内容 | 作用 |
|---|---|---|
| Fig 1 | 任务示意：Android \(A_b \rightarrow A_f\) 的演进 + 鸿蒙 \(H_b \rightarrow ?\)，中间是共享 oracle | 一图讲清 task formulation |
| Fig 2 | 构建流水线：release 挖掘 → 契约 → 双端驱动 → 四向校准 | 方法 |
| Tab 1 | 数据统计（与 SWE-EVO、RoadmapBench、RepoTransBench、OpenHarmony Bench 并列对比） | 显示差异化 |
| Tab 2 | 主结果 | RQ1 |
| Fig 3 | 三层指标瀑布图：Build → Source-conformance → Runtime | RQ2，最有记忆点的图 |
| Fig 4 | 输入设定消融 + 机制消融 | RQ3/RQ4 |
| Fig 5 | 失败类型分布 | RQ5 |

Tab 1 对比维度建议：语言/生态数、是否跨生态、任务粒度（issue/release）、是否有参考实现、oracle 是否在两端验证、是否运行时 UI 判定、是否低资源目标语言。

---

## 5. 审稿人可能的质疑与预案

| 质疑 | 预案 |
|---|---|
| "这是 SE 论文，为什么投 ACL？" | 强调 delta translation、低资源目标语言、自然语言需求理解、平行参考的作用（RQ3）；投 Resources & Evaluation 方向。备选：NeurIPS Datasets & Benchmarks 或 ICSE/FSE |
| "和 OpenHarmony Bench 有什么区别？" | 对方是单生态开发任务；你们是**有跨生态参考实现的演进迁移**，oracle 在两端校准 |
| "鸿蒙 base 是简化的玩具工程？" | 报告 base 规模与原生依赖；说明完整客户端迁移工作（`clients/`）作为 v2 方向；或将其作为附录证据 |
| "28 题的校准只有'用户确认外机完成'" | **投稿前必须在本机重跑并归档**，否则不能写进可复现性声明 |
| "Oracle 会不会过拟合 Android 实现？" | 契约只描述状态语义，不描述实现；双端独立实现均通过即为反证；附 invariants 示例 |
| "测试太少（平均每题 14 个）" | 强调每个 case 是运行时 UI 端到端场景，并报告 checkpoint 级与 case 级两种口径 |
| "数据污染" | ArkTS 低资源 + 隐藏集 + Android final 的发布时间晚于部分模型截止日期（需逐题核对）|

---

## 6. 和当前项目进度的衔接（关键缺口）

> [!CAUTION]
> 目前**没有任何可用于论文的 Agent 结果**。论文能否成立完全取决于接下来的 Agent 评测能否按期跑完。

| 论文需要 | 仓库现状 | 缺口 |
|---|---|---|
| 主结果（RQ1） | `agent_result` 未启动；历史 GLM-5.3/MiniMax-M3 结果被判无效 | 需在锁定版 harness 上跑 6–10 个配置 × 38 题 |
| 三层指标对比（RQ2） | 历史审计有定性结论（如 99/202 为源码一致性而非运行时） | 需在新结果上同时记录三层指标 |
| 可复现的校准证据 | 10/38 有本地归档，28/38 为用户确认 | 28 题本地补跑 |
| 任务相关改动规模 | 只有整段 release diff（均值 468 文件） | 统计任务相关文件数、鸿蒙黄金解改动文件数与 LOC |
| 失败类型学（RQ5） | 无 | 人工标注协议 + 双人一致性 |
| Dev/Hidden 切分 | 无 | 按项目分层抽样 |

**与 IPD 计划的关系**：IPD 的"长程开发 45 题"在仓库中尚未出现。如果投稿时只有现有 38 题，论文应聚焦"跨生态共演进"这一类，长程开发题留作后续版本，避免在论文里承诺不存在的题型。

---

## 7. 投稿时间线建议

| 选项 | 截稿（需核实 ARR 日程） | 可行性 |
|---|---|---|
| ACL 2027（ARR 2 月轮次） | 约 2027 年 2 月中旬 | 需在 **1 月底前**完成主实验；与 IPD 节前冲刺和春节窗口冲突，**风险高** |
| EMNLP 2027（ARR 5 月轮次） | 约 2027 年 5 月 | 可利用 IPD W8–W10 的春节集群消融结果和 W11–W12 的稳定性数据，**推荐** |
| 先发 arXiv + 开源 Dev 集 | 与 IPD GA（3/15）同步 | 先占坑，防止被同类工作抢先 |

---

## 8. 下一步可以由我继续做的事（仍然不改动工作区）

1. 只读统计 38 题的**任务相关**文件数、鸿蒙 base 规模（文件数 / LOC），填进 Tab 1。
2. 起草完整 LaTeX 版 Introduction + Related Work（英文，带 BibTeX，逐条核实引用）。
3. 设计 RQ3/RQ4 的消融实验矩阵和 token 预算估算，与 IPD 的 5–9 亿 token 预算对齐。
4. 起草失败类型学标注指南。
