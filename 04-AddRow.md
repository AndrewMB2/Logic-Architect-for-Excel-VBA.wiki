# AddRow method

Adds a row or rows at the end. Returns the number of the last row, or -1 if an error.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|||||

Parameters

|Name|Type|Description|
|---|---|---|
|NumRows|Long (optional)|Number of rows to be added (if omitted, assumes one row).|

Logically adds a row or rows at the end and returns the number of the last row. Does not physically change the worksheet, except to add table rows if applicable. If there is an error returns -1.

