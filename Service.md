# Service
Trio.Service is designed to be the service layer for a module. Components and Factories within the same service will be able to pick up the signal from each other. Life cycle for a service is exposed as different callbacks to allow better control over how a service should behave in different stages.

# Content
- [extend](#extend-options-)
  - [onReady] (#extend-options-)
  - [onStart] (#extend-options-)
  - [onStop] (#extend-options-)
- API of a Service
  - [start] (#servicestart-options-)
  - [stop] (#servicestop-options-)
  - [implement] (#serviceimplement-instance-)
  - [Signal API] (https://github.com/chikeichan/Trio/wiki/Signal)

# API
All methods are accessed through
```js
Trio.Service.*
```
***
#### extend( options )
Returns a constructor with options extended to its prototype

| Parameter     | Type                | Description                             |
| ------------- | ------------------- | --------------------------------------- |
| options       | Object(key, value)  | See Below                               |

| Options       | Type                 | Description                                                    |
| ------------- | -------------------- | -------------------------------------------------------------- |
| onReady       | Function( options )  | Invoke on instantiation of service, options from instantiation |
| onStart       | Function( options )  | Invoke on start of service, options from service.start         |
| onStop        | Function( options )  | Invoke on termination of service, options from service.stop    |



Sample:
```js
Trio.Module.import({
    'ChatroomComponent': './src/components/chatroom.js',
    'ChatroomFactory': './src/factories/chatroom.js'
}).and.export('ChatroomService', function(modules) {
    var ChatroomComponent = modules.ChatroomComponent;
    var ChatroomFactory   = modules.ChatroomFactory;

    var ChatroomService = Trio.Service.extend({
        onReady: function(opts) {
            this.component = ChatroomComponent.createElement();
            this.factory   = new ChatroomFactory({ chatId: opts.id });
        },
        onStart: function(opts) {
            opts.host.appendChild(this.component);
        },
        onStop: function() {
            this.component.remove();
        }
    });

    return ChatroomService;
});
```
***

#API of a Service
#### service.start( options )
Initiate service

| Parameter     | Type                | Description                                           |
| ------------- | ------------------- | ----------------------------------------------------- |
| options       | Object(key, value)  | Argument to be passed in to onStart callback          |

Sample:
```js
var chatroomContainer = document.body.querySelector('.chatroom-container');
var chatroom = new ChatroomService({ chatId: 'Jacky' });
chatroom.start({ host: chatroomContainer });
```
***
#### service.stop( options )
Terminate service

| Parameter     | Type                | Description                                           |
| ------------- | ------------------- | ----------------------------------------------------- |
| options       | Object(key, value)  | Argument to be passed in to onStop callback          |

Sample:
```js
chatroom.stop();
```
***
#### service.implement( instance )
Connects to an instance's signal, and on any signal, re-emit to all other connected instances

| Parameter     | Type                | Description                                           |
| ------------- | ------------------- | ----------------------------------------------------- |
| instance      | Trio instance       | Any Trio instances that uses Signal                   |

Sample:
```js
var ChatroomService = Trio.Service.extend({
    onReady: function(opts) {
        this.component = ChatroomComponent.createElement();
        this.factory   = new ChatroomFactory({ chatId: opts.id });
        this.implement(this.component);
        this.implement(this.factory);
    }
});
```