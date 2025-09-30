# GetType property

Returns the data type of a field.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|&check;||

Parameters

|Name|Description|
|---|---|
|Field|Name or number of the required field|

ArrData returns the data type of the field identified by Field as a VbVarType constant. RsetData returns the closest VbVarType equivalent to the ADODB data type. As data on worksheets is not typed, TableData returns -1.

