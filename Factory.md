# Factory
Trio.Factory is designed to act as the 'M' in a traditional-MVC framework. It provide a simple interface to synchronize with Trio.Resource.

Still under current development. Upcoming features:
 1. Schema Enforcement
 2. Ability to sync with a key in Resource.

# Content
- [extend](#extend-options-)
- From an instance
  - [sync] (#factorysync--resourcename-mappingfunction-)
  - [Signal API] (https://github.com/chikeichan/Trio/wiki/Signal)

# API
The following methods are accessed through:
```js
Trio.Factory.*
```
***
#### extend( options )
Return a new Factory constructer by extending options onto Factory prototype.

| Parameter     | Type                | Description                             |
| ------------- | ------------------- | --------------------------------------- |
| options       | Object(key, value)  | See below                               |

| Options Key     | Type                | Description                                                 |
| --------------- | ------------------- | ----------------------------------------------------------- |
| Initialize      | Function            | To be invoked on instantiation                              |
| Any             | Any                 | Any props/methods will be extended to the resource instance |

Sample:
```js
var User = Trio.Factory.extend({
    initialize: function(opts) {
        // opts refer to what's passed in to constructor on instantiation
    }
});
```
***
# API of an instance
#### factory.sync ( resourceName, mappingFunction ) 
Sync factory with resourceName, and connect with resource's signal. The mappingFunction will be invoked with the resource object passed in on first sync, and every time resource is updated. 

| Parameter        | Type                | Description                                                    |
| ---------------- | ------------------- | -------------------------------------------------------------- |
| resourceName     | String              | Unique name for resource                                       |
| mappingFunction  | Function            | Invoked on sync and whenever resource.hasBeenUpdated is called |

Sample:
```js
var User = Trio.Factory.extend({
    initialize: function(opts) {
        this.userId = opts.userId;
        this.sync('Users', function(users) {
            this.attributes = users.get(this.userId);
        });
    }
});

// On instantiation, this will sync with the User resource and get data for 'Jacky'
var user = new User({ userId: 'Jacky' });
```