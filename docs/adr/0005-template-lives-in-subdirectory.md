# 模板整体收进 `template/`，不与本仓库的领域模型同层

这个仓库要装两样东西，它们同名不同物：**这套流程自己的**领域模型（根目录 `GLOSSARY.md` + `docs/adr/`），和**拷给项目用**的模板（`template/.agents/intent/glossary.md`、`template/.agents/...`，里面全是 `{{占位符}}`）。

铺在同一层会出两种事故：人和 Agent 把模板占位符当成项目知识读；以及某次清理/覆盖时误伤另一边。所以模板整体收进 `template/`，代价只是拷贝命令多一层路径。

## Considered Options

- **模板铺在仓库根目录**：否决。两份 glossary 名字一样、含义不同，是这个仓库最容易踩的坑。
- **拆成两个仓库**：否决。设计记录和模板必须同版本演进，分仓必然版本漂移——而"文档和实现脱钩"正是这套流程要解决的问题本身。

## Consequences

`cp -r template/flow template/.agents your-project/` 是唯一入口；`template/` 里的内容不参与本仓库的领域模型，这一条已写进 `docs/agents/domain.md` 以免 Agent 误读。
