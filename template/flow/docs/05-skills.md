# 和 Matt 技能怎么接

> [索引](../README.md) · 上一节：[目录与加载](04-workspace.md) · 下一节：[线上反馈](06-runtime.md)

## 三层，技能挂在发生的那一层

| 层 | 周期 | 这一层挂什么 | 为什么是这些 |
| --- | --- | --- | --- |
| **项目层** | 周–月 | `grill-with-docs`、`domain-modeling`、`improve-codebase-architecture`、`retro` | 它们改的是"为什么"和"环境"，不针对单次改动 |
| **交付层** | 天 | `to-spec`、`codebase-design`、`tdd`、`implement`、`code-review`、`pr` | 它们作用于一次交付的内环与外环 |
| **会话层** | 小时 | `grilling`、`handoff`、`wait-what` | 它们只管这一次对话，产出不沉淀 |
| **旁路** | — | `prototype` | 不进主流程，只回写结论 |

**会话层不新建文档。** 它是操作手册，不是流程——写进模板会吃掉加载预算（≤5 文件 / 1400 字），而它只在开工那一刻有用。所以它只在这一页出现。

## 阶段映射

| 阶段 | 用哪些 | 怎么改 |
| --- | --- | --- |
| ① | `grill-with-docs` | 输出改到 `intent/goal.md`、`glossary.md` |
| ② | `to-spec` | **裁剪**：只保留行为与验收，拒绝技术决策 |
| ③ | `codebase-design` | 直接用 |
| ④ | `tdd`、`implement` | 直接用，ticket 挂 B-ID |
| ⑤ | `code-review`、`pr`、`retro` | CR 加"四问 + 追问 why" |
| 旁路 | `prototype` | 只用于原型分支，结论回写，代码不合并 |
| 周期 | `improve-codebase-architecture` | 扫隐性断点 |

**原样保留**：`tdd`、`code-review`、`diagnosing-bugs`、`retro`、`handoff`、`wayfinder`、`triage`、`improve-codebase-architecture`——只作用于 ④⑤ 或周期扫描，不碰上游。

**建议弃用**：`to-questionnaire`、`teach`、`wizard`——与五阶段无接口，或与 ⑥ 重复。

`wait-what` 留着。它不是流程技能，是沟通修复工具，本来就不该有接口，也不占常驻预算。按"有没有接口"来判它，判据就用错了。

## 按阶段安装，不全量挂载

④ 只需要 `tdd` + `code-review`，挂 20 个技能会先烧掉几千 token，还会让 Agent 被无关技能干扰。

**技能是工具，不是收藏。**
