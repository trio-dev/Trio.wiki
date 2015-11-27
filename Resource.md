# Resource
Trio.Resource is designed to:
 1. Cache data from backend, and only send request when necessary
 2. Act as a single source of truth for all services

It has a set of Ajax API to expose different life-cycles of an Ajax request, allowing you to intercept requests and responses locally and globally. It also comes with a LruCache for efficient caching of data. Whenever the cache is updated, any connected Trio.Factory will be notified.

# Content
- [register](#register-options-)
- [get](#get-resroucename-)
- From the instance
  - [set](#resourceset-key-data-)
  - [get](#resourceget-key-)
  - [hasBeenUpdated](#resourcehasbeenupdated-)
  - [sendRequest] (#resourcesendrequest-options-callback-)
  - [interceptRequest] (#resourceinterceptrequest-callback-)
  - [interceptResponse] (#resourceinterceptresponse-callback-)
  - [encodeUrlParam] (#resourceencodeurlparam-urlparam-)

# API
The following methods are accessed through:
```js
Trio.Resource.*
```
***
#### register( options )
Register a resource instance using options.name as key

| Parameter     | Type                | Description                             |
| ------------- | ------------------- | --------------------------------------- |
| options       | Object(key, value)  | See below                               |

| Options Key     | Type                | Description                                                |
| --------------- | ------------------- | ---------------------------------------------------------- |
| name (required) | String              | Key used to namespace the resource                         |
| cacheSize       | Number              | Set size of LruCache. Default to 0 (unlimited cache space) |
| Any             | Any                 | Any props/methods will be extended to the resource instance|

Sample:
```js
Trio.Resource.register({
    name: 'Messages',
    cacheSize: 5000
});
```
***
#### get( resourceName )
Return a resource instance

| Parameter     | Type                | Description                             |
| ------------- | ------------------- | --------------------------------------- |
| resourceName  | String              | Resource name registered                |


Sample:
```js
var Messages = Trio.Resource.get('Messages');
```
***
# API of a resource instance
#### resource.set( key, data )
Set data to cache using key.

| Parameter     | Type                | Description                                                  |
| ------------- | ------------------- | ------------------------------------------------------------ |
| key           | String              | Unique ID to identified the data being cache                 |
| data          | Object              | Data to be cache                                             |

Sample:
```js
var Messages = Trio.Resource.get('Messages');
Messages.set('1', 'Hello!');
```
***
#### resource.get( key )
Get data from cache using key.

| Parameter     | Type                | Description                                                  |
| ------------- | ------------------- | ------------------------------------------------------------ |
| key           | String              | Unique ID to identified the data being cache                 |

Sample:
```js
var Messages = Trio.Resource.get('Messages');
Messages.get('1');  // This would return 'Hello!'
```
***
#### resource.hasBeenUpdated( )
Emit an event to notified all connected Trio.Factory that resource has been updated.

Sample:
```js
var Messages = Trio.Resource.get('Messages');
Messages.set('2', 'How are you?');
Messsges.hasBeenUpdated();
```
***
#### resource.sendRequest( options, callback )
Send a network request

| Parameter     | Type                | Description                                                  |
| ------------- | ------------------- | ------------------------------------------------------------ |
| options       | Object              | See below                                                    |
| callback      | Function            | Callback to be invoked when request is done                  |

| Options Key   | Type                | Description                                                  |
| ------------- | ------------------- | ------------------------------------------------------------ |
| type          | String              | GET, POST, PUT, DELETE                                       |
| url           | String              | URL for network request                                      |
| payload       | Object              | Payload for network request                                  |

Sample:
```js
var Messages = Trio.Resource.get('Messages');
Messages.sendRequest({
    type: 'GET',
    url: 'https://api.com/messages'
}, function(data) {
    // data from backend
});
```
***
#### resource.interceptRequest( callback )
Intercept the request object being it is sent

| Parameters    | Type                | Description                                                  |
| ------------- | ------------------- | ------------------------------------------------------------ |
| callback      | Function            | Function to interact with request before it is sent          |

Sample:
```js
Trio.Resource.register({
    name: 'Users',
    interceptRequest: function(request) {
        request.setHeader('CSRF-KEY', '1');
    }
});
```
***
#### resource.interceptResponse( callback )
Intercept the response object before passing to the success callback in sendRequest

| Parameters    | Type                | Description                                                    |
| ------------- | ------------------- | -------------------------------------------------------------- |
| callback      | Function            | Function to interact with response passing it to next callback |

Sample:
```js
Trio.Resource.register({
    name: 'Users',
    interceptRequest: function(request) {
        request.setHeader('CSRF-KEY', '1');
    },
    interceptResponse: function(response) {
        return JSON.parse(response.text);
    }
});
```
***
#### resource.encodeUrlParam( urlParam )
Helper method that returns encoded url strings

| Parameters    | Type                | Description                                                    |
| ------------- | ------------------- | -------------------------------------------------------------- |
| urlParam      | Object              | Payload to be encoded using                                    |

Sample:
```js
Trio.Resource.register({
    name: 'Messages',
    interceptRequest: function(request) {
        request.setHeader('CSRF-KEY', '1');
    },
    interceptResponse: function(response) {
        return JSON.parse(response.text);
    },
    sendMessage: function(message) {
        var url = 'https://api.com/messages?' + this.encodeUrlParam(message);
        this.sendRequest({
            type: 'POST',
            url: url
        }, function(data) {
            this.set(data.id, data);
        }.bind(this));
    }
});

var Messages = Trio.Resource.get('Messages');

Messages.send({
    message: 'I am doing good!',
    recipient: 'Jacky'
));
```



