# GetFormula property

Returns or sets the formula associated with a column.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|||||

Parameters

|Name|Type|Description|
|---|---|---|
|Field|Variant|Field/column for which the formula is to be returned or set.|

The formula is that associated with the first row. If an array formula, it will be returned surrounded by {} characters; and to set an array formula, surround it with {} characters. VBA will not set an array formula if longer than 255 characters, even though such a formula can be created in the Excel user interface.

If setting formulae, once all are set, run [FormulaFill](04-FormulaFill#formulafill-method) to place them on the worksheet.

