# RecDelete method

Deletes the current record. Returns True if successful, otherwise false.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
||:---:|:---:|:---:|:---:|
||&check;|&check;|&check;|&check;||

The Record pointer (RecPos) or current record should not be referenced after a RecDelete operation.

RecDelete is not implemented directly in TableData, but can be accessed through Xdata for compatibility. It ends record processing (RecClose) and then deletes the row. 

Deleting a large number of records with RecDelete in ArrData or TableData (through Xdata) objects will generally not be the most efficient approach. In ArrData, Filter will generally be the most efficient. In TableData, the data can be transferred to an ArrData object, filtered and transferred back.

Record level procedures are used to process records individually in all Xdata objects. In the case of TableData, these record level procedures are buffered (100 worksheet rows at a time) which makes for very efficient sequential processing. However for random processing of datasets larger than 100 rows, this will be inefficient and it is better to use the Buffer, Value or Text properties.

