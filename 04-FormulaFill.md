# FormulaFill method.

Fills formulae with those saved during Initialise. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|Rsetdata|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|&check;|||||

Parameters

|Name|Type|Description|
|---|---|---|
|AlwaysFill|AlwaysFillOptions enumeration (optional)|Options are AlwaysFillWithRow, AlwaysFillWithoutRow or DoNotAlwaysFill (default).|

When a TableData object is initialised, any formulae are saved from the first data row if present or from the formula associated with the column if a table. FormulaFill restores saved formulae on all rows of the TableData object. This is needed when the data is not a table, on tables formulae should be propagated automatically. Array formulae must be no more than 255 characters (this is a VBA restriction).

When there is no data, there are three options:

- AlwaysFillWithRow creates one (empty) data row and places the formulae in this row.
- AlwaysFillWithoutRow places the formulae in the row below the headers but does not add a data row to the TableData object. However if a table, this will have the effect of creating a table row.
- DoNotAlwaysFill does nothing.

