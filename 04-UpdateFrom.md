# UpdateFrom method

Updates a RsetData object from another Xdata object. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|&check;||

Parameters

|Name|Type|Description|
|---|---|---|
|Xd|Xdata|The Xdata object from which the data will be updated.|
|KeySet|Value, array of ParamArray|Keys for the database table. If there is a single autonumber key (which must be the first field in the recordset) enter 0.|

UpdateFrom updates a RsetData object from another Xdata object. Changed records are updated, removed records are deleted, new records are added and unchanged records remain unchanged.

The Xd object being used should contain the same fields as the RsetData object being updated, and the two datasets should be comparable - attempting to update the result of a different query would produce incorrect results.

UpdateFrom can be used in a multiuser environment, though:

- The recordset should not be requeried before updating, doing so would result in the loss of any updates done by other users.
- If the cursor is static, then any updates to records by other users since the original query was run will not be affected.
