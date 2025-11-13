# GetColumnData method

Gets all the data in one field for placement on a worksheet. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
||&check;||||

Parameters

|Name|Type|Description|
|---|---|---|
|Field|Variant|Name or number of field to be used.|

GetColumnData creates an array in [GroupData](04-GroupData#groupdata-property) of all the data in the specified field. The data is returned as a 2-dimensional 1-based array with the data in the first dimension, which is the correct format for it to be placed in a single column on a worksheet. String values are preceded by \', which ensures they are text fields on a worksheet.

