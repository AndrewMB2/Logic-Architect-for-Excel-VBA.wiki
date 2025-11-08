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
|CursorType|adCursorType enumeration (optional)|Cursor type - the default is adOpenStatic which is sufficient for most purposes. For more information see [this Microsoft web page](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/cursortype-property-ado). Dynamic cursor is not supported as the record count is not set.|
|LockType|adLockType enumeration (optional)|Lock type - the default is adLockOptimistic which is sufficient for most purposes. For more information see [this Microsoft web page](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/locktype-property-ado).|
|CacheSize|Variant (optional)|Cache size. Can normally be ignored. For more information see [this Microsoft web page](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/cachesize-property-ado).|
|Silent|Boolean (optional)|If True, any error message is output in the VBA immediate pane rather than to the user.|

The RsetData object must have first been connected to a database.

If the method fails, the error number is stored in the RsetData object's ErrNumber property.

