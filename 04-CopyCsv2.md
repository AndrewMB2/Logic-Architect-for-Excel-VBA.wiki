# CopyCsv2 method

Copies data from a csv file. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|&check;||

Parameters

|Name|Type|Description|
|---|---|---|
|FileName|Variant|File name and path from which the data will be copied. Also accepts an array of records.|
|WithHeaders|Boolean|True indicates that the csv file has headers.|
|WithQuotes|Boolean|True indicates that the csv file may include double-quote characters on text fields.|
|SepChar|String|Separator character.|
|Terminator|Variant|Terminator (if any).|
|Fields|Value, array or ParamArray|Fields to be copied.|

CopyCsv2 copies data from a csv file to the end of this ArrData object (also accepts an array of records in FileName).

WithHeaders determines whether header is present.

WithQuotes determines whether to look for text quotes in csv data (double-quote characters are normally placed round data which contains the separator character). If True, the method will remove the double-quote characters and not treat these separator characters as separators. In this case double-quote characters inside the data are normally doubled up so it converts "" to " .


'If Fields = * then all fields are copied and must be present on csv.
'If Fields is specified, skips records at the start of the file till headers are found.
'Stops if Terminator is encountered (changed to CopyCsv2 as incompatible with previous version)
'Terminator can be an array of possible values.
'Removes UTF8 byte order mark at start of file.
