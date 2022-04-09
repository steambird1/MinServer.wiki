# Warning
The content of this page is abandoned after version 3.0.
For these versions, use VBS instead.

----------

# DLL Library functions
## Before starting DLL project
You need a `c_framework.h`. In Visual Studio, you also need to create a "VC++ DLL with export" project, and
export your main function with
* `ServerMain` for DLL called by `caller?module=...`, or
* `AssiocateMain` for DLL called by visiting a file in specified type.
## Standard of entry function
*To be implemented*