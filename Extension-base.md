## 1. Accessing the API library
In Node.js you can use a package installed with npm as a library in the following way:
### Option 1: Require the entire package
```js
const gnode = require('gnode-api');
```
Access a component in the following way: 
```js
gnode.Extension
gnode.HPacket
```

### Option 2: Specify the required components you need
```js
const { Extension, HPacket } = require('gnode-api');
```
## 2. Create an extensionInfo object
### Option 1: Use the package.json as the extensionInfo
The package.json file was created during the [project initialization](cd C:\Users\jonas\Documents\MyExtension)
```js
const extensionInfo = require('./package.json';
```
### Option 2: Create an object containing 'name', 'description', 'version' and 'author'
```js
const extensionInfo = {
    name: "My Extension",
    description: "My first G-Node extension",
    version: "0.1",
    author: "You"
}
```
## 3. Create an extension instance and run it
```
const ext = new Extension(extensionInfo);
ext.run();
```

## 4. Connecting your extension to G-Earth
At this point your javascript file should look something like this
```js
const { Extension } = require('gnode-api');
const extensionInfo = require('./package.json');

let ext = new Extension(extensionInfo);
ext.run();
```
This current script allows you to connect to G-Earth if you run it with the following command
```
$ node [filename] -p [port]
```
Example:
```
$ node index.js -p 9092
```
<br>
Read the other wiki pages to learn how to intercept packets or create and send packets
