# RsetOpen method

Opens a recordset using a SQL statement. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||&check;|||

Parameters

|Name|Type|Description|
|---|---|---|
|SQL|String|SQL SELECT statement to query the database.|
|CursorType|adCursorType enumeration|Cursor type - the default is adOpenStatic which is sufficient for most purposes.

The RsetData object must have first been connected to a database.