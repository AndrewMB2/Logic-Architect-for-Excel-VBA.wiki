# CreateFrom method

Creates a TableData, ArrData or RsetData object from another Xdata object. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|||

Valid combinations

|Source|TableData|ArrData|Rsetdata|
|:---:|:---:|:---:|:---:|
|TableData||&check;|&check;|
|ArrData|&check;|&check;|&check;|
|RsetData|&check;|&check;||

## TableData

Parameters

|Name|Type|Description|
|---|---|---|
|Xd|Xdata|The Xdata object from which the TableData object will be created.|
|TableStart|Range (optional)|The start position on the worksheet where the header row will be placed.|
|VariableWidth|Boolean (optional)|Indicates that the number of fields may vary from one call to the next.|

Creates a TableData object from an ArrData or RsetData object, and populates it with the data. If the TableData object has not already been initialised, TableStart must be supplied and the headers and data will be placed on the worksheet. If a table is required, then an empty table with one column should be placed on the worksheet first with it's header at TableStart.

Alternatively the TableData object may already have been initialised. In this case, any existing data is cleared first. If VariableWidth is false, the columns on Xd must match the corresponding columns starting from the first (subsequent table columns/formulae are retained). If VariableWidth is True, it resizes the data to the width of the new output and clears surplus headings and table columns. This can be used when creating output after a pivot operation when the number of columns is likely to vary.

## ArrData

Parameters

|Name|Type|Description|
|---|---|---|
|Xd|Xdata|The Xdata object from which the TableData object will be created.|

Creates an ArrData object from an Arrdata, Rsetdata or TableData object. If Xd is an ArrData object, a clone is created (not including any index). If Xd is a RsetData object, a new ArrData object is created and the data copied. The data types are those which most closely match those of the recordset. If Xd is a TableData object, the problem is that data on worksheets is not typed. It uses the Range.Value(xlRangeValueMSPersistXML) property to extract the data and data types from the worksheet before creating an ArrData object from these. RsetData must be present to use this. The automatic determination of data types can be unreliable, particularly if there are blank cells, so it can be better to use [Create](04-Create#create-method) and [CopyFrom](04-CopyFrom#copyfrom-method) which allows the user to determine the data types (and is usually faster).

## RsetData

Parameters

|Name|Type|Description|
|---|---|---|
|Xd|Xdata|The Xdata object from which the TableData object will be created.|

Creates a RsetDataobject from an Arrdata or TableData object. If Xd is an ArrData object, a new RsetData object is created and the data copied. The data types are those which most closely match those of the ArrData object. If Xd is a TableData object, the problem is that data on worksheets is not typed. It uses the Range.Value(xlRangeValueMSPersistXML) property to extract the data and data types from the worksheet before creating a recordset from the extracted xml. The automatic determination of data types can be unreliable, particularly if there are blank cells, so it can be better to use [Create](04-Create#create-method) and [CopyFrom](04-CopyFrom#copyfrom-method) which allows the user to determine the data types (and is usually faster).

