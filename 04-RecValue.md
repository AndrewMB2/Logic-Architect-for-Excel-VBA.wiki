# RecValue property

Returns or sets an individual value in a record.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|&check;||

Parameters

|Name|Type|Description|
|---|---|---|
|Field|Variant|Name or number of the field where the value is to be set or returned.|

When setting values in a TableData object, if the source value is of type VbString, and the first character is = or ' or the value is a number or a date, a ' character is placed in front of the value. This ensures that the result is text and the value returned will be the same as the value set.

RecValue is the default property of an Arrdata or RsetData object, so for example it is possible to return a value by writing:

    FieldValue = Ad1(FieldName)

Record level procedures are used to process records individually in all Xdata objects. In the case of TableData, these record level procedures are buffered (100 worksheet rows at a time) which makes for very efficient sequential processing. However for random processing of datasets larger than 100 rows, this will be inefficient and it is better to use the [Buffer](04-Buffer#buffer-property), [Value](04-Value#value-property) or [Text](04-Text#text-property) properties.