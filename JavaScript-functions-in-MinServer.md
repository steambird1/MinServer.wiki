# JavaScript functions
When sending `text/html` (`.html` or `.htm` usually), MinServer will add JavaScript script in `<head>` or `<body>` automaticly (If there is).
There are 2 components of JavaScript script in it:
## HTTP Information
The template of HTTP information is in `mspara.js`. It includes:
```javascript
pageinfo // An object includes POST information
with (pageinfo) {

operate // HTTP operate e.g. "GET", "POST"
http_version // HTTP version e.g. "HTTP/1.1"

// As "MinServer Key-Value Object":
head_args // Parameters in request head
url_args // Parameters in URL
post_args // Parameters in POST data (requires 'enctype=multipart/form-data' in HTML form tag)

ip_address // Current client IP address

}
```
## Libraries and utilities
The libraries and utilities are in `mslib.js`. It includes these classes and functions:
```javascript
toJSDictionary(obj)  // Transfer 'MinServer Key-Value Object' to JavaScript dictionary (Array) object

var m = new mslib(); // MinServer basic functions, use as instances
with (m) {

var a = auth(uid, passwd); // authorize with given UID and password, returns msuser object
with (a) {

var b = openfile(filename, operate); // Open file like fopen(). returns msfile object
with (b) {

read(); // Like gets()
write(); // Like puts() but without automaticly '\n'
eof(); // Like feof()
close(); // Like fclose()

}

chown(filename, chto); // Change the owner of specified file to another one.
chperm(filename, chto, perm); // Give somebody some permission. You have to be owner.
// Permissions are: 4-Read, 2-Write, 1-Append.
modify(new_pass); // Change password
logout(); // Logout

}

register(passwd, [uid]); // register. an UID will be returned if not given.
request(operator, path, content); // Directly create request
status(); // Get XHObject state
call(dll, [parameter], [method], [content]); // Call DLL with specified data
file_query(token); // Get the file name of token
user_query(token); // Get the user name of token

}
```
### Exceptions
There is a exception class `msexception`.
It contains error ID (`errid`) and description (`message`).