# ReadBuf method

Reads the requested row into the buffer. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|||||

Parameters

|Name|Type|Description|
|---|---|---|
|Row|Long|Row number to be read.|

Buffer procedures return or change values in a single row, reading or saving one row at a time. They are for use when rows are to be accessed randomly, and will be more efficient than processing each cell individually with [Value](04-Value#value-property), but if rows are to be read or written sequentially then the record level procedures ([RecValue](04-RecValue#recvalue-property) etc.) will be most efficient.

