# File operation, User and user groups
File operation and user operation can be called using JavaScript library.
Also, they can be called using DLL or command-line switch.

## User
In MinServer 2 a user has its user ID (as a number) and password (store as MD5).
A user could 
* Have permission to read/write a file; or
* Become the owner of a file, such as
* Create a file.

## File operations
In MinServer 2 files can be
* Directly visited (read) if added it into public table; or
* The user has the permission to read/write this file;
* Created by a user.
There is also a permission table shows who is the owner of the file or who has the permission in

 | Number | Meaning |
 | :----: | :-----: |
 |   4    | Read    |
 |   2    | Write   |
 |   1    | Append  |

(These values will be bitwise-or (C/C++ `&`), e.g. 6 means the user could do both reading and writing.)

Although you can edit it directly just using something
like Windows notepad, you'd better just use the command switch of the MinServer 2 executable file.

## User group
User group can only set by DLL or command-line switch.
User group can get permission like user; An user will also get permission if its user group has the permission to do something.