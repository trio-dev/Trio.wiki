# Module
Module is designed for the following purposes:
 1. Enable developer to easily write modularized code
 2. Provide a single point of entry for the application
 3. Simplify build process

# Content
- [import](#import-modules-)
- [export](#export-modulename-exportcallback-)

# API
All methods are accessed through
```js
Trio.Module.*
```

#### import( modules )
Returns a promise which is fulfilled with modules value when all modules are imported.

| Parameter     | Type                | Description                             |
| ------------- | ------------------- | --------------------------------------- |
| modules       | Object(key, value)  | key: module name, value: file path      |


Sample:
```js
Trio.Module.import({
    moduleOne: '../src/js/modules/moduleOne.js',
    moduleTwo: '../src/js/modules/moduleTwo.js'
}).then(function(imported) {
    var moduleOne = imported.moduleOne;
    var moduleTwo = imported.moduleTwo;
});
```

#### export( moduleName, exportCallback )
Cache return value of exportCallback with moduleName as it's key

| Parameter        | Type                | Description                             |
| ---------------- | ------------------- | --------------------------------------- |
| moduleName       | String              | Unique name for module being exported   |
| exportCallback   | Function            | Return the value to be exported         |

Sample:
```js
Trio.Module.export('moduleOne', function() {
    var Car = function(type, speed) {
        this.type = type;
        this.speed = speed;
    };
    
    // This constructor will be the exported value
    return Car;
});
```