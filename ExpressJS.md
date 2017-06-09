# ExpressJS
* web framework for Node.js
* It is a fast, robust and asynchronous in nature
* layer built on the top of the Node.js that helps manage a server and routes

### Features of ExpressJs
* can be used to design single-page, multi-page and hybrid web applications
* allows to setup middlewares to respond to HTTP Requests
* defines a routing table which is used to perform different actions based on HTTP method and URL
* allows to dynamically render HTML Pages based on passing arguments to templates

### Why ExpressJS
* Ultra fast I/O
* Asynchronous and single threaded
* MVC like structure
* Robust API makes routing easy

### Example - How Express look like
```
var express = require('express');  
var app = express();  
app.get('/', function (req, res) {  
  res.send('Welcome to JavaTpoint!');  
});  
var server = app.listen(8000, function () {  
  var host = server.address().address;  
  var port = server.address().port;  
  console.log('Example app listening at http://%s:%s', host, port);  
}); 
```

### Installation
* npm install express --save
* **Other modules that require to work with express** 
  * **body-parser** - node.js middleware for handling JSON, Raw, Text and URL encoded form data.
  * **cookie-parser** - used to parse Cookie header and populate req.cookies with an object keyed by the cookie names.
  * **multer** - node.js middleware for handling multipart/form-data
```
npm install express body-parser cookie-parser multer --save 
```

### Request Object
* Request and Response objects are the parameters of the callback function which is used in Express applications
* The express.js request object represents the HTTP request and has properties for the request query string, parameters, body, HTTP headers, and so on.
```
app.get('/', function (req, res) {  
   // --  
})  
```
#### Request properties
|Properties|Description|
|---|---|
|req.app|hold a reference to the instance of the express application that is using the middleware|