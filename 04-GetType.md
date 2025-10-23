# GetType property

Returns the data type of a field.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|&check;||

Parameters

|Name|Type|Description|
|---|---|---|
|Index|Variant|Name or number of the required field|

ArrData returns the data type of the field identified by Index as a VbVarType constant. RsetData returns the closest VbVarType equivalent to the ADODB data type. As data on worksheets is not typed, TableData returns -1.

