# GroupData property

Returns the data to be grouped in a Group operation.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
||&check;||||

When using the Group [Group](04-Group#group-method) of ArrData with a user defined function, the GroupData property of the ArrData object contains the data to be grouped as a 1-dimensional 1-based array. For more information on writing user defined functions see [Transforming Data](03.07-Transforming-Data#transforming-data).

When using the [GetColumnData](04-GetColumnData#getcolumndata-method) method of ArrData, the results are placed in Groupdata.

