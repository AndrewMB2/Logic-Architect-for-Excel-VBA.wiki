# RecAdd method

Adds a new record when writing data in record mode. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|&check;||

RecAdd should be used to create a new record before setting values in the record with [RecValue](04-RecValue#recvalue-property). If there has already been any processing on the Xdata object, [RecStart](04-RecStart#recstart-method) should be used before a series of RecAdd  calls.

For RsetData, if there is an error, any update is cancelled.

Record level procedures are used to process records individually in all Xdata objects. In the case of TableData, these record level procedures are buffered (100 worksheet rows at a time) which makes for very efficient sequential processing. However for random processing of datasets larger than 100 rows, this will be inefficient and it is better to use the [Buffer](04-Buffer#buffer-property), [Value](04-Value#value-property) or [Text](04-Text#text-property) properties.

