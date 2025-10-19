# WriteBuf method

Reads the requested row into the buffer. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|||||

Parameters

|Name|Type|Description|
|---|---|---|
|Row|Long (optional)|Row number to be written. If omitted, writes the last row.|
|Clear|Boolean (optional|If True, clears the buffer after writing.|

Buffer procedures return or change values in a single row, reading or saving one row at a time. They are for use when rows are to be accessed randomly, and will be more efficient than processing each cell individually with Value, but if rows are to be read or written sequentially then the record level procesures (RecValue etc.) will be most efficient.

