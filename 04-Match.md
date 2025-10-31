# Match method

Matches a field against the same field on another ArrData object. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
||&check;||||

Parameters

|Name|Type|Description|
|---|---|---|
|Ad|ArrData object|The ArrData object to which this object will be matched.|
|MatchMethod|MatchType enumeration|One of MatchMaxLE, MatchEqual or MatchMinGE.|
|MatchField|Variant|Name or number of field to be matched.|
|CopyField|Variant|Name or number of the field to contain the match result.|
|Default|Variant|Default value to be used where there is no match.|
|JoinFields|Value, array or ParamArray|List of fields (if any) to be matched exactly before the match operation starts.|