# OpenXML method

Creates a TableData object from a XML file in PersistXML format. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|&check;|&check;|||

## TableData

Parameters

|Name|Type|Description|
|---|---|---|
|Xd|Xdata|The Xdata object from which the TableData object will be created.|
|TableStart|Range (optional)|The start position on the worksheet where the header row will be placed.|
|VariableWidth|Boolean (optional)|Indicates that the number of fields may vary from one call to the next.|

Creates a TableData object from an ArrData or RsetData object, and populates it with the data. If the TableData object has not already been initialised, TableStart must be supplied and the headers and data will be placed on the worksheet. If a table is required, then an empty table with one column should be placed on the worksheet first with it's header at TableStart.

Alternatively the TableData object may already have been initialised. In this case, any existing data is cleared first. If VariableWidth is false, the columns on Xd must match the corresponding columns starting from the first (subsequent table columns/formulae are retained). If VariableWidth is True, it resizes the data to the width of the new output and clears surplus headings and table columns. This can be used when creating output after a pivot operation when the number of columns is likely to vary.

## ArrData

Parameters






All Xdata objects can be saved in XML format. The PersistXML format used is that native to ADODB, but is different from the XML format used by Excel XML procedures. FileName can be a file name (including path) or can be a MSXML2.DOMDocument.6.0 object. Do not save more than once to the same destination (if a file and you need to save again, delete the previous file first).

Only the data is saved, but no indexes, formatting, formulas etc.

For TableData, this method uses the range Value(xlRangeValueMSPersistXML) property, which attempts to deduce the data type of each column, but can give incorrect results where a column contains mixed types or blanks. If this is a problem, copy the data to a RsetData object first where you can set the data types.

For ArrData, RsetData must also be present. Multiple ArrData objects can be saved in a single xml file using SaveAllXML.

