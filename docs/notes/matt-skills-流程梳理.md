# Matt Pocock 的 Agent Skills：仓库梳理与开发流程

> 整理时间：2026-11-30 ｜ 上游仓库：<https://github.com/mattpocock/skills>

## 一、仓库速览

| 项  | 内容                                                            |
| -- | ------------------------------------------------------------- |
| 仓库 | `mattpocock/skills`                                           |
| 作者 | Matt Pocock（Total TypeScript / AI Hero 创始人，TypeScript 圈知名教育者） |
| 定位 | "Skills for Real Engineers" — 真实工程用的 Agent 技能，不是 vibe coding  |
| 规模 | 约 33.6 万 stars、2.8 万 forks（截至整理时）                             |
| 许可 | MIT                                                           |
| 形态 | 几乎全是 Markdown，无运行时代码。每个技能是一个目录 + `SKILL.md`                   |

## 二、核心主张

**反「流程接管」。**<u> README 开篇点名批评 GSD、BMAD、Spec-Kit 这类方案：它们帮你拥有流程的同时，也拿走了你的控制权，流程本</u>身出 bug 时极难排查。Matt 的方案反过来——**small, easy to adapt, and composable**，鼓励你直接改。

**理论来源不是自创，是经典工程书**：《程序员修炼之道》、Eric Evans《领域驱动设计》、Ousterhout《软件设计哲学》、Kent Beck《解析极限编程》。

**针对四类失败模式：**

| 失败模式               | 解法                           | 对应技能                                                |
| ------------------ | ---------------------------- | --------------------------------------------------- |
| Agent 没做我想要的（对齐失败） | 拷问式访谈，反复追问直到设计树每个分支都有结论      | `/grill-me` `/grill-with-docs`                      |
| Agent 太啰嗦、用词发散     | 用项目术语建立共享语言，20 个词压成 1 个词     | `GLOSSARY.md` + `/domain-modeling`                  |
| 代码跑不起来             | 反馈回路：静态类型 + 浏览器 + TDD 红-绿-重构 | `/tdd` `/diagnosing-bugs`                           |
| 代码变成泥球             | 每天投资系统设计，深模块、小接口、干净接缝        | `/codebase-design` `/improve-codebase-architecture` |

**最巧的结构设计：按「谁能调用」二分。**

- **User-invoked**（只能你手动敲，如 `/grill-me`）：职责是**编排流程**。
- **Model-invoked**（你或 Agent 都能触发）：承载**可复用的纪律**。

规则：user-invoked 可以调用 model-invoked，但**永远不能调用另一个 user-invoked**。这条约束保证了流程不会互相嵌套失控。

## 三、五类路由（`/ask-matt` 是这张地图）

```
主流程（idea → ship）
   └─ 两条 on-ramp 汇入 + 一条从代码库健康回灌
独立技能（脱离流程单独用）
词汇层（在底层支撑，两个 model-invoked 参考）
```

## 四、主流程：从想法到上线

| # | 技能                               | 干什么                                  | 产出物                 | 上下文动作                |
| - | -------------------------------- | ------------------------------------ | ------------------- | -------------------- |
| 1 | `/grill-with-docs`               | 拷问式访谈打磨想法，同时建领域模型                    | `GLOSSARY.md`、ADR   | —                    |
| 2 | `/prototype`（可选绕行）               | 用丢弃式代码回答「纸上定不了」的设计问题                 | 单个 HTML / UI 变体     | 两侧用 `/handoff` 桥接    |
| 3 | `/to-spec`                       | 把对话沉淀成 spec，发布到 issue tracker        | spec issue          | —                    |
| 4 | `/to-tickets`                    | 拆成 tracer-bullet 工单，每个声明阻塞边          | 工单集合（含 blocking 关系） | **到这里才可以清上下文**       |
| 5 | `/implement` 或 `/implement-spec` | 按工单实现；单工单 vs 整图并行                    | 代码 + 提交             | 每个工单前 `/clear`       |
| 6 | `/code-review`                   | 双轴评审：Standards（规范/坏味道）+ Spec（是否忠实实现） | 评审意见                | 并行子 Agent            |
| 7 | `/pr` → `/retro`                 | 组织 PR 正文；复盘并改进 Agent 环境              | PR、环境改进项            | retro 在当次 session 内跑 |

**两个分叉点是整张图的判断核心：**

1. **问题能靠对话定，还是必须跑起来才知道？** 需要可运行答案 → 绕行 `/prototype`（在独立目录，所以正好用 `/handoff` 进出）。
2. **这次构建跨不跨 session？** 跨 → `/to-spec` + `/to-tickets`；不跨 → 直接 `/implement`，同一个窗口做完。

**两种实现方式的分野：**

- `/implement`：一次一个工单，工单之间 `/clear`。适合你想亲自掌舵。
- `/implement-spec`：把工单读成**任务图**，在「就绪前沿（ready frontier）」上并行跑实现子 Agent，全部落到一个集成分支。适合你想当指挥官。

## 五、On-ramp 与旁路

**三条汇入主流程的入口：**

- **工单堆积** → `/triage`：按 triage 角色状态机推进，产出 agent-ready 的 issue。注意：只处理**别人提的**问题，`/to-tickets` 自己产的工单已经 ready，不要重复 triage。
- **东西坏了** → `/diagnosing-bugs`：在拿到「一条已经对这个 bug 变红的命令」之前，**拒绝开始推测**。然后最小化 → 假设 → 埋点 → 修复 → 回归测试。
- **巨大而模糊的工程** → `/wayfinder`：当一个 session 装不下时，在 tracker 上铺一张**决策工单地图**，逐个消解，产出**决策而非交付物**。雾散之后**只交接不建造**，汇入 `/to-spec`。

**代码库健康（非功能开发）：** `/improve-codebase-architecture` 扫描「加深机会」，出 HTML 报告，选一个后进入拷问。建议每隔几天跑一次。注意它是**勘察，不是救援**。

**词汇层（两个 model-invoked 参考）：** `/domain-modeling`（领域语言）、`/codebase-design`（深模块词汇：module / interface / depth / seam / adapter / leverage / locality）。

**完全独立：** `/grill-me`（无工作目录时的无状态拷问）、`/grilling`（访谈原语）、`/prototype`、`/research`（后台 Agent 查一手资料，落到带引用的 md）、`/to-questionnaire`（答案在别人脑子里时，写问卷去问）、`/wizard`（只有人能做的步骤，生成交互式 bash 向导）、`/wait-what`（一句话没听懂，让它用你的词汇重讲）、`/teach`、`/writing-for-agents`。

## 六、上下文纪律（最容易被忽略的一半）

**Smart zone ≈ 150k tokens。** 超出后模型推理质量下滑，此时不要硬撑。

关键规则：

- **第 1–4 步必须待在同一个不中断的上下文窗口里**（访谈、spec、工单共享同一份思考），到 `/to-tickets` 之后才允许压缩或清空。
- **每个 `/implement` 都从干净窗口开始**，工单是自包含的，上一个工单的上下文可以丢弃。

**Phase boundary（阶段边界）五选项，顺序即优先级：**

| 选项           | 什么时候用                                                              |
| ------------ | ------------------------------------------------------------------ |
| **Continue** | 下一阶段需要这一阶段的原文，或还有 smart zone 余量。**唯一能保住 session 作为一手资料的选择，所以先排除它** |
| `/clear`     | 后面全是可丢弃的。最便宜，但选错无法撤销                                               |
| `/handoff`   | 有东西必须搬运：换 harness、换目录、给同事、期中分叉子任务。**只买到可移植性**                      |
| Subagent     | 任务足够紧，可以脱手后台跑                                                      |
| `/compact`   | 以上都不满足。**是默认，不是首选**                                                |

常见误区：把 `/handoff` 当成通用的「换窗口」手段（它只给可移植性）；把 `/compact` 当第一选择（树的最底层才是它）。

## 七、安装结果

**已安装 27 个技能**到 `~/.workbuddy/skills/`，全部通过「目录名 = frontmatter name」校验。

**Engineering（20 个）**  
`ask-matt` `setup-matt-pocock-skills` `grill-with-docs` `to-spec` `to-tickets` `implement` `implement-spec` `code-review` `tdd` `diagnosing-bugs` `prototype` `research` `domain-modeling` `codebase-design` `improve-codebase-architecture` `triage` `wayfinder` `retro` `pr` `wizard`

**Productivity（7 个）**  
`grill-me` `grilling` `handoff` `teach` `to-questionnaire` `wait-what` `writing-for-agents`

**未安装（有意跳过）**

| 目录                                                          | 原因                                                                    |
| ----------------------------------------------------------- | --------------------------------------------------------------------- |
| `skills/in-progress/*`                                      | 8 个未稳定技能（chief-of-staff、software-factory、perfect-docs 等），上游自己也没放进正式列表 |
| `skills/misc/migrate-to-shoehorn` `scaffold-exercises`      | 强 TypeScript / 教学仓库专用                                                 |
| `skills/misc/git-guardrails-claude-code` `setup-pre-commit` | 绑定 Claude Code 的 hook 与特定 pre-commit 栈                                |
| `skills/deprecated/*`                                       | 已废弃                                                                   |

## 八、怎么开始用

1. **首次使用，先跑 `setup-matt-pocock-skills`**。它是前置条件：要配置 issue tracker（GitHub / GitLab / 本地 markdown / 其他）、triage 标签词表、`GLOSSARY.md` 与 ADR 的存放位置。其他工程技能的路径都依赖这份配置。
2. 然后用 `ask-matt` 描述你的处境（「我有个想法不知道从哪开始」「一堆 bug 报告堆着」「这个 session 跑太长了」），它只告诉你下一个该敲什么，**不会替你开工**。
3. 没有代码仓库、只想打磨一个方案时，用 `grill-me` 而不是 `grill-with-docs`。

**更新方式：** 上游更新很频繁（每几天就有 changeset）。重跑一次克隆覆盖即可：

```bash
git clone --depth 1 https://github.com/mattpocock/skills.git /tmp/matt-skills
cp -r /tmp/matt-skills/skills/engineering/* /tmp/matt-skills/skills/productivity/* ~/.workbuddy/skills/
```

**已知坑（上游文档自己承认）：** user-invoked 技能带 `disable-model-invocation: true`，部分 harness 会把这些技能从注入的技能列表里隐藏，导致 Agent 误报「没安装」。技能其实是在的，直接调用即可。
