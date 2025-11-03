# Connect method

Connects to a database. Returns True if successful, otherwise False.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||&check;|||

Parameters

|Name|Type|Description|
|---|---|---|
|Filename|String|Name/path of the database to connect.|
|ConnType|CnType enumeration|Type of database to connect (see below).|
|IMEX|Integer (optional)|IMEX=1 tells the driver to always read "intermixed" data columns as text, though the connection is then read only.|

Connect connects to one of the supported databases. The type of database is specified in the ConnType parameter and can be one of:

|Value|Database|
|---|---|
|cnExcel12xml|Excel workbook in open XML format|
|cnExcel12|Excel workbook in binary format|
|cnAccess|Microsoft Access|
|cnSQLServer|Microsoft SQL Server|
|cnMySql|MySQL|
|cnDBISAM|DBISAM (Elevate Software)|