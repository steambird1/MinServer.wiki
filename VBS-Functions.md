# VBS Functions
VBS Function is a new function to take DLL's place after (include) v3.0.
## MS Library
```vbscript
RaiseFatalError msg ' To raise fatal error
GetRandomMath lower upper ' Get random integer
Send data ' Directly send some content
RequireUserToken uid ' Force get user token for a user ID
RequireFileToken fname, operate ' Force get file token for a file and operate
SetHook ' Uses for hooker VBS, set if hook this send
SendHeader version, codeid, info, attrdict, content, autolen ' Send header and content as these requirements
' attrdict, content and autolen can be null
```
## MS Parameters
```vbscript
http_proto ' HTTP Version called, e.g. HTTP/1.1
method ' Method like POST and GET
path ' Path required
content_path ' Where saves sent content

' These are Scripting.Dictionary objects
attr ' Attributes given
utokens ' User token vaild
ftokens ' File token vaild
srvsetting ' Server settings
```
There may be more functions in the future.