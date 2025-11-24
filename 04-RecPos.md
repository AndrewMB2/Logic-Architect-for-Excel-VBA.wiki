# RecPos property

Returns or sets the record position when reading or writing data in record mode.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|&check;||

When reading or writing records, RecPos can be used to determine the record position or to change it, so records can be read or written randomly. The first record is position 1.

For RsetData, if there is an error, any update is cancelled.

Record level procedures are used to process records individually in all Xdata objects. In the case of TableData, these record level procedures are buffered (100 worksheet rows at a time) which makes for very efficient sequential processing. However for random processing of datasets larger than 100 rows, this will be inefficient and it is better to use the [Buffer](04-Buffer#buffer-property), [Value](04-Value#value-property) or [Text](04-Text#text-property) properties.

