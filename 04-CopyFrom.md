# CopyFrom method.

Copies data to a TableData, ArrData or RsetData object from another Xdata object. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|&check;||

Parameters

|Name|Type|Description|
|---|---|---|
|Xd|Xdata|The Xdata object from which the data will be copied.|
|Start|Variant|The first record to be copied.|
|Recs|Variant|The number of records to be copied.|
|Fields|