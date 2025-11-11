# RsetMode compile constant

Indicates if RsetData is included in this project.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||||&check;|

If the RsetData class module is included in the project, the RsetMode compile constant (at the top of XShared) must be True, otherwise False. If this is not done the project will have VBA compile errors.

