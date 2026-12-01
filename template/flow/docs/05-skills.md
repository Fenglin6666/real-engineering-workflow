# 技能接口

> [索引](../README.md) · 上一节：[目录与加载](04-workspace.md) · 下一节：[线上反馈](06-runtime.md)

**技能挂在它发生的那一页。** 每个阶段文档开头的「开工」块是唯一权威——那里写着用哪个 skill、第一句说什么、什么时候换下一个。这一页只回答三个问题：入口技能是什么、装了哪些、为什么不装另外一些。

## 三个入口技能（可选，不随模板）

**模板不发这三个。** 它们在仓库的 `docs/skills/`，需要时手动拷进项目的 `.workbuddy/skills/`（或用户级 `~/.workbuddy/skills/`）。不装也能跑，只是前三关得人手动点名。

装好之后是这样三个：

| 技能 | 进哪一关 | 做的事 |
| --- | --- | --- |
| `stage-intent` | 意图 | 读游标与目标 → 拷问五个字段 → 停在出口，不写代码 |
| `stage-behavior` | 行为 | 把需求裁成 `B-*.md`，拒绝技术决策 |
| `stage-implement` | 实现 | 切纵向切片 → 逐条红绿 → 遇停工五条先停 |

**它们不是新的流程，是那三页「开工」块的触发按钮。** 进去之后照样按 `flow/docs/02-stages/` 执行，一个字都不省。

### 为什么需要这三个

因为 Matt 原版的三个技能**模型调不动**。`grill-with-docs`、`to-spec`、`to-tickets` 的 `SKILL.md` 里都写着：

```yaml
disable-model-invocation: true
```

这一行的作用是把技能从模型的可见名单里摘掉。看不见就调不动，只有人手动 `/grill-with-docs` 才行。而这三关恰好是最需要「Agent 自己知道该开始拷问了」的三关——政策写在 `AGENTS.md` 里也没用，它指向一个模型看不见的函数。

**判断一个技能要不要做入口，只有一个问题：它的 `SKILL.md` 里有没有 `disable-model-invocation: true`。** 有，就得做入口；没有，就直接在「下个动作」里点名它。

所以结构和对账没有入口技能：`codebase-design`、`code-review`、`pr` 本来就能被自动调用。

### 入口技能只能转调「没标记」的底层技能

`Skill(x)` 里那个 `x` 如果自己也标了 `disable-model-invocation`，入口技能一样调不动它——标记是跟着技能走的，不跟着调用者走。

所以三个入口的技能分了两类：

| 入口 | 能转调 | 只能自己做 |
| --- | --- | --- |
| `stage-intent` | `grilling`、`domain-modeling` | —— |
| `stage-behavior` | `domain-modeling` | 裁规格（`to-spec` 调不动，写法写在入口里） |
| `stage-implement` | `tdd`、`diagnosing-bugs` | 切 ticket（`to-tickets` 调不动，判据写在入口里） |

**这就是入口技能里为什么要写做法，而不只写「去调某某」。** 光写转调，断在第一跳。

### 别给入口技能加那个标记

加了，这一整个机制就退化回「必须人点」。`stage-*` 三个的字数要压住——它们每次会话都出现在技能名单里，而名单是常驻的。

## 阶段 → 技能（索引，不含指令）

| 阶段 | 入口 | 底层技能 | 作用 |
| --- | --- | --- | --- |
| 意图 | `stage-intent` | `grilling`、`domain-modeling` | 拷问并落盘；后者管术语 |
| 行为 | `stage-behavior` | `domain-modeling`（`to-spec` 仅人可调） | 裁成规格，拒绝技术决策 |
| 结构 | —— | `codebase-design` | 切模块，先给代价再给结论 |
| 实现 | `stage-implement` | `tdd`、`diagnosing-bugs`（`to-tickets` / `implement-spec` 仅人可调） | 切纵向切片；红绿；诊断卡住的红 |
| 对账 | —— | `code-review`、`pr` | 四问 + 追问 why；收尾开 PR |
| 旁路 | —— | `prototype`、`research` | 只回写结论，产物不进主流程 |
| 线上 | —— | —— | [线上反馈](06-runtime.md) 的链路目前是手动的 |

**入口技能不装也能用。** 三页「开工」块里，入口技能只是先说「读游标 → 按这一页执行」；底层技能缺了，就按那页的判据自己做。模板本来就不带 `.workbuddy/`。装了入口技能，前三关少一次手动点名；不装就手动点，其余一字不差。

## 装了但不进阶段的

| skill | 为什么不进 |
| --- | --- |
| `ask-matt`、`grill-me` | 元技能：用来问"我该用什么流程"，不是流程本身 |
| `wizard` | 交互式走一遍配置步骤，与五阶段无接口 |
| `to-questionnaire`、`teach` | 面向需求收集与教学，上线之外无处挂 |
| `writing-for-agents` | 写 Agent 文档的规范，做这套模板时用，做项目时不用 |
| `setup-matt-pocock-skills` | 一次性配置，装完就完 |

## 周期用的（不属于某一次交付）

`retro` 每个里程碑后复盘 · `improve-codebase-architecture` 定期扫隐性断点 · `triage` 处理堆起来的 issue · `wayfinder` 找方向 · `handoff` 换上下文时交接 · `wait-what` 沟通跑偏时拉回来

这些按需调用，不挂进任何阶段——它们管的是"每隔一段时间"，不是"这一次怎么做"。

## 按阶段安装，不全量挂载

实现只需要 `to-tickets` + `tdd`，挂 20 个技能会先烧掉几千 token，还会让 Agent 被无关技能干扰。

**技能是工具，不是收藏。**
