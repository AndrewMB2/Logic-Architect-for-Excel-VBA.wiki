# Find method

Finds the row containing the first occurrence of a value in a given column.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|||||

Parameters

|Name|Type|Description|
|---|---|---|
|Field|Variant|Field name or field number.|
|Value|Variant|Value to be found.|

Find finds the whole value in cell values in the specified field/column and returns the row number (first row is 1). It returns 0 if not found.

[CountGroup](04-CountGroup#countgroup-method) can be used in conjunction with Find to locate a set of identical values in a column.

