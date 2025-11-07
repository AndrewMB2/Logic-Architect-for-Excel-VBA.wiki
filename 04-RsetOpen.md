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
|CursorType|adCursorType enumeration|Cursor type - the default is adOpenStatic which is sufficient for most purposes. For more information see [this Microsoft web page](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/cursortype-property-ado).|

The RsetData object must have first been connected to a database.