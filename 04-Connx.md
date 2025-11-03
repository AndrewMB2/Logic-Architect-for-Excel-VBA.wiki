# Connx property

ADODB connection.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||&check;|||

If connecting to a database not supported by the Connect method then it will be necessary to supply a connection string and connect using this, for example:

    Set Rd.Connx = CreateObject("ADODB.Connection")
    Connx.Open StrCon

where StrCon is the connection string.

If you have more than one RsetData object, they can share a connection. If you have already opened a connection for Rd1, then want to use a second RsetData object Rd2, you can write:

    Set Rd2.Connx = Rd1.Connx

