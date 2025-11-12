# Installation
Requires any version of Excel from 2007 onwards.

## Windows

- Download the following class modules: TableData.cls, RsetData.cls, ArrData.cls, XData.cls, XShared.cls.
- Import the required class modules in VBA:
  - Always import XData and XShared.
  - Import whichever you need of TableData, RsetData and ArrData.
- Edit the code at the top of XShared:
  - If you have imported TableData, #Const [TableMode](04-TableMode#tablemode-compile-constant) should be True, otherwise False.
  - If you have imported RsetData, #Const [RsetMode](04-RsetMode#rsetmode-compile-constant) should be True, otherwise False.
  - If you have imported ArrData, #Const [ArrMode](04-ArrMode#arrmode-compile-constant) should be True, otherwise False.
  - If you want to create your own user defined functions, #Const [UserFunctionMode](04-UserFunctionMode#userfunctionmode-compile-constant) should be True, otherwise False.
- Set a reference to Microsoft Scripting Runtime.
- If you want to create your own user defined functions, create a new class module called XUserFunctions to contain them.
- Start using the system.

## Mac

- Download the following class modules: TableData.cls, ArrData.cls, XData.cls, XShared.cls, Dictionary.cls (RsetData is not available on a Mac as ADODB is not supported).
- Import the required class modules in VBA:
  - Always import XData, XShared and Dictionary.
  - Import whichever you need of TableData and ArrData.
- Edit the code at the top of XShared:
  - If you have imported TableData, #Const [TableMode](04-TableMode#tablemode-compile-constant) should be True, otherwise False.
  - If you have imported ArrData, #Const [ArrMode](04-ArrMode#arrmode-compile-constant) should be True, otherwise False.
- Start using the system.

