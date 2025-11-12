# ConnectFrom method

Create a connection from an existing Workbook OLEDB connection. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||&check;|||

Parameters

|Name|Type|Description|
|---|---|---|
|ConnectionName|String|Name of an existing Workbook OLEDB connection.|
|CursorLocation|adCursorLocation enumeration (optional)|Cursor location; if not supplied, the cursor location must be defined in the workbook connection. For more information see [this Microsoft webpage](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/cursorlocation-property-ado).|

Connects the RsetData object to a database using an existing workbook OLEDB connection. Workbook connections can be created using the Excel user interface. It is essential that this is an OLEDB connection - Get and Transform connections are not suitable.

This can be used when connecting to one of the databases not supported by the [Connect](04-Connect#connect-method) method.

If the method fails, the error number is stored in the RsetData object's [ErrNumber](04-ErrNumber#errnumber-property) property.

