# RecEOF property

Returns True if at EOF while reading data in record mode, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;||&check;|||

It is also possible to determine if at EOF by using [RecNext](04-RecNext#recnext-method) to process records sequentially and testing the return value which is False at EOF.

Record level procedures are used to process records individually in all Xdata objects. In the case of TableData, these record level procedures are buffered (100 worksheet rows at a time) which makes for very efficient sequential processing. However for random processing of datasets larger than 100 rows, this will be inefficient and it is better to use the [Buffer](04-Buffer#buffer-property), [Value](04-Value#value-property) or [Text](04-Text#text-property) properties.

