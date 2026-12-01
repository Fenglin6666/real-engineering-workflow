# real-engineering-workflow

一套人机协作开发流程的设计记录，以及可拷进任意项目的模板。

## 这个仓库有两层，别混

| 位置 | 是什么 | 谁在用 |
| --- | --- | --- |
| 根目录 `GLOSSARY.md` + `docs/adr/` | **这套流程自己的**领域模型与设计决策 | 读设计的人 |
| `template/` | **拷给别的项目用**的模板（含 `{{占位符}}`） | 真正开工的项目 |
| `docs/plan/` | 还没落定的重构方案 | 参与评审的人 |
| `docs/agents/` | Matt 技能库的 per-repo 配置 | Agent |

> **v2.0 规划草案在 [`docs/plan/v2.md`](./docs/plan/v2.md)，尚未评审。** 它会改掉下面第 3 条取舍的切分方式——若先读了那一节，再读规划会更顺。

根目录的 `GLOSSARY.md` 说的是"决定 / 承诺 / 前提 / 健康度"这些**流程概念**；`template/.agents/intent/glossary.md` 是留给项目填**业务术语**的空位。两者不是一回事，不要互相同步。

## 用模板

```bash
cp -r template/flow     your-project/
cp -r template/.agents  your-project/
```

然后只填一个文件：`your-project/.agents/intent/goal.md`。填的时候唯一要卡住的地方是能说出一句"谁在什么场景遇到什么问题，现在怎么凑合"——说不出来就还在探索，别进 ①。

细节见 [`template/README.md`](./template/README.md)。

## 这套流程的一句话

**每个阶段只回答一个 why，答不上来就不许进下一阶段。**

不写"系统是什么"，只写"为什么这么定，以及怎么判断它成立"。所以每个产物都有一个批准方式（人或记录），和一条能跑的验证方法。

## 四个设计上的取舍

1. **why 就近附着，不集中。** 集中的 why 会腐烂，附着的 why 会随产物一起被改。代价是需要索引——目前只有 `work/current.md` 这个游标，没有真正的索引层。
2. **签字按可逆性分级。** 全签会让每个签字变轻，最后变成盖章——而盖章比不签更糟，它留下"已确认"的假证据。
3. **分层，不串链。** 项目层（周–月）、交付层（天）、会话层（小时）是嵌起来的。串成一条流水线的结果不是更严谨，是每一步都有人做、但没人为"它现在还好不好"负责。
4. **内外环门禁不对称。** 内环不过挡合并，外环不过只挡准出。共用一条门禁，人会为合并去关掉贵的那一环。

这四条连同其他决策都记在 [`docs/adr/`](./docs/adr/)。

## 已知缺口

见 [`template/flow/docs/07-gaps.md`](./template/flow/docs/07-gaps.md)。线上反馈的入口已经有了（[`06-runtime.md`](./template/flow/docs/06-runtime.md)），但**巡检本身还是手动的**——谁去跑、证据怎么自动抓，都还没定。

健康度暂时只是个概念，没进流程：见 [`docs/notes/health-model-concept.md`](./docs/notes/health-model-concept.md)。

## 参考

- [`Matt-Skills-工程工作流.md`](./Matt-Skills-工程工作流.md)：mattpocock/skills 的流程梳理
- [`AGENTS.md`](./AGENTS.md)：Agent 技能的读法
