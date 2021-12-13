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

}
```
## Libraries and utilities
The libraries and utilities are in `mslib.js`. It includes these classes and functions:
```javascript
toJSDictionary(obj)  // Transfer 'MinServer Key-Value Object' to JavaScript dictionary (Array) object

var m = new mslib(); // MinServer basic functions, use as instances
with (m) {

// To be implemented ...

}
```