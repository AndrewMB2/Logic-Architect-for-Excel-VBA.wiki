# SaveBin method

Saves as a binary file. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
||&check;||||

Parameters

|Name|Type|Description|
|---|---|---|
|FileName|Variant|Name/path of the file to be created from this data.|

Saves an ArrData object as a binary file.

Only the data is saved, the current position and indexes are not saved.

This method only supports ASCII data but not the extended character set.

This method will be faster than saving the object in XML format, but the files produced are not readable except by using the [OpenBin](04-OpenBin#openbin-method) method.

