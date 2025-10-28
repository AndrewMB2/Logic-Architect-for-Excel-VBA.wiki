# Pivot method

Unpivots data into an ArrData object. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
||&check;||||

Parameters

|Name|Type|Description|
|---|---|---|
|Xd|Any Xdata object|Source of the data to unpivot.|
|PivotField|Variant|Name or number of the field to contain values from the field names of Xd.|
|DataField|Variant|Name or number of the field which will contain the data values from these fields.|
|JoinFields|Name, array or ParamArray|Fields to be copied from Xd without being unpivoted.|

