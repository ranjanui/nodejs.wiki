# NodeJS

#### Link
* [https://blog.risingstack.com/building-an-api-gateway-using-nodejs/](https://blog.risingstack.com/building-an-api-gateway-using-nodejs/)

* Javascript runtime built on Chrome v8 javascript engine
* Javascript is a platform that allows you to run javascript on computer (instead of browser)
* manipulate files, read, delete, update 
* can communicate with databases
* environment to run utilities like grunt, gulp etc
* web server - expressjs, koa
* there is no window or document object as it running as a separate process, not inside any browser environment

## Why node js
* it uses javascript
* very fast (runs on Chrome v8 engine and uses non-blocking code)
* huge ecosystem for open source module (npm)
* great real-time services (chats)

## V8 Engine
* Takes javascript and converts something into that machine understands
* Javascript -> **C++ -> Assembly Language ** (NodeJS/V8)-> Machine Code

## The Global Object
* not window or document -> we do not have browser anymore
* it gives us some methods that comes with out of the box
* Available in all module
* exports
* console
* global
* module
* process
* require
* setImmediate()
* setInterval()
* setTimeout()
* clearImmediate()
* clearInterval()
* clearTimeout()
* __dirname
* __filename


## Installing
### on windows
* download MSI file
* double click and install it

### on mac
* as simple as it is, just download and install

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

## Event Module
* Using EventEmitter constructor
```
var events = require('events');
var myEmitter = new events.EventEmitter();
myEmitter.on('someEvent', function(msg){
  console.log(msg);
})

myEmitter.emit('someEvent', 'This is custom event message');
```
```
var events = require('events');
var utils = require('utils');

var Person = function(name) {
  this.name = name;
}

utils.inherits(Person, events.EventEmitter);

var jhon = new Person('jhon');
var mary = new Person('mary');
var ryu = new Person('ryu');

var people = [jhon, mary, ryu];
people.forEach(function(person) {
  person.on('speak', function(msg) {
    console.log(this.name + " said: "+ msg);
  })
})
jhon.emit('speak', 'i need water');
mary.emit('speak', 'India won the match');
ryu.emit('speak', 'Hello world');
```

## Util Module

