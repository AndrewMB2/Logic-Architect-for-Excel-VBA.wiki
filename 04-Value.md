# Value property

Returns or sets the value of a cell or range of cells.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|||||

Parameters

|Name|Type|Description|
|---|---|---|
|Field|Variant|Name or number of the field (column) containing the cell to be returned or set.|
|Row|Long|Row containing the cell to be returned or set. If omitted, returns or sets in the last row.|
|Columns|Integer (optional)|The number of columns. If omitted, assumes only a single cell.|

Can be used to return or set the value of a single cell or a range containing several cells in the same row. If a 
