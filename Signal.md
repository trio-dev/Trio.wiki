# Signal
Signal is Trio's implementation of an event system. Instead of having multiple instance sharing the same event bus object, Trio puts a small event bus (signal) in all of its instances, and expose a set of API for each signals to connect with each other. When a signal emits an event (pulse), only those signals that are connected to it will react.

# Content
- [on] (#on-pulsetype-callback-)
- [off] (#off-pulsetype-callback-)
- [emit] (#emit-pulsetype-detail-)
- [broadcast] (#broadcast-pulsetype-detail-) 
- [connect] (#connect-connectorid-)
- [disconnect] (#disconnect-connectorid-)

# API
#### on( pulseType, callback )
Add a handler to certain pulse type

| Parameter     | Type                | Description                                       |
| ------------- | ------------------- | ------------------------------------------------- |
| pulseType     | String              | String referencing type of pulse                  |
| callback      | Function (pulse)    | Callback to be invoked when pulse is emitted      |

Sample:
```js
var chatroom = ChatroomComponent.createElement();
chatroom.on('update', function(pulse) {
    this.patch(pulse.detail);
});
```
***
#### off( pulseType, callback )
Remove a handler to certain pulse type

| Parameter     | Type                | Description                                       |
| ------------- | ------------------- | ------------------------------------------------- |
| pulseType     | String              | String referencing type of pulse                  |
| callback      | Function            | Function to be removed                            |

Sample:
```js
var chatroom = ChatroomComponent.createElement();
var _patch   = function(pulse) {
    chatroom.patch(pulse.detail)
};
chatroom.on('update', _patch);
// When off-ing a function, signal does a look up of callbacks by reference.
// Therefore, it is important to pass in the same reference of the function that
// was added.
chatroom.off('update', _patch);
```
***
#### emit( pulseType, detail )
Emit a pulse with any detail to connected signals

| Parameter     | Type                | Description                                              |
| ------------- | ------------------- | -------------------------------------------------------- |
| pulseType     | String              | String referencing type of pulse                         |
| detail       | Any                 | details to be attached to pulse, accessible by callbacks |

Sample:
```js
var chatroomFactory = new chatroomFactory();
chatroomFactory.emit('update', { messages: []});
```
***
#### broadcast( pulseType, detail )
Unlike emit, broadcasting a pulse will trigger callback from all signals

| Parameter     | Type                | Description                                              |
| ------------- | ------------------- | -------------------------------------------------------- |
| pulseType     | String              | String referencing type of pulse                         |
| detail        | Any                 | details to be attached to pulse, accessible by callbacks |

Sample:
```js
var notRelatedFactory = new NotRelatedFactory();
notRelatedFactory.broadcast('update', { messages: []});
```
***
#### connect( connectorId )
Connect to a signal referenced by connectorId

| Parameter     | Type                | Description                                              |
| ------------- | ------------------- | -------------------------------------------------------- |
| connectorId   | String              | ID referencing signal                                    |

Sample:
```js
var chatroomComponent = ChatroomComponent.createElement();
var chatroomFactory   = new chatroomFactory();
chatroomComponent.connect(chatroomFactory.uuid);
```
***
#### disconnect( connectorId )
Disconnect from a signal referenced by connectorId

| Parameter     | Type                | Description                                              |
| ------------- | ------------------- | -------------------------------------------------------- |
| connectorId   | String              | ID referencing signal                                    |

Sample:
```js
var chatroomComponent = ChatroomComponent.createElement();
var chatroomFactory   = new chatroomFactory();
chatroomComponent.disconnect(chatroomFactory.uuid);
```