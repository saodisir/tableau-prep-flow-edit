# Prep 流程写法规律

## 表达式：双花括号

LOD 与分析函数统一用**外层双花括号**：

```
{{FIXED [FLIGHT_NO], [FLIGHT_DATE] : MAX([AC_REG])}}
{{PARTITION [FLIGHT_NO], [FLIGHT_DATE] : {ORDERBY [TAKEEFFECT_TIME] ASC : ROW_NUMBER()}}}
```

单花括号 `{FIXED ...}` 的后果：CLI 校验能过、能执行，但 Prep 界面打开报 `is a parameter name and must be resolved`。界面走 `unescapeOldParameterSyntax`，把单花括号当旧参数语法。

## 表达式：FIXED 右侧只接受聚合

Prep 的 FIXED LOD 语法是 `{FIXED [字段] : Aggregation([字段])}`，右侧只能是聚合函数。想把逻辑运算塞进去不合法：

```
// 不合法
{{FIXED [字段] : IFNULL(MIN([O机号]), MAX([N机号]))}}
```

正确做法是拆成两步：先算两个 LOD 字段，再用普通计算字段做 IFNULL。

```
O机号 = {{FIXED [字段] : MIN(IF [O_OR_N]='O' THEN [AC_REG] END)}}
N机号 = {{FIXED [字段] : MAX(IF [O_OR_N]='N' THEN [AC_REG] END)}}
链头回退 = IFNULL([O机号], [N机号])
```

## 表计算：RUNNING_SUM 与 ORDERBY

表计算用 `.v2023_3_1.MultiRowCalc`，语法是**单花括号 + ORDERBY**：

```
{{ ORDERBY [<排序字段>] ASC: RUNNING_SUM([<计算字段>]) }}
```

注意它和 LOD 的区别：LOD 是 `{{FIXED ...}}`，表计算是 `{{ ORDERBY ... }}`，里面用单花括号包 ORDERBY 子句。节点里还有 `specificRowCalc` 块声明 `calcType`、排序字段、聚合方式，两处要保持一致。

## 节点类型带版本前缀

同一功能在不同 Prep 版本里节点类型名不同，写流程时不能凭记忆，要查模板。

| 功能 | 早期写法 | 新版本写法 |
|---|---|---|
| 读 CSV | `.v1.LoadCsv` | `.v2022_4_1.LoadCsv` |
| 读 Excel | `.v1.LoadExcel` | `.v2022_4_1.LoadExcel` |
| 聚合 | `.v1.Aggregate` | `.v2018_2_3.SuperAggregate` |
| 联接 | `.v1.SimpleJoin` | `.v2018_2_3.SuperJoin` |
| 透视 | `.v2018_3_3.Pivot` | `.v2018_3_3.SuperPivot` |
| 逆透视 | `.v2018_3_4.UnpivotExtended` | `.v2018_3_4.SuperUnpivotExtended` |
| 映射/分组 | `.v2018_3_3.Remap` | `.v2019_1_4.Remap` |
| 多行计算 | `.v2020_1_3.MultiRowCalc` | `.v2021_4_1.MultiRowCalc` / `.v2023_3_1.MultiRowCalc` |
| 日期计算 | `.v2020_1_4.QuickDateCalcColumn` | `.v2021_1_4.QuickDateNameCalcColumn` |
| 复制列 | — | `.v2019_2_3.DuplicateColumn` |
| 插入空行 | — | `.v2021_3_1.NewRows` / `.v2021_3_1.SuperNewRows` |
| 输入并集 | — | `.v2022_2_1.LoadExcelInputUnion` / `.v2022_2_1.LoadCsvInputUnion` |

`Super*` 类型是外层容器，`actionNode` 里套内层 transform（如 `.v1.SimpleJoin`、`.v1.Aggregate`）。写节点时先看样本里用的是哪个版本，不要凭记忆套。

## Container 结构固定

顶层 key：`nodeType`、`name`、`id`、`baseType`(container)、`nextNodes`、`serialize`、`description`、`loomContainer`、`namespacesToInput`、`namespacesToOutput`、`providedParameters`

`loomContainer` 的 key：`parameters`、`initialNodes`、`nodes`、`connections`、`connectionIds`、`nodeProperties`、`extensibility`

`namespacesToInput` / `namespacesToOutput` 写法：

```
{"Default": {"nodeId": "<内部节点UUID>", "namespace": "Default"}}
```

内部节点在 `loomContainer.nodes` 里按 `nextNodes` 串联，`initialNodes` 指向首个内部节点。

用途：多个计算字段收进一个 Container，界面上才显示为一个清理步骤、"更改"面板列出所有字段。

## Join 的 namespace

`.v2018_2_3.SuperJoin` 有两个上游。两个上游节点的 `nextNodes` 都指向这个 join：

```
// 左表
{"namespace": "Default", "nextNodeId": "<join-id>", "nextNamespace": "Left"}
// 右表
{"namespace": "Default", "nextNodeId": "<join-id>", "nextNamespace": "Right"}
```

`namespace` 统一是 `Default`，区别在 `nextNamespace`。写反或填 `Default` 会报 `NotAllInputsProvidedMsg`（步骤缺少与一个或多个输入的连接）。

`actionNode` 里放联接条件：

```
"conditions": [{"leftExpression": "[字段A]", "rightExpression": "[字段B]", "comparator": "=="}],
"joinType": "inner"
```

## 字段类型

输入节点的 `fields` 里，字段类型取值：`integer`、`real`、`string`、`bool`、`date`、`datetime`。`collation` 字符串字段有值（如 `LEN_RUS`、`binary`），其他为 null。

## 脚本节点

脚本节点是 `.v2019_2_2.SuperExtensibilityNode`，`actionNode` 里放三个关键参数：

- `setupParameters.scriptFilePath` — 脚本绝对路径
- `executionParameters.scriptFunctionName` — 入口函数名，通常是 `run`
- `externalServiceType` — `pythonSupport`（TabPy）或 `rSupport`（Rserve）

脚本要遵循 Prep 规范：`run(df)` 接收上游表，`get_output_schema()` 用 `prep_string()` / `prep_int()` 声明输出结构，两者字段名和顺序必须一致。

**CLI 跑脚本节点的坑**：本机没配 TabPy 时，CLI 报 `PluginUserExceptionMsg`，提示"需要 Tableau Python(TabPy)服务器配置"。想用 CLI 校验带脚本的流程，得先在 Prep 里配好 TabPy 连接，或者临时摘掉脚本节点单独验结构。

凭据 JSON 里要把脚本服务写进 `extensions` 块：

```
{
 "extensions": [
  {"extensionName": "pythonSupport",
   "regular": {"host": "localhost", "port": "9000"},
   "sensitive": {}}
 ]
}
```

## CLI 校验

Windows：

```
"C:\Program Files\Tableau\Tableau Prep Builder <版本>\scripts\tableau-prep-cli.bat" -t <文件.tfl>
```

Mac：

```
"/Applications/Tableau Prep Builder <版本>.app/Contents/scripts/tableau-prep-cli" -t <文件.tfl>
```

输出 `Flow Document has no errors` 才继续。常见报错：

- `NotAllInputsProvidedMsg` → join 的 nextNamespace 写错
- `InvalidLeftConditionColumnMsg` → 联接条件引用的字段在左表不存在
- `UnsupportedGroupByAggregateExpressionMsg` → 聚合字段类型不支持
- `PluginUserExceptionMsg` 需 TabPy → 流程有脚本节点但没配 TabPy

CLI 只执行不创建。官方参数仅有 `-t`(流程文件)、`-c`(凭据)、`-p`(参数)、`-inc`(增量刷新)、`-dsv`、`-d`、`-h`。
