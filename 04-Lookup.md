# Lookup method.

Looks up a set of keys in an index.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;||&check;||

Parameters

|Name|Type|Description|
|---|---|---|
|Values|Value, Array or ParamArray|Set of key values to be looked up.|

Lookup looks up 

TableData and ArrData support indexing to enable records to be easily located. RsetData does not support indexing, though CreateIndex is supported for Xdata objects provided they are of type TableData or ArrData. 