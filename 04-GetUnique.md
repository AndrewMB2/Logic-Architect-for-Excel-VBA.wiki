# GetUnique method

Gets the unique values in one or more columns (as a zero-based array of strings). 

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|||||

Parameters

|Name|Type|Description|
|---|---|---|
|Field|Variant (optional)|Field name or field number, or array of field names/numbers.|
|FirstRow|Long (optional)|First row to be evaluated - if omitted, uses the first data row.|
|lastRow|Long (optional)|last row to be evaluated - if omitted, uses the last data row.!
|Criteria|Variant (optional)|Criteria formula or range.|
|SortOutput|Boolean (optional)|If True, output will be sorted.|

GetUnique can be used to return the unique values in a single field or the combination of unique values in more than one field. For a single field, the first parameter is the field name or number and the result is a 1-dimensional zero-based array. For multiple fields the first parameter is an array of field names/numbers and the result is a 2-dimenstional zero-based array where the second dimension is the field. If Field is missing, GetUnique returns an array of row numbers of rows which match Criteria (in this case, do not specify that output should be sorted).

Criteria can be specified either as a formula or as an Excel criteria range (with one header row of fields and one data row). In the case of a formula, this should be written as an Excel formula with field names delimited by ` characters (backward quote character) and the method will return rows where the criteria are True.

If nothing matches the criteria, GetUnique returns an empty array (upper bound -1).

