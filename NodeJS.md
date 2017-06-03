# NodeJS
* Javascript running on machine instead of browser
* environment to run utilities like grunt, gulp etc
* web server - expressjs, koa
* there is no window or document object as it running as a separate process not inside any browser enviornment


## Super basic stuff using nodes
### How module works
* It is related to loading one file in to another
* module1.js, module2.js
```
//module1.js
var b = 2;
module.exports = function(name) {
  console.log(name);
}

//module2.js
var m2 = require('./module2');
m2()
```
* if module1 doesn't export anything, and module2 is trying to import it, it will return and empty object, it means module.exports is simply an object.
* module.exports can also be written as exports only (shortend)
```
//module1.js
var b = 2;
module.exports.b = b;

//module2.js
var m2 = require('./module2');
console.log(m2); //return object {b: 2}
```
### npm module
* npm install module_name


### make a basic server
* http server
```
var http = require('http');
var server = http.createServer(request, response) {
  console.log("request to server");
  response.write('Hello world');
  response.end();
}

server.listen(3000);
```
