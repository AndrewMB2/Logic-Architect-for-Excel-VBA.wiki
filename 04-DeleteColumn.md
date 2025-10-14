### DeleteColumn method.

Deletes a column. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|||||

Parameters

|Name|Type|Description|
|---|---|---|
|Field|Variant|Name or number of the column to be deleted.|
|EntireColumn|Boolean (optional)|Whether to delete an entire column.|

Deletes the column identified by Field. If EntireColumn is True, an entire column is deleted, shifting everything to the right of the new column by one column. If False and not a table, a column is deleted for the number of rows in the TableData object and the cells shifted are just for these rows. If a table, a table column is deleted (which shifts cells for every row in the table). The user must ensure that there is nothing on the right which will prevent the delete (such as a longer table).

