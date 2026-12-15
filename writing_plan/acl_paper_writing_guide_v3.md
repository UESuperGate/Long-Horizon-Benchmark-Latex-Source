# 论文写作指南 v3：先做新颖性审计，再定 story，再逐节写

> [!WARNING]
> 本次检索**推翻了 v2 里的两个核心说法**（见 §1）。下表的文献信息来自联网检索摘要，其中部分条目（尤其是 2026 年的 arXiv 号、具体数字、模型名称）**我无法逐条核实**，引用前必须打开原文核对。我标了【较可信】/【待核实】。

---

## 1. 新颖性审计：哪些"没人做过"其实已经有人做了

### 1.1 已被占据的主张（不能再当创新点）

| v2 中的主张 | 检索到的已有工作 | 结论 |
|---|---|---|
| 长程多阶段演进 + 回归（pass-to-pass） | **FeatureArc**（2–10 阶段，F2P + P2P；首阶段 ~62.7% → 全链 ~28.5%；失败阶段 72.9% 含继承缺陷；后续阶段 ~95% 不察觉早期错误）【待核实】；**FeatureLoop**（需求演进 + 失败反馈，累积检查）；**EvoCode-Bench**（多轮演进/冲突需求）；**MACBench**（前端 Web 应用持续演进，ACL 系）；**SWE-EVO**（release 级）；**RoadmapBench** | ❌ **"长程 + 回归 + 误差累积"本身不是新点** |
| Chained vs Oracle-reset 对照 | **Multi-step SWE**（5–15 个依赖步骤，每步建在 Agent 自己的前序代码上）的检索摘要显示其评测涉及 chained/reset 两种范式【待核实：是否真的有 reset 对照】 | ⚠ 很可能已有，**ECF 不能当创新点**，只能当分析工具 |
| 误差累积的理论解释 | **The Illusion of Diminishing Returns**（Sinha et al., arXiv:2509.09677, ICLR）：单步精度小幅提升→可执行长度指数增长；提出 **self-conditioning**（上下文里有自己的错误会更易再错）【较可信】 | 这是你们必须引用的理论基础，也意味着"错误会复合"是共识，不是发现 |
| "现有移动端 benchmark 太简单、分数扎堆" | **Android Bench 2.0**（Google；长程任务、真机模拟器、确定性测试 + LLM 视觉裁判；强配置严格通过率约 23%–40%，1.0 版曾近 90% 饱和）【待核实】；**OpenHarmony Bench**（arXiv:2608.16022；153 任务，真机驱动；构建成功 94.8%–100.0%，任务完成 48.4%–58.4%，spec-driven ≤35%）【较可信】；**MobileDev-Bench**（Android/RN/Flutter issue 解决） | ⚠ **必须收窄口径**：不能笼统说“所有移动端 benchmark 区分度低”（会撞上 Android Bench 2.0）；**限定到鸿蒙 App 生态则完全站得住**（鸿蒙 App 级 benchmark 稀缺，OpenHarmony Bench 构建已饱和在 94.8%–100%，任务完成跨度仅约 10 个百分点） |
| Android→鸿蒙迁移 | **A2HTrans**、**HMOS-Migrator**、**ArkTrans**（arXiv:2606.07085，含 100 个 Compose + 100 个 SwiftUI 文件、8 类 UI 状态场景的并行基准，直译编译成功率 0–35%）、ATH（GUI 测试迁移） | ⚠ 迁移方向已有方法与小基准；ArkTrans 甚至已把"声明式状态映射"当作核心难点 |
| UI 状态 IR 用于跨平台测试 | 跨平台 GUI 测试迁移里已有"把原生视图树归一化为平台无关 IR"的工作（如南大系的测试迁移研究）【待核实】 | ⚠ "IR"这个词本身不新；但它们的 IR 是**从视图树/无障碍树抽取**，用于**测试迁移**，不是**从声明式 state 变量出发的评测 oracle** |

### 1.2 仍然站得住的空白（需要在写作中"证明"）

| 候选新颖点 | 检索结果 | 证据强度 | 如何加固 |
|---|---|---|---|
| **A. 以声明式 state（而非视图树/截图/LLM 裁判）作为评测 oracle，可直达深层状态并跨 Android/ArkTS 共享** | 已查到的移动端 benchmark 采用：构建 + 真机驱动检查（OpenHarmony Bench）、确定性测试 + LLM 视觉裁判（Android Bench）、issue 补丁测试（MobileDev-Bench）。**没有查到**用"state 注入 + 事件序列 + 状态/UI 契约"做跨平台共享 oracle 的 | 中（"没查到"≠"没有"） | 做系统检索（§6）；做 oracle 与 LLM 裁判/真实 UI 点击的对比实验（可靠性、成本、flaky、抗投机） |
| **B. 同一语义契约在 Android 与 HarmonyOS 上执行，使"生态因素"成为受控变量** | 找到的是单生态 benchmark，和**翻译类**并行基准（ArkTrans，规模小、偏编译）；通用的"高/低资源语言配对"研究存在（MultiPL-E、CangjieBench 等），但属于函数/算法题，不是应用级长程 + 运行时 UI | 中 | 报告配对分析的统计检验；明确与 MultiPL-E 式配对的区别（应用级、长程、运行时） |
| **C. 在移动端 UI 应用上研究"长程误差累积"，并分析声明式 state 层面的错误类型** | FeatureArc 等均为通用/Web 后端或多语言仓库；MACBench 是 Web 前端；**未查到**专门针对移动端声明式 UI 的长程演进 benchmark | 中 | 失败类型学（状态漂移、生命周期、异步、回归），强调"UI 状态错误"在移动端的特异性 |
| **D. 四向校准（Android/ArkTS × base/final）验证 oracle 本身** | 评测有效性方向有 ABC checklist、UTBoost（ACL'25）、PatchDiff 等，**事后审计**为主；未查到"用两套独立实现交叉验证 oracle"的构造期做法 | 中偏弱 | 报告 oracle 缺陷发现率（四向校准抓出了多少有问题的用例）——这是实锤 |
| **E. 完整的 Android ↔ HarmonyOS 双端可复现资产（含 38 题、544 例）** | 资源贡献，规模与完整度是卖点 | 取决于最终规模 | 以数据说话 |

### 1.3 结论：必须调整 story 的主次

> **不要把"长程误差累积"当作新发现来写**——FeatureArc、Multi-step SWE、Illusion of Diminishing Returns 已经把它讲透了。
> **把"长程"降为"设计原则与度量框架"，把创新点放在 ①State-IR oracle ②双端受控对照 ③移动端声明式 UI 这个未被覆盖的领域上**，同时用实验回答一个别人没回答的问题：**"误差累积在移动端声明式 UI 里长什么样？生态（高资源 vs 低资源）如何改变累积速度？"**

### 修订后的 Thesis
> 移动应用的长程开发出错，往往不是"写不出代码"，而是**声明式状态在多轮演进中悄悄漂移**。我们提出 State-IR——把声明式 UI 的状态作为跨平台动态测试的中间表示——并据此构建首个在 Android 与 HarmonyOS 上执行**同一语义契约**的长程 Agent benchmark。它让我们第一次能在应用级长程任务里，**把生态资源丰度当作受控变量**，并刻画误差累积在状态层面的形态。

这条 thesis 的优势：每一个"首次"都落在你已有且别人（据检索）没有的资产上，而不是落在已被占领的"长程"概念上。

---

## 2. 论文怎么写：逐节指南

建议结构（ACL 8 页正文，Limitations 不计页）：

| 章节 | 页数 | 核心任务 |
|---|---|---|
| Abstract | — | 5 句：问题 / 缺口 / 方法 / 资产规模 / 3 条发现 |
| 1 Introduction | 1.0 | 讲清"为什么长程 + 状态 + 双端"必须一起出现 |
| 2 Related Work | 0.75 | 四段，每段末尾落到"我们不同在哪" |
| 3 State-IR 与任务形式化 | 1.25 | 方法核心，必须有形式化与一张总览图 |
| 4 Benchmark 构建 | 1.25 | 数据来源、契约构造、四向校准、统计表 |
| 5 实验设置 | 0.75 | Agent、预算、指标、三个 Track |
| 6 结果与分析 | 2.0 | 4–5 个 RQ，每个一图/一表一句结论 |
| 7 Conclusion | 0.25 | — |
| Limitations / Ethics | 不限 | 主动写，审稿人会看 |

### 2.1 Abstract（模板）
1. 长程移动应用开发中，Agent 的失败常源于多轮演进中的**状态漂移与回归**，现有 benchmark 要么是单点任务，要么只在单一生态、依赖截图/LLM 裁判，难以**确定性、低成本、可对比**地测量。
2. 我们提出 **State-IR**：用声明式 UI 状态变量作为跨平台动态测试 IR，使同一份语义契约可在 Jetpack Compose 与 ArkUI 上执行。
3. 基于 4 个生产级开源应用的 [64] 个真实版本，构建 [38] 个任务/[122] 个 checkpoint/[544] 个用例；每个用例经 **Android/ArkTS × base/final 四向校准**。三个 Track：Android 开发 / ArkTS 开发 / Android→ArkTS 迁移。
4. 评测 [N] 种 Agent 配置：[发现1：累积曲线与区分度]、[发现2：低资源惩罚 X 个百分点，且随 checkpoint 增长而扩大/不扩大]、[发现3：参考源码的净效应]。
5. 开源 Dev 集、harness 与校准证据。

### 2.2 Introduction（五段式，示例句）
- **P1 背景**：Agent 在 issue 级任务上接近饱和；近期工作开始评测多阶段演进（FeatureArc, Multi-step SWE, FeatureLoop）和移动端工程（Android Bench, OpenHarmony Bench）。
- **P2 缺口（精准限定到鸿蒙生态，避免泛化贬低前作）**：*"In the HarmonyOS/ArkTS ecosystem, app-level benchmarks remain scarce, and existing single-task evaluations exhibit saturated build rates (94.8%–100.0%) with compressed task-completion separation (48.4%–58.4% in OpenHarmony Bench). Meanwhile, broader long-horizon benchmarks (FeatureArc, Multi-step SWE) and Android-only suites (Android Bench) each cover one slice, but none simultaneously combines: (i) app-level multi-checkpoint evolution with regression, (ii) a deterministic declarative-state oracle, and (iii) identical executable semantics across two mobile ecosystems. Without (iii), we cannot answer: **how much of long-horizon error compounding comes from task complexity versus ecosystem resource scarcity?**"*
- **P3 难点**：直接点击回放对布局脆弱；LLM/视觉裁判成本高、不确定；单元测试够不到 UI 状态；跨平台视图树差异大。
- **P4 方法**：State-IR 一句话 + Fig 1（同一 case 在 Compose 与 ArkUI 的两种实例化，右侧是同一份契约）。
- **P5 结果与贡献**：3 条贡献 + 3 条发现预告。
> ✅ 写法纪律：**所有"首个/首次"必须附带限定语**（"to our knowledge"、"at application level"、"with a shared executable oracle"），并在 Related Work 里用一张对比表支撑。

### 2.3 Related Work（四段）
1. **Long-horizon / evolving code benchmarks**：SWE-bench → SWE-EVO / RoadmapBench / FeatureArc / FeatureLoop / EvoCode-Bench / Multi-step SWE / MACBench。落点：*"均在通用代码或 Web 场景；判定依据是单元/集成测试，不涉及声明式 UI 状态，也不涉及跨生态。"*
2. **Mobile app & HarmonyOS evaluation**：MobileDev-Bench、Android Bench、OpenHarmony Bench、ArkEval、ArkRepoBench、AndroidBuildBench。落点：*"单生态；判定依赖真机驱动检查或视觉/LLM 裁判；无共享语义 oracle。"*
3. **Cross-platform migration**：A2HTrans、HMOS-Migrator、ArkTrans、ATH、RepoTransBench。落点：*"关注迁移方法或静态快照；本文把迁移作为 Track C，其评测与开发 Track 共享同一 oracle，可配对比较。"*
4. **Evaluation validity & compounding errors**：ABC checklist、UTBoost、PatchDiff、Illusion of Diminishing Returns（self-conditioning）、Lost in Multi-turn。落点：*"我们在构造期用双实现校准 oracle，并在应用级复现、扩展 self-conditioning 结论。"*

**必放的对比表（Tab 1 骨架）**，让读者一眼看出“独占的那一格”：

| Benchmark | 领域 | 生态数 | 多阶段/回归 | Oracle 类型 | 跨生态共享 Oracle | 构造期双实现校准 | 规模（核实后填） |
|---|---|---|---|---|---|---|---|
| SWE-EVO / RoadmapBench | 通用仓库 | 多语言单生态 | Release / 多目标 | 单元测试 | ✗ | ✗ | — |
| FeatureArc / Multi-step SWE | 通用仓库 | 多语言单生态 | ✓（2–15 步 + 回归） | F2P / P2P 单测 | ✗ | ✗ | — |
| MobileDev-Bench | 移动 App | 多框架单任务 | ✗（单 issue） | 补丁测试 | ✗ | ✗ | — |
| Android Bench 2.0 | Android App | 1（Android） | 长程单/多步 | 确定性测试 + LLM 视觉裁判 | ✗ | ✗ | — |
| OpenHarmony Bench | 鸿蒙 App | 1（ArkTS） | ✗（单任务） | 真机驱动检查 | ✗ | ✗ | 153 任务 / 242 F-points |
| ArkTrans | 声明式 UI | 2→1（翻译） | ✗（单页快照） | 编译 + 静态/启发式 | ✗ | ✗ | 200 文件 + 52 页 |
| **Ours (HM-LHBench)** | **移动声明式 App** | **2（Android + ArkTS）** | **✓（3–5+ checkpoint + 回归）** | **State-IR 动态探针 + UI 树** | **✓（同一契约 + `traceDigest`）** | **✓（四向 0/N → N/N）** | **38 任务 / 122 cp / 544 例** |

### 2.4 Section 3：State-IR 与三阶段双端测试合成（论文的方法核心）
> [!IMPORTANT]
> 本节严格对齐仓库实际实现（`explore-skill` → `build_transition_contract.py` / `generate_state_transition_traces.py` → `testgen-skill` + `migration-skill`），**不夸大为“纯自然语言输入 + 纯规则一键生成代码”**，避免审稿人核查代码时质疑。

写成“形式化定义 + 三阶段合成流水线 + 执行协议”：
- **Definition 1（State vector）**：应用可观测语义状态 \(s \in \mathcal{S}\)，由声明式 UI 的 state holder 决定；\(\text{UI}_p = f_p(s)\)，\(p \in \{\text{Compose}, \text{ArkUI}\}\)。
- **Definition 2（State-IR case）**：\(c = (s_0, e_{1:m}, \phi, \psi)\)——初始状态 `given`、事件序列 `event`、期望状态与 UI 契约 \(\phi\)（`expected` / `invariants`）、变异守卫 \(\psi\)（`mutation_guards`）。
- **Three-Stage State-IR Test Synthesis Pipeline（对应 Fig 2）**：
  1. **Stage 1: Evidence-Grounded State Extraction（需求 + 代码证据锚定的状态提取）**
     - 由 `explore-skill` 驱动：以 release notes / 自然语言需求为入口，**结合上游 Android Git 变更、生产状态类（如 `UserStatusState.kt`）与上游测试**，提取平台无关的状态维度（`state_dimensions`）与原子转移（`given → event → expected + invariants`）。
     - 显式说明为何不“仅从纯自然语言提取”：纯 NL 需求天然欠规格（underspecified），无法确定精确枚举、默认值与边界条件；构造期用上游代码锚定真实语义，评测期只向被测 Agent 暴露脱敏后的自然语言需求（`requirement.md`）。
  2. **Stage 2: Deterministic Contract & Trace Compilation（确定性规范契约与 Trace 编译）**
     - 由确定性脚本完成：`build_transition_contract.py`（及早期 5 题的 `generate_state_binding_manifests.py` + `generate_state_transition_traces.py`）校验结构、划分 subtask checkpoints，并为每个用例计算与平台无关的规范摘要 `traceDigest`，同时生成脱敏的公版输入（隐藏 `expect_ui` / `expected` / `caseIds`）。
  3. **Stage 3: Skill-Guided Dual-Platform Adapter Synthesis & Four-Way Calibration（Skill 引导的双端探针合成与四向校准）**
     - 依据 `testgen-skill` 与 `migration-skill`，基于同一规范契约为 Android（Compose/View `Immutable*Probe.kt`）与 HarmonyOS（ArkUI `RuntimeObserver.ets`）分别合成隐藏运行时探针。
     - 通过 `validate_transition_parity.py` 强制校验双端绑定消费完全相同的 `caseId`、语义子句与 `traceDigest`，再经**四向极性校准**（Android/ArkTS × base/final 必须满足 `0/N, N/N, 0/N, N/N`）。
- **三大性质**：**平台无关**（Compose/ArkUI 同契约）；**可控可达**（注入 \(s_0\) 直达深层/异常状态，免去脆弱的多步点击）；**抗投机**（变异守卫 \(\psi\) 拒绝 flag-only、always-success、hardcoded final state 等捷径）。
- **Runtime Execution Protocol**：就绪标记 → 事件 nonce → 重新抓取状态快照与 UI 树；评分器只读注入探针，候选代码无法感知用例 ID 或期望结果。
- **Task & Three Tracks**：给定需求 \(R\) 与 \(k\) 个顺序 checkpoint \(R_1..R_k\)，每步复跑历史回归；同一 State-IR 契约支撑三个 Track（Track A：Android 开发 / Track B：ArkTS 开发 / Track C：Android→ArkTS 迁移）。
> 🔴 **必须正面讨论的局限**：state 注入不等于真实用户可达路径——放一个“SIR vs real_ui 一致率”实验（§3 末尾引到 §6）。

### 2.5 Section 4：Benchmark 构建
1. **来源**：4 个开源应用（Element X、Signal、WordPress、Wikipedia）、64 个真实 Android 版本、38 个 release 区间；筛选标准（长程过滤：跨多模块、≥3 有意义转移、含非 happy path 恢复）与开源许可证。
2. **双端工程与原生依赖**：Android 保留上游源码；ArkTS 对应同版本边界迁移，涵盖原生依赖移植（Matrix Rust SDK、libsignal、RingRTC 等）。
3. **四向校准与质量门控**：定义 \(\text{Pol}(c) = (b_A, f_A, b_H, f_H)\) 必须为 \((0,1,0,1)\)；报告**校准过程中发现并修复的有缺陷用例/契约修订比例**（实证 oracle 质量），以及“源码一致性 ≠ 运行时语义”、“`not_scored` ≠ `fail`”的防误判规则。
4. **受控服务边界**：`mock_pass` 与 `dual_pass` 分开统计，明确哪些外部服务可用有状态受控服务替代、哪些系统/加密/媒体能力必须真实执行。
5. **统计表（Tab 2）**：项目 × 任务 × checkpoint × 用例 × 任务相关涉及文件 × 鸿蒙黄金解 LOC。
6. **防作弊**：隐藏绑定、只读注入、变异守卫；报告变异检出率与黄金解 5 轮连跑 flaky rate。

### 2.6 Section 5：实验设置
- **Agent 配置**：≥3 个模型家族 × ≥2 个 harness（单 Agent / Agent Team），含开源模型。统一预算（时间、token、重试）。
- **指标**：checkpoint 通过率（主）、累积成功曲线 \(S(k)\)、回归率、Build@1（对照）、token/时间成本。使用 IPD 权重（45/25/15/15）时要**同时报告每个分量**，避免被质疑综合分不透明。
- **统计**：每配置 ≥3 次重复；bootstrap 置信区间；配对检验用于 Track 对比。

### 2.7 Section 6：结果（建议 5 个 RQ，每个"一图一句话"）
| RQ | 展示 | 一句话结论的写法 |
|---|---|---|
| RQ1 总体与区分度 | 主表 + 排名 bootstrap | *"最强系统仅完成 X%，系统间极差 Y 点，排名在 95% CI 下稳定/不稳定"* |
| RQ2 累积形态 | \(S(k)\)、\(R_k\)、条件通过率；**前 1 步 vs 全链**对比 | *"X% 的后期失败由继承缺陷导致"*——**与 FeatureArc 的数字对照，指出移动端是否更强/更弱** |
| RQ3 生态效应 | Track A vs B 配对，分 checkpoint 位置 | *"低资源惩罚为 X 点，且随 k 扩大/保持恒定"*——**这是别人没有的结论，是论文的亮点** |
| RQ4 参考源码 | Track C vs B；直译失败统计 | *"Android 源码使通过率 +X / −X，Y% 失败源于 Android API 直译"* |
| RQ5 机制消融 | 四大机制开关；按 checkpoint 分层 | *"上下文压缩主要改善后期 checkpoint"* |
| 补充：Oracle 可靠性 | SIR vs real_ui 一致率；变异检出率；校准缺陷率；flaky 率 | 支撑方法贡献 |

**Chained vs Reset**：保留，但定位为**分析工具**，写成 *"following the protocol in [Multi-step SWE]"*，并强调你们的新增价值是"按生态拆分后的结果"。

### 2.8 Limitations（主动写，审稿人会加分）
鸿蒙底座为任务范围工程而非完整客户端；外部服务用受控服务替代；仅 4 个应用/2 个生态；Android 端可能受预训练污染；state 注入的可达性假设；评测成本高。

### 2.9 Ethics / Reproducibility
许可证（Signal/Element 为 AGPL 类，WordPress GPL，Wikipedia Apache，**需核实**）；测试账号数据隔离；发布内容清单（Dev 集、harness、校准证据、哈希）；Hidden 集的受控评测说明。

---

## 3. 必做实验清单（按优先级，决定论文能否成立）
1. **预实验（门禁）**：3 个强弱差异明显的 Agent × 全 checkpoint，验证区分度 ≥ IPD 目标（极差 ≥10 点）。
2. **Track A vs B 配对实验**（独有结论）。
3. **SIR vs real_ui 一致率** + **变异检出率**（支撑方法）。
4. **与 Android Bench / OpenHarmony Bench 的口径对照**（不贬低，只展示互补：判定方式、成本、flaky）。
5. Chained/Reset 与机制消融。

## 4. 现在要诚实面对的风险
1. 如果实验显示 **"低资源惩罚"很小或与 checkpoint 无关**，亮点会弱化→备选：把重心转到"误差累积的状态层形态 + oracle 方法学"。
2. **Hidden/Dev 切分与污染**：Android 开源代码被模型记住；必须做分析。
3. **时效风险**：这个方向（长程 + 移动 + 鸿蒙）2026 年很热，同类工作迭代快；建议早发 arXiv，并在 Related Work 加 *concurrent work* 小段。
4. **投稿口径**：偏 Resources & Evaluation；方法部分要写出 NLP 听众能共鸣的点（自然语言需求 → 状态契约的"规格形式化"、低资源语言、多轮自我条件化）。

## 5. 新颖性"检索协议"（用来佐证"确实没人做"）
正式写作前，请按下面的查询在 Google Scholar / arXiv / ACL Anthology / Semantic Scholar 各跑一遍并存档截图或结果列表，作为内部证据：

| 主张 | 查询词（组合） | 重点查的会议/年份 |
|---|---|---|
| 共享 oracle 双端 | `benchmark` + (`Android` AND `HarmonyOS`/`OpenHarmony`) + (`agent`/`LLM`) + (`same test`/`shared specification`) | ICSE/FSE/ASE/ISSTA 2025–2026；ACL/EMNLP 2025–2026 |
| State 作为测试 IR | `UI state` / `declarative state` + `test oracle` + `cross-platform` + `Compose` `SwiftUI` `ArkUI` | 同上 + MobileSoft、ICST |
| 移动端长程演进 | `long-horizon` / `multi-stage` + `mobile app` + `coding agent` + `regression` | arXiv cs.SE 2026 |
| 生态受控对照 | `controlled` + `low-resource` + `application-level` + `agent` + `ecosystem` | NeurIPS D&B、ACL 2026 |
| 构造期交叉校准 | `oracle validation` + `two independent implementations` + `benchmark` | ICSE、ASE |
并在 Related Work 中写 "To the best of our knowledge, as of [date]"。

下一步我可以做的事：
1. 逐篇打开上述关键论文（FeatureArc、Multi-step SWE、Android Bench、ArkTrans、OpenHarmony Bench）核对其数字，并整理成真正可用的 BibTeX 与对比表 Tab 1。
2. 起草 Section 3（State-IR 形式化）与 Fig 1 / Fig 2 的草图说明。
3. 以只读方式统计 38 题的 SIR 用例分布，生成 Tab 2 初稿。
