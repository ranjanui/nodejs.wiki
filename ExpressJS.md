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
#### Request Object Properties
|Properties|Description|
|---|---|
|req.app|hold a reference to the instance of the express application that is using the middleware|
|req.baseurl|It specifies the URL path on which a router instance was mounted|
|req.body|It contains key-value pairs of data submitted in the request body. By default, it is undefined, and is populated when you use body-parsing middleware such as body-parser.|
|req.cookies|When we use cookie-parser middleware, this property is an object that contains cookies sent by the request|
|req.fresh|It specifies that the request is "fresh." it is the opposite of req.stale.|
|req.hostname|It contains the hostname from the "host" http header.|
|req.ip|It specifies the remote IP address of the request.|
|req.ips|When the trust proxy setting is true, this property contains an array of IP addresses specified in the ?x-forwarded-for? request header.|
|req.originalurl|This property is much like req.url; however, it retains the original request URL, allowing you to rewrite req.url freely for internal routing purposes.|
|req.params|An object containing properties mapped to the named route ?parameters?. For example, if you have the route /user/:name, then the "name" property is available as req.params.name. This object defaults to {}.|
|req.path|It contains the path part of the request URL.|
|req.protocol|The request protocol string, "http" or "https" when requested with TLS.|
|req.query|An object containing a property for each query string parameter in the route.|
|req.route|The currently-matched route, a string.|
|req.secure|A Boolean that is true if a TLS connection is established.|
|req.signedcoolies|When using cookie-parser middleware, this property contains signed cookies sent by the request, unsigned and ready for use.|
|req.stale|It indicates whether the request is "stale," and is the opposite of req.fresh.|
|req.subdomains|It represents an array of subdomains in the domain name of the request.|
|req.xhr|A Boolean value that is true if the request's "x-requested-with" header field is "xmlhttprequest", indicating that the request was issued by a client library such as jQuery|

#### Request Object Methods
##### req.accepts(types)
* Used to check whether the specified content types are acceptable, based on the request's Accept HTTP header field
```
req.accepts('html');  
//=>?html?  
req.accepts('text/html');  
// => ?text/html?  
```

##### req.get(field)
* This method returns the specified HTTP request header field.
```
req.get('Content-Type');  
// => "text/plain"  
req.get('content-type');  
// => "text/plain"  
req.get('Something');  
// => undefined  
```

##### req.is(type)
* This method returns true if the incoming request's "Content-Type" HTTP header field matches the MIME type specified by the type parameter
```
// With Content-Type: text/html; charset=utf-8  
req.is('html');  
req.is('text/html');  
req.is('text/*');  
// => true  
```

##### req.param(name[, default value])
* This method is used to fetch the value of param name when present.
```
// ?name=sasha  
req.param('name')  
// => "sasha"  
// POST name=sasha  
req.param('name')  
// => "sasha"  
// /user/sasha for /user/:name   
req.param('name')  
// => "sasha"
```

### Response Object
* specifies the HTTP response which is sent by an Express app when it gets an HTTP request
* It sends response back to the client browser.
* It facilitates you to put new cookies value and that will write to the client browser (under cross domain rule).
* Once you res.send() or res.redirect() or res.render(), you cannot do it again, otherwise, there will be uncaught error.

#### Response Object Properties
|Property|Description|
|---|---|
|res.app|It holds a reference to the instance of the express application that is using the middleware.|
|res.headerSent|It is a Boolean property that indicates if the app sent HTTP headers for the response.|
|res.locals|It specifies an object that contains response local variables scoped to the request|

#### Response Object Methods
##### res.append(field [, value])



### Creating and using middleware
```
var app = express()
var logging = function(req, res, next) {
  console.log('Logging');
}
app.get('/', function(req, res) {
  res.send('Hello world');
})
```
* order of middle ware is important, just before get request


## routing
* app.method()