# HM-LHBench 论文 Story v2：长程误差累积 × 声明式 State IR × 双端受控对照

> [!NOTE]
> 本版取代 [v1](file:///C:/Users/user/.gemini/antigravity/brain/07a0ce0f-93b6-4d47-84e5-a1ddb14dabb3/acl_paper_story.md) 的主线（v1 以"跨生态迁移"为核心，现降为其中一个 Track）。仍未改动你的工作区；所有实验数字为占位。

## 0. 一句话主张（Thesis）

> **现有移动端 Agent benchmark 把每个任务当作一次性、互相独立的"单点修改"，因此测不出长程开发中真正拉开系统差距的东西——错误累积。我们构建了一个长程、多 checkpoint、带回归的 benchmark，并用声明式 UI 的 *state* 作为跨平台动态测试的中间表示（IR），使同一份语义测试能在 Android 与 ArkTS 上同时执行，从而得到可控的双端对照。**

三根支柱：**① 长程误差累积（卖点）→ ② State-as-IR（方法）→ ③ 双端受控对照（科学价值）**。

---

## 1. 支柱一：长程 = 误差累积的放大器（主卖点）

### 1.1 要把"长程"从修辞变成可测量的科学对象
审稿人会问："3–5 个 checkpoint 就叫长程？"。所以必须**定义并证明**你们的设计确实放大误差，而不是只说"更长"。建议引入下面的指标与对照实验。

| 指标 | 定义 | 说明什么 |
|---|---|---|
| 累积成功曲线 \(S(k)\) | 前 \(k\) 个 checkpoint 全部通过且无回归的任务比例 | 一眼看出"跌落" |
| 条件通过率 \(P(c_k \mid c_{<k})\) | 在前序通过的条件下第 \(k\) 步通过的概率 | 区分"后面更难"与"前面带坏" |
| 回归率 \(R_k\) | 第 \(k\) 步使前序已通过用例失败的比例 | 对应 IPD 的"无回归稳定性分" |
| 能力半衰长度 \(k_{50}\) | \(S(k)\) 降到 50% 的 checkpoint 数 | 与 METR time-horizon 类比的"工程长度" |
| **误差复合系数 ECF** | \(\text{Score}_{\text{reset}} \,/\, \text{Score}_{\text{chained}}\) | **核心**，见下 |

### 1.2 关键对照实验：Chained vs Oracle-reset（强烈建议作为论文的核心实验）
- **Chained**：checkpoint \(k+1\) 在 **Agent 自己第 \(k\) 步的产出**上继续（真实长程）。
- **Oracle-reset**：checkpoint \(k+1\) 从 **黄金解第 \(k\) 步**的工程开始（隔离了"单步难度"）。
- **ECF = reset 得分 / chained 得分**。ECF 越大，说明失分**来自累积**而不是单步本身难。
- 这个设计一次回答三件事：(a) 长程确实放大错误；(b) 不同 Agent 机制（上下文压缩、多 Agent、工程理解）是否在缓解累积；(c) 为什么单点 benchmark 分数会趋同（单步差距小，累积后才分开）。
- 这个实验用你们现有资产即可做：每题都有 base、final 以及多 checkpoint 契约（需确认是否存在**中间 checkpoint 的黄金工程快照**，见 §6）。

### 1.3 对"OpenHarmony Bench 分数趋同"这一论点的处理（重要）
> [!WARNING]
> 我检索到的摘要显示 OpenHarmony Bench 的任务完成率在 48%–58% 之间（spec-driven 类不超过 35%）。**"分数相差不大"需要你们用数据证明，不能直接断言**，否则会被指"贬低前作"。

稳妥写法：
1. 不说"它没区分度"，说"**单任务独立设定下，系统间差距被压缩在 [X] 个百分点内，且排名在 bootstrap 下不稳定**"（需要在公开任务上复现或引用其表格计算）。
2. 在你们的 benchmark 上报告同样的区分度统计：**分数极差、排名 Kendall τ 的 bootstrap 置信区间、相邻系统差异的显著性**。IPD 里"最强基线 30–60%、消融拉开 ≥10 个百分点"可直接作为预注册的目标假设。
3. 给出**长度—区分度曲线**：同一批 Agent，只评前 1 个 checkpoint（等价单点任务） vs 评全链，展示区分度随长度上升。这是比"我们更难"更有说服力的论证——**难度不是目的，区分度才是**。

---

## 2. 支柱二：State 作为动态测试 IR（方法贡献）

### 2.1 为什么这是个好想法（你仓库里已经具备）
声明式 UI 的本质是 \(\text{UI} = f(\text{state})\)。Compose 的 state holder / presenter、ArkUI 的 `@State`/ViewModel 是同一抽象的两种实现。你们的 `state_tests` 协议已经做到：

```
Case = ( given_state , event / transition 序列 , expect_ui + 状态不变量 , mutation_guards )
```
- 平台中立 YAML/JSON（`transitions.json` 的 given / event / expected / invariants），各端只写 **binding**（Android：Compose 语义树/presenter；ArkTS：组件树 + `@State` 快照）。
- 运行时通过 Want/ContentProvider 注入 `given_state`、投递事件、抓取"状态快照 + UI 树"，**严格相位协议**（ready 标记 → 事件 nonce → 新快照），不用 sleep。
- 评分器只读注入隐藏探针，Agent 只能看到脱敏契约（只有 `given_state` 与事件名，看不到 `expected`）。

### 2.2 把它升格为"IR"该怎么讲（避免被当作工程细节）
给它一个名字，如 **SIR（State Interaction Representation）**，并论证三个性质：

1. **平台无关**：同一 Case 在 Compose / ArkUI（理论上还有 SwiftUI、Flutter）上实例化。
2. **可控可达**：直接注入 `given_state` 抵达深层状态（弱网、失败、权限变化、过期事件），不必靠脚本点击走几十步。这使**长程后期的断言可以便宜、确定地执行**——正是长程评测所需（单题 <5 分钟、flaky <1%）。
3. **对布局免疫但对语义敏感**：断言的是状态→UI 契约与状态迁移，不依赖像素/坐标；`mutation_guards` 专门拒绝"只加 flag / 始终成功 / 只处理第一项 / 陈旧状态"这类投机实现。

与已有 GUI 测试评测的对比叙事：
- 点击回放（如 HMOS-Migrator 的录制交互回放、ATH 的 GUI 测试迁移）对布局与流程差异脆弱，且无法直达深层状态；
- 单元测试（SWE-bench 式）无法覆盖 UI 状态与跨组件交互；
- **SIR 位于两者之间：比 GUI 脚本稳，比单测更贴近产品行为。**

### 2.3 必须主动回答的方法学质疑
| 质疑 | 你们已有 / 需要的回答 |
|---|---|
| 状态注入绕过了"可达性"（用户真能走到这个状态吗？） | 你们有 real_ui 驱动校准；论文需报告：SIR 判分与 real_ui 判分的一致率（建议抽样 ≥100 个 case） |
| Agent 能不能为了过测试把 state 写死？ | `mutation_guards` + 隐藏绑定 + 只读注入；需报告"变异检出率"（对变异实现的 kill rate） |
| 契约是不是偏向 Android 实现？ | 四向校准：同一契约让 Android 与 ArkTS 两个**独立实现**都通过，且 base 都失败 |
| 公开传输协议是不是泄漏答案？ | 协议只携带输入；`expect_ui / to_state` 不入候选工作区 |

---

## 3. 支柱三：Android + 鸿蒙双端的贡献怎么说

不要说"我们也有 Android 版"，要说 **"同一份语义资产，换来三个可比较的设定与一个受控变量"**。

### 3.1 一份资产 → 三个 Track（与 IPD 的 45+15 直接对接）
| Track | Agent 输入 | 平台 | 对应 IPD |
|---|---|---|---|
| **A. Android 长程开发** | 需求 + Android base | Kotlin / Compose | 新增（高资源对照组） |
| **B. ArkTS 长程开发** | 需求 + ArkTS base | ArkTS / ArkUI | IPD 的"长程开发 45 题" |
| **C. Android→ArkTS 迁移** | 需求 + ArkTS base + 只读 Android 源 | 跨端 | IPD 的"迁移 15 题" |

同一个 SIR 契约判分，故 **A、B、C 的得分可直接配对比较**。

### 3.2 双端带来的、单端 benchmark 做不到的科学问题
1. **低资源惩罚（Low-resource penalty）**：语义、测试、需求、checkpoint 完全相同，只换生态，Agent 得分差多少？这是干净的**受控变量实验**，比"在 ArkTS 上表现差"这种混杂结论强得多。
2. **参考实现的价值**：C 相比 B 多了 Android 源码。差值 = "跨端参考的净收益"；若 C 出现大量 Android API 直译失败，则可量化"负迁移"。
3. **记忆污染探针**：Android final 版本是公开发布的开源代码，Track A 中 Agent 可能"背"出来；ArkTS 侧不存在这份语料。A 相对 B 的**异常优势**可作为污染信号——把"污染风险"变成可分析的结果而非隐忧。
4. **Oracle 有效性证据**：两个独立实现都通过 = 契约不依赖单一实现（回应 ABC checklist、UTBoost 一类的批评）。
5. **复用性**：SIR 的构造流程（release 挖掘 → 平台中立契约 → 双端绑定 → 四向校准）可迁移到 iOS/SwiftUI/Flutter，这是对社区的方法性贡献。

### 3.3 对"这个领域"的贡献表述（可直接放进 Intro）
> 我们提供（i）首个对声明式 UI 应用以**共享状态语义**同时评测 Android 与 HarmonyOS 的长程 Agent benchmark；（ii）一套把状态变量作为动态测试 IR 的构造与校准方法；（iii）一个可以**把生态因素与任务因素分离**的实验平台。

---

## 4. 整体 Storyline（Intro 逻辑链）

1. **现状**：Agent 在 issue 级与单点 App 任务上快速逼近饱和，系统间差距被压缩（需数据）。
2. **缺口**：真实开发是**顺序演进**——每轮需求叠加在上一轮产物之上。错误会累积：状态漂移、隐蔽异步 Bug、对既有功能的回归。独立任务设定**根本不度量**这一点。
3. **难点**：要评测长程 UI 应用，需要一个 oracle：能**直达深层状态**、**对布局不敏感**、**跨多轮可重复**、**抗投机**。GUI 回放和单测都做不到。
4. **方法**：把声明式 UI 的 state 当作动态测试 IR（SIR），在 Android 与 ArkTS 上实例化同一契约。
5. **资产**：[N] 个长程任务、3–5 个顺序 checkpoint 带历史回归、四向校准。双端 → 三个 Track。
6. **发现（预设）**：(a) ECF > 1，错误累积显著；(b) 区分度随长度单调上升；(c) 低资源惩罚 [X] 个百分点；(d) 参考源码对迁移的收益有限/负迁移；(e) 机制消融（上下文压缩、Agent Team）主要改善后期 checkpoint 而非首步。

### 建议标题（按主线排序）
1. *Errors Compound: A Long-Horizon, Dual-Platform Benchmark for Mobile Coding Agents with State-Level Oracles*
2. *Beyond One-Shot Patches: Measuring Error Accumulation of Coding Agents on Evolving Declarative-UI Apps*
3. *State as Test IR: Cross-Platform Dynamic Evaluation of Long-Horizon Mobile Agents (Android & HarmonyOS)*

### 贡献列表（3 条）
1. **Benchmark**：长程多 checkpoint + 回归的双端移动应用 benchmark（三个 Track），含误差累积度量协议（\(S(k)\)、\(R_k\)、ECF、\(k_{50}\)）。
2. **Method**：SIR——以声明式状态为中间表示的跨平台动态测试构造与四向校准流程，含抗投机变异守卫。
3. **Findings**：量化长程放大效应与区分度提升；低资源惩罚与参考实现的净收益；四大机制（跨文件改造 / Agent Team / 上下文压缩 / 工程理解）的消融。

---

## 5. 研究问题（RQ）重排

| RQ | 问题 | 关键实验 |
|---|---|---|
| RQ1 | 长程是否放大错误并提升区分度？ | \(S(k)\) 曲线、ECF、长度—区分度曲线；对比"仅首个 checkpoint" |
| RQ2 | 错误累积从哪来？ | 回归率分解（新功能失败 vs 破坏旧功能）、失败类型学（状态漂移、异步、跨文件一致性） |
| RQ3 | Agent 机制能否缓解累积？ | 四大机制消融，按 checkpoint 位置分层看增益 |
| RQ4 | 低资源惩罚有多大？ | Track A vs B 配对比较 |
| RQ5 | Android 参考源码帮助还是误导？ | Track C vs B；直译类失败统计 |
| RQ6 | SIR oracle 是否可靠？ | 与 real_ui 一致率、变异检出率、双端独立实现一致性、flaky 率 |

---

## 6. 与现有项目的对接及缺口

| 论文需要 | 现状 | 动作 |
|---|---|---|
| 38 题含多 checkpoint、历史回归 | 38 题共 122 checkpoint（每题 3–5） | ✅ 已有；但 3–5 是否"足够长"需用 ECF 与 \(S(k)\) 证明，必要时增加更长链（见下） |
| **Chained vs Reset 对照** | 未见**中间 checkpoint 的黄金工程快照** | ⚠ 需确认/生成每个 checkpoint 的黄金中间态；这是支柱一的命门 |
| Track A（Android 开发） | 有 Android base/final 与 Android 历史评测，但未纳入统一 Agent 协议 | 统一 Agent 入口与预算，补 Android 侧 Agent 运行 |
| Track C（迁移） | 迁移资产齐全，需"只读 Android 源挂载"沙箱 | 沙箱配置 + 分层 prompt |
| 更长的链 | 每题最多 5 个 checkpoint | 建议增设**链接任务**：同一 base 上顺序叠加 2–3 个相互独立的特性（如同一应用的相邻版本区间），形成 8–12 checkpoint 的"超长链"，用来画 \(k_{50}\) |
| 区分度证据 | 无 Agent 结果 | 先用 3–4 个强弱差异明显的 Agent 做小规模预实验，**验证"拉得开"这一核心假设**，再投入全量 |
| 与 OpenHarmony Bench 对比 | 无 | 引用其表格或复现 1–2 个配置，计算同口径区分度 |
| SIR 与 real_ui 一致率 | real_ui 已校准 | 抽样统计一致率 |
| 污染探针 | 无 | Track A/B 配对 + 发布时间 vs 模型截止日期核对 |

> [!CAUTION]
> **最大风险**：如果预实验显示各 Agent 在你们 benchmark 上也"扎堆"，整个主张不成立。建议在 IPD W2–W3 的 3 题 POC 阶段就加入"3 个强度差异大的 Agent × 全 checkpoint × Chained/Reset 两种模式"的小实验，作为**论文可行性门禁**。

## 7. 风险清单
1. **"长程"定义被质疑**：用 ECF 与 \(k_{50}\) 用数据回应；准备超长链子集。
2. **State 注入 ≠ 真实用户路径**：用 real_ui 一致率回应。
3. **Android 端污染**：把它做成分析而非隐瞒；Track A 的结论需限定。
4. **鸿蒙 base 不是完整客户端**：Limitations 中直说；说明完整客户端迁移是 v2。
5. **投稿口径**：以 ACL 的 Resources & Evaluation 为主；"误差累积 / 长程 Agent 评测"与 NLP 社区关注点（如多轮对话中的性能衰减、长时程执行研究）更贴近，可借此降低"这是 SE 论文"的风险。相关文献（如 *LLMs Get Lost in Multi-Turn Conversation*、*长时程执行中每步精度微小提升的复合效应*一类工作、METR time-horizon）需联网核实后再引用。

## 8. 我建议的下一步
1. 我可以**只读**检查仓库里是否存在各 checkpoint 的中间黄金快照，以及 Android 侧是否已有 chained 式评测脚本，判断 ECF 实验能否直接做。
2. 起草"SIR 形式化"一节（符号、相位协议、变异守卫、与 GUI/单测的对比表）。
3. 设计预实验方案（Agent 选型、预算、判定"拉得开"的统计阈值），并映射到 IPD 的 W2–W3 POC。
