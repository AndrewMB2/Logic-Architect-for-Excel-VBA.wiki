# GetKeys method

Returns the keys of the specified table as an array.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||&check;|||

Parameters

|Name|Type|Description|
|---|---|---|
|TableName|String|Table for which the keys are required.|

This method can be used to retrieve the names of the keys of a table, for use with the [UpdateFrom](04-UpdateFrom#updatefrom-method) method. It makes use of the recordset, any previous contents will be lost and so it may need to be reloaded using [RsetOpen](04-RsetOpen#rsetopen-method). It requires ADODB OpenSchema(adSchemaPrimaryKeys) which may not be supported on all databases - it has been tested on Microsoft Access.

If the method fails, the error number is stored in the RsetData object's [ErrNumber](04-ErrNumber#errnumber-property) property.

