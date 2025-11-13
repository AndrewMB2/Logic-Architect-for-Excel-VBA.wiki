# DefShowMode constant

Allows every step in ArrData to be shown in an IE window.

Applies to

|TableData|ArrData|RsetData|Xdata|XShared|
|:---:|:---:|:---:|:---:|:---:|
|||||&check;|

When developing with ArrData it is useful to see the results of each transformation. If DefShowMode is True, when a transformation is carried out, the results are displayed in an Internet Explorer window, which can be left open. At each step the new results are shown. When processing individual records and fields, the results are shown when a [RecClose](04-RecClose#recclose-method) is used.

This can be used on an existing program by single-stepping the code (Shift/F8). Or it can be used while developing by adding steps and running them. This is a bit like Get and Transform which shows the result of each transformation.

