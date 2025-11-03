# Connx property

ADODB connection.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||&check;|||

To use several RsetData objects on the same database, they can share a connection. Connect the first, then on the others set the Connx property to the Connx property of the one which has been connected.

If connecting to a database not supported by the Connect method then it will be necessary to supply a connection string and connect using this, for example: