# tableau-prep-flow-edit

一个 WorkBuddy Skill，用来让 AI 读取、修改、生成 Tableau Prep 流程文件（`.tfl`）。

## 为什么需要它

Tableau Prep 的流程文件是一个 zip 包，里面 `flow` 是一份 JSON，节点、连接、字段、表达式都在里面。Tableau 官方没有公开这份 JSON 的结构文档，想让 AI 直接改流程，就得先告诉它节点该怎么写。

这个 Skill 提供两样东西：常用节点的完整 JSON 模板，以及经过验证的写法规则。改完用 `tableau-prep-cli` 跑一遍，Prep 自己会告诉你结构对不对。

## 安装

复制整个目录到 WorkBuddy 的用户级 Skill 目录：

```bash
cp -r tableau-prep-flow-edit ~/.workbuddy/skills/
```

重启 WorkBuddy 后自动加载。触发词包括「Tableau Prep 流程」「.tfl」「Prep 节点写法」「用 AI 改 Prep」等。

## 用法

直接说要做什么，比如：

- 「给这个 Prep 流程加一个计算字段」
- 「把 I2004 和 I2001 关联起来」
- 「用 CLI 校验一下这个 .tfl」

AI 会先查 `references/node-templates.md` 找节点模板，按模板写，再用 CLI 校验。

## 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | 入口，9 条金科玉律、工作流、文件结构 |
| `references/node-templates.md` | 33 种节点的完整 JSON 模板 |
| `references/patterns.md` | 表达式写法、版本差异表、Container/Join 结构、CLI 报错对照 |

## 几个关键点

- LOD 和分析函数用双花括号：`{{FIXED [字段] : MAX([值])}}`。单花括号 CLI 能过但 Prep 界面会报错。
- FIXED 右侧只接受聚合函数，逻辑运算要拆成普通计算字段。
- 多个计算字段收进 Container，界面上才显示为一个清理步骤。
- 改完必须跑 `tableau-prep-cli -t <文件.tfl>`，看到 `Flow Document has no errors` 才算过。
- CLI 只执行不创建，写流程靠 AI 读写 JSON。
- 带脚本节点的流程需要 TabPy，本机没配的话 CLI 校验不了。

## 环境

- Tableau Prep Builder（本篇基于 2026.2 版本验证）
- `tableau-prep-cli` 随 Prep 安装，Mac 路径 `/Applications/Tableau Prep Builder [版本].app/Contents/scripts/tableau-prep-cli`
- 模板来自 2019–2024 年多个真实 Prep 流程，覆盖常见节点类型

## 许可

MIT
