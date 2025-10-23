# HasError property

Sets or returns the error status.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|&check;||

Every Xdata object has a HasError property. When an error occurs, this is set to True, an error message is produced and the procedure exits. When running another procedure, if HasError is True, the procedure exits immediately without doing anything. When running a procedure which gets data from another Xdata object, if that has a HasError value of true, then the first procedure's HasError property is set to true and the procedure exits without doing anything. As a result, it is only necessary to test HasError occasionally after a series of procedures. Normally the user would then exit, though occasionally, if the user believes the situation can be recovered, HasError can be directly reset.

