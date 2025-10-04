# Create method.

Creates a TableData, ArrData or RsetData object. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|||

## TableData

Parameters

|Name|Type|Description|
|---|---|---|
|TableStart|Range|The first cell where the header row will be placed.|
|Headers|Value, Array or ParamArray|List of field/column names.|

Creates a new TableData object and places a header row on the worksheet, starting at TableStart. If a table is required, then an empty table with one column should be placed on the worksheet first with it's header at TableStart.

## ArrData and RsetData

Parameters

|Name|Type|Description|
|---|---|---|
|Headers|Value or Array|List of field/column names.|
|RecordTypes|Value, Array or ParamArray of VbVartype constants|List of data types 
