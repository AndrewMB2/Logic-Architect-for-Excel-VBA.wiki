# RsetClose method

Close the recordset if any and optionally any connection

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||&check;|||

Parameters

|Name|Type|Description|
|---|---|---|
|CloseConnection|Boolean (optional)|If True, also closes the connection.|

Unlike most methods, this can be run when [HasError](04-HasError#haserror-property) is True. There is no return value.

