# 命名与标题决议（2026-12-23）

> 本文件优先于 `acl_paper_story*.md`、`acl_paper_writing_guide_v3.md` 中的旧名称（HM-LHBench、StateEvoBench、DualHorizon 等）。

## 论文标题（已定）
**LohoBench: Benchmarking Long-Horizon Coding Agents on Mobile Applications via Declarative State Oracles**

## 命名
| 对象 | 名称 | 说明 |
|---|---|---|
| Benchmark 总名 | **LohoBench** | Long-Horizon Benchmark；查重：未发现同名 benchmark，但相近有 LoHoSearch（arXiv:2606.12837，搜索 Agent）、LoCoBench、LoLBench、LIBERO-LoHo，正文首次出现需带 "Mobile" 限定 |
| 安卓子集 | **LohoBench-Android** | Track A（Android 长程开发） |
| 鸿蒙子集 | **LohoBench-Harmony** | Track B（ArkTS 长程开发） |
| 迁移设定 | **LohoBench-Migrate**（暂定） | Track C（Android 参考源码 → ArkTS） |
| 方法 | **State-IR** | 声明式状态作为跨平台动态测试中间表示；对应标题中的 "Declarative State Oracles" |

## 标题措辞说明
- 标题未写 Android / HarmonyOS，定位为 "Mobile Applications"，便于后续扩展到 iOS 等生态；双端设计在摘要首句与 Fig 1 中点明。
- 标题未写 error accumulation / 低资源惩罚等结论性措辞（实验数据尚未产出）；待主实验完成后再决定是否写入副标题。

## 待同步
- [ ] 将 writing_plan 下三份旧文档中的项目名统一替换为 LohoBench（尚未改动，旧文档保持原样以保留讨论历史）
- [ ] 摘要首句补充 "Android and HarmonyOS"
