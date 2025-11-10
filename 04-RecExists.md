# RecExists property

Returns True if the current record exists (not deleted).

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||&check;|||

When a record is deleted by another user, with some cursor types it is still possible to navigate to it, but not to access any of the data which gives an error. RecExists checks if the record can be accessed.

