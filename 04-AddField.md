# AddField method

Adds a field at the end. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
||&check;||||

Parameters

|Name|Type|Description|
|---|---|---|
|Field|String|Name of the new field.|
|RecordType|VbVarType enumeration|Data type of the new field.|
|FieldValue|Variant (optional)|Initial value of the new field.|

AddField add a new field at the end of the existing field list, and optionally sets an initial value in all records.

