---
name: tableau-prep-flow-edit
description: 读取、修改、生成 Tableau Prep 流程文件（.tfl）的基线 Skill。提供节点 JSON 模板速查、表达式写法、CLI 校验闭环。触发词：Tableau Prep 流程、Prep 流程文件、.tfl、tableau-prep-cli、Prep 节点写法、Prep 计算字段、AddColumn、Container、SuperJoin、LOD 双花括号、ROW_NUMBER、Prep 流程生成、Prep 流程修改、用 AI 改 Prep、Prep CLI 校验、Flow Document has no errors。
agent_created: true
---

# Tableau Prep 流程文件编辑基线

> **一句话**：改 `.tfl` 不要从零猜节点写法，先从 `references/` 抄模板；改完必须用 `tableau-prep-cli -t` 跑一遍，`Flow Document has no errors` 才算过。

Tableau 官方没有公开 .tfl 内部 JSON 结构，本 Skill 提供经过验证的节点写法和校验方法。

## 何时使用

读取、修改、生成 Tableau Prep 流程文件：加节点、改计算字段、调联接、改表达式、新建流程骨架、用 CLI 校验流程。

## 0. 金科玉律（每次动手前默念）

1. **不要从零猜节点写法**：`.tfl` 是 zip 包着 JSON，核心是 `flow`。节点类型的写法带版本前缀，同一功能不同版本名字不同（`.v1.LoadCsv` 与 `.v2022_4_1.LoadCsv`）。先查 `references/node-templates.md` 有没有现成模板，照抄再改。
2. **LOD 和分析函数用双花括号**：`{{FIXED [字段] : MAX([值])}}`、`{{PARTITION [字段] : {ORDERBY [时间] : ROW_NUMBER()}}}`。写成单层 `{FIXED ...}` 时 CLI 能过、Prep 界面打开会报 `is a parameter name`。
3. **FIXED 右侧只接受聚合函数**：`IFNULL(MIN(...), MAX(...))` 整个塞进 LOD 不合法。要拆成两个 LOD 字段，再用普通计算字段做逻辑。
4. **联接的 namespace 写在 `nextNamespace`**：两个上游节点的 `nextNodes` 都指向 join，`namespace` 统一是 `Default`，`nextNamespace` 一个填 `Left`、一个填 `Right`。写反报"步骤缺少与一个或多个输入的连接"。
5. **多个计算字段放进 Container**：平铺的 `.v1.AddColumn` 在界面上是多个独立清理步骤，"更改"面板是空的。收进 `.v1.Container` 后界面才显示为一个清理步骤、列出所有字段。
6. **改完必须跑 CLI 校验**：`tableau-prep-cli -t <文件.tfl>`。它先加载、再校验、后执行。看到 `Flow Document has no errors` 才算结构对。CLI 的报错是迭代依据，不要凭感觉改。
7. **CLI 只执行，不创建**：官方命令行只有运行、刷新、打开，没有生成或修改流程的命令。写流程靠 AI 读写 JSON，CLI 负责验。
8. **起步先要一份样本**：完全没有样本时，先在 Prep 界面里配好数据源、存一份 .tfl，照着改。
9. **脚本节点要配 TabPy**：带脚本节点的流程在 CLI 里跑会报"需要 Tableau Python 服务器配置"，本机没配 TabPy 就校验不了。凭据 JSON 里要加 `extensions` 块。

## 1. 工作流

1. 读现有 .tfl：用 zip 解出 `flow`，看 `nodes` 和 `nextNodes` 的连接关系
2. 查 `references/node-templates.md` 找要加的节点模板
3. 按模板写节点，ID 用新的 UUID，`nextNodes` 接好
4. 改完 zip 回 .tfl（保持 `flow` / `displaySettings` / `maestroMetadata` / `flowGraphThumbnail.svg` 四件齐全）
5. 跑 CLI 校验，按报错迭代
6. 校验通过后，若用户要在 Prep 界面打开，提醒节点布局可能需要手动摆

## 2. .tfl 文件结构

```
flow                   流程 JSON（核心）
displaySettings        节点画布位置
maestroMetadata        元数据与版本
flowGraphThumbnail.svg 缩略图
```

`flow` 顶层：`parameters`、`initialNodes`、`nodes`、`connections`、`dataConnections` 等。节点之间靠 `nextNodes` 连成图。

## 3. 参考文件

- `references/node-templates.md` — 33 种常用节点的完整 JSON 模板
- `references/patterns.md` — 表达式写法、版本差异表、Container 与 Join 的结构规律、CLI 报错对照
