# Tableau Prep 节点 JSON 模板

常用节点的完整 JSON 写法。所有 `id` 已替换为 `<UUID>`，`nextNodes` 已清空（实际使用时接下游节点）。

用法：找到要加的节点类型，整段复制到 `flow.nodes` 里，换 UUID、填字段、接 nextNodes。


===== .v1.AddColumn =====
{
 "nodeType": ".v1.AddColumn",
 "columnName": "<字段名>",
 "expression": "1",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null
}

===== .v1.Aggregate =====
{
 "nodeType": ".v1.Aggregate",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "groupByFields": [
  {
   "columnName": "<字段1>",
   "function": "GroupBy",
   "newColumnName": null,
   "specialFieldType": null
  }
 ],
 "aggregateFields": [
  {
   "columnName": "<字段2>",
   "function": "MAX",
   "newColumnName": null,
   "specialFieldType": null
  }
 ]
}

===== .v1.Container =====
{
 "nodeType": ".v1.Container",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "container",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "loomContainer": {
  "parameters": {
   "parameters": {}
  },
  "initialNodes": [
   "<UUID>"
  ],
  "nodes": {
   "<UUID>": {
    "nodeType": ".v1.AddColumn",
    "columnName": "<字段名>",
    "expression": "1",
    "name": "Add <字段名>",
    "id": "<UUID>",
    "baseType": "transform",
    "nextNodes": [],
    "serialize": false,
    "description": null
   }
  },
  "connections": {},
  "connectionIds": [],
  "nodeProperties": {},
  "extensibility": null
 },
 "namespacesToInput": {
  "Default": {
   "nodeId": "<UUID>",
   "namespace": "Default"
  }
 },
 "namespacesToOutput": {
  "Default": {
   "nodeId": "<UUID>",
   "namespace": "Default"
  }
 },
 "providedParameters": null
}

===== .v1.LoadCsv =====
{
 "nodeType": ".v1.LoadCsv",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "input",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "connectionId": "<UUID>",
 "connectionAttributes": {},
 "fields": [
  {
   "name": "candidate_id",
   "type": "integer",
   "collation": null,
   "caption": null,
   "ordinal": null
  },
  {
   "name": "position_id",
   "type": "integer",
   "collation": null,
   "caption": null,
   "ordinal": null
  },
  {
   "name": "status",
   "type": "string",
   "collation": "LEN_RUS",
   "caption": null,
   "ordinal": null
  },
  {
   "name": "ts",
   "type": "datetime",
   "collation": null,
   "caption": null,
   "ordinal": null
  },
  {
   "name": "filename",
   "type": "string",
   "collation": "LEN_RUS",
   "caption": null,
   "ordinal": null
  }
 ],
 "actions": [],
 "debugModeRowLimit": null,
 "originalDataTypes": {},
 "randomSampling": null,
 "updateTimestamp": null,
 "restrictedFields": {},
 "userRenamedFields": {},
 "selectedFields": null,
 "filters": [],
 "separator": ",",
 "locale": "en_US",
 "charSet": "UTF-8",
 "containsHeaders": true,
 "textQualifier": "A"
}

===== .v1.LoadExcel =====
{
 "nodeType": ".v1.LoadExcel",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "input",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "connectionId": "<UUID>",
 "connectionAttributes": {},
 "fields": [
  {"name": "<字段1>", "type": "string", "collation": "LZH_RCN_S2", "caption": "", "ordinal": 0},
  {"name": "<字段2>", "type": "date", "collation": "LZH_RCN_S2", "caption": "", "ordinal": 1}
 ],
 "actions": [
  {
   "nodeType": ".v1.ChangeColumnType",
   "fields": {"<字段2>": {"type": "date", "calc": null}},
   "name": "将 <字段2> 更改为 日期 1",
   "id": "<UUID>",
   "baseType": "transform",
   "nextNodes": [],
   "serialize": false,
   "description": null
  }
 ]
}

===== .v1.RemoveColumns =====
{
 "nodeType": ".v1.RemoveColumns",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "columnNames": [
  "<字段2>"
 ]
}

===== .v1.RenameColumn =====
{
 "nodeType": ".v1.RenameColumn",
 "columnName": "<字段3>",
 "rename": "时间",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null
}

===== .v1.RichRangeFilter =====
{
 "nodeType": ".v1.RichRangeFilter",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "richRangeType": 0,
 "columnName": "计算2",
 "fieldId": "<UUID>-计算2",
 "includeNulls": true,
 "appliedMin": "0",
 "appliedMax": "200",
 "minimumValue": "0",
 "maximumValue": "375",
 "dataType": "integer"
}

===== .v1.SimpleJoin =====
{
 "nodeType": ".v1.SimpleJoin",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "conditions": [
  {
   "leftExpression": "[<字段名>]",
   "rightExpression": "[<字段名>]",
   "comparator": "=="
  }
 ],
 "joinType": "inner"
}

===== .v1.ValueFilter =====
{
 "nodeType": ".v1.ValueFilter",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "exclude": true,
 "values": {
  "当日<字段4>": [
   "\"<值>\""
  ]
 }
}

===== .v1.WriteToHyper =====
{
 "nodeType": ".v1.WriteToHyper",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "output",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "hyperOutputFile": "<输出路径>.hyper",
 "tdsOutput": "<输出路径>.tds"
}

===== .v2018_2_3.SuperAggregate =====
{
 "nodeType": ".v2018_2_3.SuperAggregate",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "superNode",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "beforeActionAnnotations": [],
 "afterActionAnnotations": [],
 "actionNode": {
  "nodeType": ".v1.Aggregate",
  "name": "<名称>",
  "id": "<UUID>",
  "baseType": "transform",
  "nextNodes": [],
  "serialize": false,
  "description": null,
  "groupByFields": [
   {
    "columnName": "<字段1>",
    "function": "GroupBy",
    "newColumnName": null,
    "specialFieldType": null
   }
  ],
  "aggregateFields": [
   {
    "columnName": "<字段2>",
    "function": "MAX",
    "newColumnName": null,
    "specialFieldType": null
   }
  ]
 }
}

===== .v2018_2_3.SuperJoin =====
{
 "nodeType": ".v2018_2_3.SuperJoin",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "superNode",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "beforeActionAnnotations": [],
 "afterActionAnnotations": [],
 "actionNode": {
  "nodeType": ".v1.SimpleJoin",
  "name": "<名称>",
  "id": "<UUID>",
  "baseType": "transform",
  "nextNodes": [],
  "serialize": false,
  "description": null,
  "conditions": [
   {
    "leftExpression": "[<字段名>]",
    "rightExpression": "[<字段名>]",
    "comparator": "=="
   }
  ],
  "joinType": "inner"
 }
}

===== .v2018_3_3.QuickCalcColumn =====
{
 "nodeType": ".v2018_3_3.QuickCalcColumn",
 "columnName": "<字段名>",
 "expression": "REGEXP_REPLACE([<字段名>], '[[:alpha:]]', '')",
 "calcExpressionType": "RemoveLetters",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null
}

===== .v2018_3_3.SuperPivot =====
{
 "nodeType": ".v2018_3_3.SuperPivot",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "superNode",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "beforeActionAnnotations": [],
 "afterActionAnnotations": [],
 "actionNode": {
  "nodeType": ".v2018_3_3.Pivot",
  "name": "<名称>",
  "id": "<UUID>",
  "baseType": "transform",
  "nextNodes": [],
  "serialize": false,
  "description": null,
  "defaultAggregation": "MAX",
  "aggregateColumnName": "<转置字段2>",
  "pivotColumnName": "<转置字段1>",
  "pivotGroupingColumns": [],
  "newPivotColumns": [
   {
    "newColumnName": "Application Date"
   },
   {
    "newColumnName": "<新列2>"
   },
   {
    "newColumnName": "<新列3>"
   },
   {
    "newColumnName": "<字段名>"
   }
  ]
 }
}

===== .v2018_3_4.SuperUnpivotExtended =====
{
 "nodeType": ".v2018_3_4.SuperUnpivotExtended",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "superNode",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "beforeActionAnnotations": [],
 "afterActionAnnotations": [],
 "actionNode": {
  "nodeType": ".v2018_3_4.UnpivotExtended",
  "name": "<名称>",
  "id": "<UUID>",
  "baseType": "transform",
  "nextNodes": [],
  "serialize": false,
  "description": null,
  "usesSmartDefaults": true,
  "unpivotGroup": {
   "literalColumn": {
    "literals": [
     "<拆分步骤1>",
     "<拆分步骤3>",
     "<拆分步骤2>",
     "<拆分步骤4>"
    ],
    "literalColumnName": "<转置名称>",
    "names": [
     "<拆分步骤1>",
     "<拆分步骤3>",
     "<拆分步骤2>",
     "<拆分步骤4>"
    ]
   },
   "unpivotColumns": [
    {
     "unpivotColumnName": "<转置字段>",
     "columnInformation": {
      "bindingsType": "manual",
      "manualBindings": [
       "<拆分步骤1>",
       "<拆分步骤3>",
       "<拆分步骤2>",
       "<拆分步骤4>"
      ]
     }
    }
   ]
  }
 }
}

===== .v2019_1_4.Remap =====
{
 "nodeType": ".v2019_1_4.Remap",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "columnName": "<值>",
 "values": {
  "\"1\"": [
   "\"1\"",
   "\"Yes\""
  ],
  "\"0\"": [
   "\"0\"",
   "\"No\""
  ]
 },
 "groupMethodProps": null,
 "fieldId": ""
}

===== .v2020_1_3.MultiRowCalc =====
{
 "nodeType": ".v2020_1_3.MultiRowCalc",
 "columnName": "计算1",
 "expression": "{{PARTITION [School Name]: {ORDERBY [Date] ASC: RANK()}}}",
 "specificRowCalcType": null,
 "fieldId": "<UUID>",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "specificRowCalc": {
  "calcType": "rankCalc",
  "groupByColumns": [
   "School Name"
  ],
  "rankedColumns": [
   {
    "columnName": "Date",
    "sortType": "ASC"
   }
  ]
 }
}

===== .v2022_4_1.LoadCsv =====
{
 "nodeType": ".v2022_4_1.LoadCsv",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "input",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "connectionId": "<UUID>",
 "connectionAttributes": {},
 "fields": [
  {
   "name": "Provider",
   "type": "string",
   "collation": "LEN_RUS",
   "caption": null,
   "ordinal": null,
   "isGenerated": false
  },
  {
   "name": "Interest",
   "type": "real",
   "collation": null,
   "caption": null,
   "ordinal": null,
   "isGenerated": false
  },
  {
   "name": "Max Monthly Deposit",
   "type": "string",
   "collation": "LEN_RUS",
   "caption": null,
   "ordinal": null,
   "isGenerated": false
  },
  {
   "name": "Has Additional Conditions",
   "type": "string",
   "collation": "LEN_RUS",
   "caption": null,
   "ordinal": null,
   "isGenerated": false
  }
 ],
 "actions": [
  {
   "nodeType": ".v1.RemoveColumns",
   "name": null,
   "id": "RemoveSourceRowNumberNodeTransform",
   "baseType": "transform",
   "nextNodes": [],
   "serialize": false,
   "description": null,
   "columnNames": [
    "Source Row Number"
   ]
  }
 ],
 "debugModeRowLimit": 393216,
 "originalDataTypes": {},
 "randomSampling": null,
 "updateTimestamp": null,
 "restrictedFields": {},
 "userRenamedFields": {},
 "selectedFields": null,
 "samplingType": null,
 "groupByFields": null,
 "filters": [],
 "separator": ",",
 "locale": "en_US",
 "charSet": "UTF-8",
 "containsHeaders": true,
 "textQualifier": "A"
}

===== .v1.ChangeColumnType =====
{
 "nodeType": ".v1.ChangeColumnType",
 "fields": {
  "<字段名>": {
   "type": "integer",
   "calc": null
  }
 },
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null
}
===== .v1.MergeColumns =====
{
 "nodeType": ".v1.MergeColumns",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "mergedColumnName": "<字段1>",
 "mergeColumnsList": [
  "<字段1>",
  "<字段2>",
  "<字段3>"
 ]
}
===== .v2018_2_3.SuperUnion =====
{
 "nodeType": ".v2018_2_3.SuperUnion",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "superNode",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "beforeActionAnnotations": [],
 "afterActionAnnotations": [],
 "actionNode": {
  "nodeType": ".v1.SimpleUnion",
  "name": "<名称>",
  "id": "<UUID>",
  "baseType": "transform",
  "nextNodes": [],
  "serialize": false,
  "description": null,
  "namespaceFieldMappings": [
   {
    "namespaceName": "<Namespace>",
    "fieldMappings": {}
   },
   {
    "namespaceName": "<Namespace>",
    "fieldMappings": {}
   }
  ]
 }
}
===== .v2018_3_3.Pivot =====
{
 "nodeType": ".v2018_3_3.Pivot",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "defaultAggregation": "MAX",
 "aggregateColumnName": "<转置值字段2>",
 "pivotColumnName": "<转置值字段1>",
 "pivotGroupingColumns": [],
 "newPivotColumns": [
  {
   "newColumnName": "<新列1>"
  },
  {
   "newColumnName": "<新列2>"
  },
  {
   "newColumnName": "<新列3>"
  },
  {
   "newColumnName": "<新列4>"
  }
 ]
}
===== .v2018_3_4.UnpivotExtended =====
{
 "nodeType": ".v2018_3_4.UnpivotExtended",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "usesSmartDefaults": true,
 "unpivotGroup": {
  "literalColumn": {
   "literals": [
    "<列名>",
    "<列名>",
    "<列名>",
    "<列名> - 拆分 1"
   ],
   "literalColumnName": "<转置名称字段>",
   "names": [
    "<列名>",
    "<列名>",
    "<列名>",
    "<列名> - 拆分 1"
   ]
  },
  "unpivotColumns": [
   {
    "unpivotColumnName": "<转置值字段>",
    "columnInformation": {
     "bindingsType": "manual",
     "manualBindings": [
      "<列名>",
      "<列名>",
      "<列名>",
      "<列名> - 拆分 1"
     ]
    }
   }
  ]
 }
}
===== .v2019_2_3.DuplicateColumn =====
{
 "nodeType": ".v2019_2_3.DuplicateColumn",
 "columnName": "<字段1>",
 "expression": "[<字段>]",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null
}
===== .v2022_4_1.LoadExcel =====
{
 "nodeType": ".v2022_4_1.LoadExcel",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "input",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "connectionId": "<UUID>",
 "connectionAttributes": {},
 "fields": [
  {
   "name": "<字段1>",
   "type": "integer",
   "collation": null,
   "caption": "",
   "ordinal": 0,
   "isGenerated": false
  },
  {
   "name": "<字段2>",
   "type": "integer",
   "collation": null,
   "caption": "",
   "ordinal": 1,
   "isGenerated": false
  },
  {
   "name": "<字段3>",
   "type": "datetime",
   "collation": null,
   "caption": "",
   "ordinal": 2,
   "isGenerated": false
  },
  {
   "name": "<字段4>",
   "type": "datetime",
   "collation": null,
   "caption": "",
   "ordinal": 3,
   "isGenerated": false
  }
 ],
 "actions": [
  {
   "nodeType": ".v1.RemoveColumns",
   "name": null,
   "id": "<UUID>",
   "baseType": "transform",
   "nextNodes": [],
   "serialize": false,
   "description": null,
   "columnNames": [
    "Source Row Number"
   ]
  }
 ],
 "debugModeRowLimit": 393216,
 "originalDataTypes": {},
 "randomSampling": null,
 "updateTimestamp": 1700976297874,
 "restrictedFields": {},
 "userRenamedFields": {},
 "selectedFields": null,
 "samplingType": null,
 "groupByFields": null,
 "filters": [],
 "relation": {
  "type": "table",
  "table": "<表名>"
 }
}

===== .v2021_1_4.QuickDateNameCalcColumn =====
{
 "nodeType": ".v2021_1_4.QuickDateNameCalcColumn",
 "columnName": "<字段>",
 "expression": "DATENAME('weekday', [<字段>])",
 "calcExpressionType": "DateNameWeekDay",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null
}

===== .v2023_3_1.MultiRowCalc =====
{
 "nodeType": ".v2023_3_1.MultiRowCalc",
 "columnName": "<计算字段>",
 "expression": "{{ ORDERBY [<排序字段>] ASC: RUNNING_SUM([<计算字段>]) }}",
 "fieldId": "<UUID>",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "specificRowCalc": {
  "calcType": "runningCalc",
  "groupByColumns": [],
  "orderByColumns": [
   {
    "columnName": "<排序字段>",
    "sortType": "ASC"
   }
  ],
  "computeUsingColumnName": "<计算字段>",
  "aggregationType": "SUM"
 }
}

===== .v1.WriteToCsv =====
{
 "nodeType": ".v1.WriteToCsv",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "output",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "csvOutputFile": "<输出路径>.csv"
}

===== .v2021_3_1.SuperNewRows =====
{
 "nodeType": ".v2021_3_1.SuperNewRows",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "superNode",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "beforeActionAnnotations": [],
 "afterActionAnnotations": [],
 "actionNode": {
  "nodeType": ".v2021_3_1.NewRows",
  "newRowsGenerator": {
   "generatorType": "newRowsTwoColumnGenerator",
   "newColumnName": "<新列>",
   "startColumn": "<起始列>",
   "endColumn": "<结束列>"
  },
  "step": {
   "stepType": "newRowsDateStep",
   "step": 1,
   "period": "DAY"
  },
  "globalDefaultValue": "ZERO",
  "name": "<名称>",
  "id": "<UUID>",
  "baseType": "transform",
  "nextNodes": [],
  "serialize": false,
  "description": null
 }
}

===== .v2019_3_2.RichDiscreteValueFilter =====
{
 "nodeType": ".v2019_3_2.RichDiscreteValueFilter",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "transform",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "exclude": true,
 "values": {
  "<字段>": [
   "\"<值1>\"",
   "\"<值2>\""
  ]
 },
 "datatype": "string",
 "fieldId": "<UUID>-<字段>",
 "outOfSampleValues": null
}

===== .v2020_3_3.Group =====
{
 "nodeType": ".v2020_3_3.Group",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "container",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "loomContainer": {
  "parameters": {
   "parameters": {}
  },
  "initialNodes": [
   "<UUID>"
  ],
  "nodes": {
   "<UUID>": {
    "nodeType": "<组内节点>",
    "id": "<UUID>",
    "nextNodes": []
   }
  },
  "connections": {},
  "nodeProperties": {},
  "extensibility": null
 }
}

===== .v2019_2_2.SuperExtensibilityNode =====
{
 "nodeType": ".v2019_2_2.SuperExtensibilityNode",
 "name": "<名称>",
 "id": "<UUID>",
 "baseType": "superNode",
 "nextNodes": [],
 "serialize": false,
 "description": null,
 "beforeActionAnnotations": [],
 "afterActionAnnotations": [],
 "actionNode": {
  "nodeType": ".v2019_2_2.ExtensibilityNode",
  "name": "<名称>",
  "id": "<UUID>",
  "baseType": "transform",
  "nextNodes": [],
  "serialize": false,
  "description": null,
  "setupParameters": {
   "scriptFilePath": "<脚本绝对路径>.py"
  },
  "executionParameters": {
   "scriptFunctionName": "run"
  },
  "externalServiceType": "pythonSupport"
 }
}