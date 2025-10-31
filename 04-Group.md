# Group method

Groups data. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
||&check;||||

Parameters

|Name|Type|Description|
|---|---|---|
|GroupFields|Value or array|The fields to be summarised.|
|GroupFunctions|Value or array|The summarisation functions to be used.|

ArrData provides the functionality to group data. The user specifies which fields are to be grouped (in the GroupFields parameter) and what function is to be applied when grouping the data (in the GroupFunctions parameter). All the fields not specified are treated as key fields, i.e. all records for which all these fields are equal are grouped together. Group functions are:

- Sum totals the values
- Count counts the values
- Average calculates the arithmetic mean
- Max returns the maximum value
- Min returns the minimum value
- First returns the first value
- Last returns the last value
- UniqueList returns a comma-separated list of unique values, with a space after the comma
- NumArray creates an array (values separated by commas enclosed in {} brackets)
- TextArray creates a text array (values delimited by double quote characters separated by commas enclosed in {} brackets)
- ArrArray creates a 2-dimensional array from 1-dimensional arrays (each set of values separated by semicolons enclosed in {} brackets)

More information on arrays can be found in 


). The user can write their own group function if required (see below).

In addition ArrData supports arrays which can be created by grouping. An array is text enclosed in {} brackets, so looks exactly like an Excel array. The group function NumArray lists the items with commas as separators, TextArray also places " (double-quote) characters round each item. It is also possible to create a 2-dimensional array by grouping 1-dimensional arrays - the groups use semi-colon as the separator again exactly as an Excel array. If the field is not a text field, it is converted to a text field in order to store the array.