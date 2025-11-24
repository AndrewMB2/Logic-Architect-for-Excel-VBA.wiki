# RestoreTypes method

Restores data types after an ungroup operation. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
||&check;||||

Grouping data to any type of array converts the field to a text field. After it has been ungrouped, RestoreTypes will restore all such fields to the data type they were before the [Group](04-Group#group-method) operation.

