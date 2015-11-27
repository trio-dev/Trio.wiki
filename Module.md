# Module
Trio.Module is designed for the following purposes:
 1. Enable developer to easily write modularized code
 2. Provide a single point of entry for the application
 3. Simplify build process

Trio.Module loads modules synchronously, and is smart enough to cache module values so that dependencies that are required for many modules will only be loaded once. HTTP/2 will help make script loading more efficient without the need for concatenation. However, a gulp-trio-concat task will be made available in the future to concat all Trio files into one file using just one point of entry.

# Content
- [import](#import-modules-)
- [export](#export-modulename-exportcallback-)
- [and.export](#andexport-modulename-exportcallback-)

# API
All methods are accessed through
```js
Trio.Module.*
```
***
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
***
#### export( moduleName, exportCallback )
Cache return value of exportCallback with moduleName as it's key

| Parameter        | Type                | Description                             |
| ---------------- | ------------------- | --------------------------------------- |
| moduleName       | String              | Unique name for module being exported   |
| exportCallback   | Function            | Return the value to be exported         |

Sample:
```js
Trio.Module.export('Car', function() {
    var Car = function(type, speed) {
        this.type = type;
        this.speed = speed;
    };
    
    // This constructor will be the exported value
    return Car;
});
```
***
#### and.export( moduleName, exportCallback )
Provide a simple interface to import and export synchronously

| Parameter        | Type                | Description                             |
| ---------------- | ------------------- | --------------------------------------- |
| moduleName       | String              | Unique name for module being exported   |
| exportCallback   | Function            | Return the value to be exported         |

Sample:
```js
Trio.Module.import({
    'Car': '../src/js/modules/car.js'
}).and.export('ParkingLot', function(modules) {
    var Car = modules.Car;

    var ParkingLot = function(numOfCar) {
        this.cars = [];
        for (var i = 0; i < numOfCar; i++) {
            this.cars.push(new Car('Sedan', 65));
        }
    };

    return ParkingLot;
});
```