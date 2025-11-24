# SaveAllXML method

Saves multiple ArrData objects as a XML file in PersistXML format. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||||&check;|

Parameters

|Name|Type|Description|
|---|---|---|
|FileName|Variant|Name/path of the file/object to be created from this data.|
|AllArr|Array|Array of the ArrData objects to be saved.|

Multiple ArrData objects can be saved in XML format in a single file. The PersistXML format used is that native to ADODB, but is different from the XML format used by Excel XML procedures. FileName can be a file name (including path) or can be a MSXML2.DOMDocument.6.0 object. Do not save more than once to the same destination (if a file and you need to save again, delete the previous file first).

The individual ArrData objects must first be named using their [ThisObjName](04-ThisObjName#thisobjname-property)
property so they can be extracted individually.

Only the data is saved.

RsetData must also be present.

