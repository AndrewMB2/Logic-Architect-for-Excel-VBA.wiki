# Initialise method

Initialises a TableData object.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|||||

Parameters

|Name|Type|Description|
|---|---|---|
|TableRange|Range|The range to be used, the header row, or the first cell of the header row (depending on the ExtendAcross or ExtendDown parameters, see below).|
|AllowNull|Boolean|Allows a range with no data.|
|ExtendAcross|Boolean|Extends TableRange to the right to the last header cell containing data.|
|ExtendDown|Boolean|Extends TableRange down to the last row containing data in any column (if a table, extends to the last row of the table if nothing below the table but does not change size of the table).|
|IgnoreDupHeaders|Boolean|Allows duplicate values in the headers. Only the first occurrence can be referenced by name, subsequent occurrences can be referenced by number, or GetHeader can be used to give the column a unique name.|

