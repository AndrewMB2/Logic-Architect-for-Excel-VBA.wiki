# LeftJoin method

Carries out a left join to another Xdata object. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
||&check;||||

Parameters

|Name|Type|Description|
|---|---|---|
|Xd|Xdata|The Xdata object to which this object will be joined.|
|JoinFields|Value or Array or ParamArray|List of fields common to both objects which will be matched.|
|CopyFields|Value, Array or ParamArray|List of fields to be brought in.|