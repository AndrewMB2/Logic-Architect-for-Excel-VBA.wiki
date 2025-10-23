# Stack property

Returns stacked values from several columns.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|&check;|&check;|

Parameters

|Name|Type|Description|
|---|---|---|
|Row|Long|Row from which the values will be returned.|
|Headers|Value, array or ParamArray|Names or numbers of the fields from which stacked values are to be returned.|

Stack joins the data in the given row for all the fields specified, using /| as a field separator. To ensure this can always be unstacked, if | is already present in the data, it is converted to \|.

