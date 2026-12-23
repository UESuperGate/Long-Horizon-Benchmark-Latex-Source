# LohoBench Introduction 方案（2026-12-23 更新版）

> 依据最新仓库状态（20 任务 / 1005 例，含 Telegram / Element X / Signal / Wikipedia / WordPress）及 2026-12-23 确认的五项口径更新。

## 已确认的五项口径

| 项目 | 决议 |
|---|---|
| 主数据集 | **20 个长程任务 / 1,005 个测试用例**（Telegram 8, Element X 5, Wikipedia 3, Signal 2, WordPress 2） |
| Checkpoint | 目前尚未加入，后续会补；**按已有顺序 checkpoint + 历史回归**来写，具体数量用占位符 `[M]` |
| 双端赛道 | **`LohoBench-Android` 与 `LohoBench-Harmony` 都会做**（当前先完成 ArkTS 端，Android 端后续补跑）；保留双端受控对照叙事 |
| 实验分数 / 区分度 | 任务难度仍在调整；**不写 5.7% 地板效应**，所有分数与差距均留 `[XX]` placeholder |
| Declarative State 角色 | **不再做运行时状态注入**；State-IR 仅作为规格层，用来生成**双端语义一致的动态测试用例**，运行时通过真实模拟器 UI 交互（L4）、持久化/协议（L3）与冷启动恢复（L5）执行 |

## Introduction 6 段结构（目标：ACL 约 1 页）

1. **P1 背景与鸿蒙切入点**
   - Issue 级基准逼近饱和，前沿转向多阶段长程演进（FeatureArc、Multi-step SWE、FeatureLoop）与真实移动应用工程（Android Bench 2.0、OpenHarmony Bench）。
   - 在新兴低资源生态 **HarmonyOS（ArkTS/ArkUI）** 中，应用级评测依然稀缺，现有单任务评测编译率近饱和（OpenHarmony Bench: 94.8%–100.0%）、任务完成率跨度有限（48.4%–58.4%）。
   - 真实移动特性开发往往跨越多版本与多子系统，顺序演进中的微小缺陷会持续累积并引发既有功能回归。

2. **P2 核心缺口（三难困境 + 单生态盲区）**
   - **验证深度不足**：单元测试够不到真实 UI/生命周期；纯截图/视觉裁判成本高且难跨生态保持一致；纯构建检查漏掉持久化与冷启动状态丢失。
   - **单生态无法归因**：现有移动端基准仅测单一生态，无法回答“长程失分有多少来自任务复杂度，有多少来自生态资源稀缺”。

3. **P3 方法：State-IR（作为跨平台测试生成规格，不做状态注入）**
   - 洞察：Android Jetpack Compose 与 HarmonyOS ArkUI 共享声明式范式 \(\text{UI} = f(\text{state})\)。
   - `State-IR` 将发版需求与上游代码/测试证据提炼为**单一来源的平台无关状态转移规格**（`state_spec.json`：`given / event / expected / compositePredicates`），再投影生成 Android 与 HarmonyOS **语义等价的动态测试用例**。
   - 强调执行方式：**不做运行时状态注入**，所有用例均在真实模拟器上通过实际 UI 交互、协议/持久化验证与进程强停冷启动执行，避免“状态注入绕过真实可达路径”的质疑。

4. **P4 基准：LohoBench（双端资产 + 完整客户端 + 五层评测 + 硬校准门）**
   - 规模：5 个真实开源应用（Telegram、Element X、Signal、Wikipedia、WordPress）、**20** 个跨版本长程任务、**`[M]`** 个顺序 checkpoint、**1,005** 个测试用例。
   - 真实底座：从完整客户端源码级剥离目标功能构建 `base`（禁用开关作弊），仅向 Agent 提供产品级 PRD（不泄露内部类名、用例清单或脚手架）；外部服务由本地受控网关替代并明示边界。
   - 五层验证：L1（构建打包）与 L2（源码接线/反作弊）仅作准入门；**L3（持久化与协议）、L4（真实模拟器 UI 工作流）、L5（冷启动恢复）**计分。
   - 硬校准门槛：在两套独立实现上严格通过 `Base 0/1,005` 与 `Golden 1,005/1,005`。
   - 双端赛道：**`LohoBench-Android`** 与 **`LohoBench-Harmony`** 共享同一规格与用例集（可选迁移设定 `LohoBench-Migrate`），构成受控生态对照。

5. **P5 实证发现预告（全部保留 placeholder）**
   - 整体与区分度：最强配置通过率 `[XX]%`，模型间极差 `[XX]` 个百分点，随 checkpoint 推进的累积衰减曲线。
   - 分层级联：即使通过 L1/L2 准入门，Agent 在 L3 → L4 → L5 上呈现显著逐层跌落（`[XX]% → [XX]% → [XX]%`）。
   - 双端对照：`LohoBench-Harmony` 相对 `LohoBench-Android` 的低资源生态惩罚 `[XX]` 个百分点，以及 `[机制消融/迁移]` 发现。

6. **P6 贡献列表（3 条）**
   - **State-IR 测试生成框架**：单一来源声明式状态规格 → 双端语义等价动态测试用例投影 + L1–L5 五层真机/模拟器评测与 `0/1005 → 1005/1005` 校准门。
   - **LohoBench 基准**：基于 5 个完整开源移动应用的 20 个跨版本长程任务、1,005 个用例，覆盖 `LohoBench-Android` 与 `LohoBench-Harmony`。
   - **实证分析**：多模型评测、分层失败级联、长程 checkpoint 回归与跨生态受控对照。

## 后续补数/核实清单
- [ ] 任务难度调整定稿后填入 `[XX]`（总体通过率、模型极差、L3/L4/L5 分层通过率、Android vs Harmony 配对差距）
- [ ] 补齐 checkpoint 后填入 `[M]`（总 checkpoint 数、每题平均 checkpoint 数）及回归指标
- [ ] 核实并补齐 BibTeX：SWE-bench、FeatureArc、Multi-step SWE、FeatureLoop、Android Bench 2.0、OpenHarmony Bench（arXiv:2608.16022）、ArkTrans、Illusion of Diminishing Returns
