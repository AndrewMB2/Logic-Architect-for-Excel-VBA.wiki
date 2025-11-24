# WriteBuf method

Writes the requested row from the buffer. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|||||

Parameters

|Name|Type|Description|
|---|---|---|
|Row|Long (optional)|Row number to be written. If omitted, writes the last row.|
|Clear|Boolean (optional|If True, clears the buffer after writing.|

When writing values, if the source value is of type VbString, and the first character is = or ' or the value is a number or a date, a ' character is placed in front of the value. This ensures that the result is text and the value returned will be the same as the value set.

Buffer procedures return or change values in a single row, reading or saving one row at a time. They are for use when rows are to be accessed randomly, and will be more efficient than processing each cell individually with [Value](04-Value#value-property), but if rows are to be read or written sequentially then the record level procedures ([RecValue](04-RecValue#recvalue-property) etc.) will be most efficient.

