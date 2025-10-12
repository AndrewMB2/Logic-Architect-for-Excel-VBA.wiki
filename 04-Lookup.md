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

Lookup looks up a set of keys in the index and returns a (0-based 1-dimensional) array containing the record numbers of all the matching records. If there are no matching records, returns an empty array (with a ubound of -1).

TableData and ArrData support indexing to enable records to be easily located. RsetData does not support indexing, though CreateIndex is supported for Xdata objects provided they are of type TableData or ArrData.

