# Introduction
Logic Architect for Excel/VBA is a toolset for manipulating tabular data efficiently in Excel VBA which greatly simplifies project development. It can be used with:
- Data on worksheets, whether organised as a table or not.
- Databases.
- Virtual tables, which store data within VBA.

Although Get and Transform is frequently used to manipulate data, Logic Architect offers a number of benefits in a VBA environment:
- It provides a full object model for use in VBA where parameters are easy to change. The only way to do this with Get and Transform in VBA is by editing the M code.
- Methods can be called individually so can be placed where required in VBA code. With Get and Transform, a query needs to be run in its entirety within VBA.
- In addition to high level procedures (such as left join, unpivot, etc.) access is also provided to individual records and fields.
- All calculation is done with Excel formulae.
- It is frequently faster.

Logic Architect is written as a set of class modules:
- TableData manipulates data on a worksheet.
- RsetData manipulates data in a database using ADODB.
- ArrData manipulates data in virtual tables.

It is written so that:
- These implement a common interface (called Xdata), so many of the frequently used methods are identical between all three and it is possible to write code to manipulate a Xdata object without needing to know what type it is.
- The logic for data on worksheets is identical whether it is stored in tables or not.
- Fields can always be referenced either by name or number.
- Many operations match field names automatically between different objects, allowing code to be written very simply, though additional parameters ccan be provided to override the default behaviour.







