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
|CursorType|adCursorType enumeration (optional)|Cursor type - the default is adOpenStatic (but see below). For more information see [this Microsoft web page](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/cursortype-property-ado).|
|LockType|adLockType enumeration (optional)|Lock type - the default is adLockOptimistic which is sufficient for most purposes. For more information see [this Microsoft web page](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/locktype-property-ado).|
|CacheSize|Variant (optional)|Cache size. Can normally be ignored. For more information see [this Microsoft web page](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/cachesize-property-ado).|
|Silent|Boolean (optional)|If True, any error message is output in the VBA immediate pane rather than to the user.|

The RsetData object must have first been connected to a database.

The method attempts to apply the cursor type specified (default is a static cursor). But not all cursor types are supported for all cursor locations (cursor location is set by the Connect method). For example if the cursor location is client, it is only possible to create a static cursor, but if the cursor location is server, a static cursor is not supported and a keyset cursor will be created if static is requested. For more information see the Microsoft web page referenced above.

If the method fails, the error number is stored in the RsetData object's ErrNumber property.

