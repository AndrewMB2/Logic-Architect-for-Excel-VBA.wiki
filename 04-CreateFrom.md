# CreateFrom method.

Creates a TableData, ArrData or RsetData object. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|||

## TableData

Parameters

|Name|Type|Description|
|---|---|---|
|Xd|Xdata|The Xdata object from which the TableData object will be created.|
|TableStart|Range (optional)|The start position on the worksheet where the header row will be placed.|
|VariableWidth|Boolean (optional)|Indicates that the number of fields may vary from one call to the next.|

Creates a TableData object from an ArrData or RsetData object, and populates it with the data. If the TableData object has not already been initialised, TableStart must be supplied and the headers and data will be placed on the worksheet.

## ArrData

Parameters

|Name|Type|Description|
|---|---|---|
|Headers|Value or Array|List of field/column names.|
|RecordTypes|Value, Array or ParamArray of VbVartype constants|List of data types.|

There must be the same number of data types as headers.

## RsetData

Parameters

|Name|Type|Description|
|---|---|---|
|Headers|Array|List of field/column names.|
|RecordTypes|Array of VbVartype constants|List of data types.|

Creates a recordset not associated with a database. There must be the same number of data types as headers. Fields use the closest adDataType data type, text fields use adVarWChar which is limited to 255 characters.



