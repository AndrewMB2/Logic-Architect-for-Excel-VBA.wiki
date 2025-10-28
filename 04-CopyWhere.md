# CopyWhere method

Copies data from another Xd object where defined criteria are true. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
||&check;||||

Parameters

|Name|Type|Description|
|---|---|---|
|Xd|Xdata object|Object from which data should be copied|
|Criteria|Variant|Array of criteria or name of user defined function.|
|Fields|Value, array or ParamArray|Fields to be copied.|

CopyWhere copies data from Xd and appends the data to whatever may already be in the calling Xdata object, where the criteria conditions are satisfied. Fields is the list of fields to be copied. If no list of fields is supplied then all fields are copied which are present on both Xdata objects. If Fields is * then all fields from Xd are copied and must be present on the calling Xdata object.