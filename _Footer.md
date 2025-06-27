All data in Xdata objects is stored in fields and records. It is always possible to reference a field either by name of by number (1-based). There are a number of procedures available to manage the field set. All Xdata objects support:


|Name|Function|
|---|---|
|GetType|Returns the datatype of the field as a VbVarType constant (TableData always returns -1 as data is not typed in Excel sheets).|
|Columns|Returns the number of fields.|
|Column|Returns the number of a field name.|
|GetHeader|Returns the name of a field number. In the case of TableData, it is also possible to set this field, which has the effect of changing the field name as used in subsequent procedures without changing what appears on the worksheet. This is useful for field matching.|
|Exists|Checks if a field exists.|
