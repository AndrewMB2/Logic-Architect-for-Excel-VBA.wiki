# ExpAdjust method

Moves rows to the top of the most recently created exported sheet as necessary for data type recognition. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||&check;|||

The data types of fields on an exported file where the values are blank in the initial rows cannot be interpreted. The ExpAdjust method attempts to move records to the top to overcome this. This adjustment also handles data exceeding 255 characters which needs a different data type from normal text. Obviously this affects record sequence, so when using SQL on the data it is best to include an ORDER BY clause.

