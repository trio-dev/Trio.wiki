# Component
Trio.Component provides a set of API to easily create Web Components. On top of that, it also surfaced a binded patch method from Trio.Renderer to allow easy patching of shadowDOM.

# Content
- [register](#register-options-)
  - API of a Component
    - [setData] (#componentsetdata-data-)
    - [getData] (#componentgetdata-datakey-)
    - [createElement] (#componentcreateelement-data-)
    - [patch] (#componentpatch-data-)
    - [Signal API] (https://github.com/chikeichan/Trio/wiki/Signal)

# API
All methods are accessed through
```js
Trio.Component.*
```
***
#### register( options )
Register and return a Trio Component. Options will be extended to its prototype.

| Parameter     | Type                | Description                                |
| ------------- | ------------------- | ------------------------------------------ |
| options       | Object              | See below                                  |

| Options             | Type                   | Description                                           |
| ------------------- | ---------------------- | ----------------------------------------------------- |
| tagName (required)  | String                 | Name for custom element                               |
| template (required) | Trio.Renderer Template | Template to be rendered inside shadowDOM on create    |
| onChange            | Function( attibute, oldValue, newValue )| Callback when an attribute change    |
| onCreate            | Function               | Callback on creation of web component                 |
| onAttach            | Function               | Callback when web component is attached to DOM        |
| onDetach            | Function               | Callback when web component is detached from DOM      |

Sample:
```js
var style = Trio.Stylizer.create();
    style.select('div.message')
            .css('display', 'block');

var template = Trio.Renderer.createTemplate();
    template.open('style').text(style.toCSS.bind(style)).close()
        .open('div.message')
            .text(function(d) { return d.message; })
        .close();

var MessageComponent = Trio.Component.register({
    tagName: 'message-box',
    template: template
});
```

When render, it will generate:
```html
<message-box>
    <!-- ShadowDOM -->
    <style>
        div.message {
            display: block;
        }
    </style>
    <div class="message">
        Message Content
    </div>
</message-box>
```

# API of a Component
#### component.setData( data )
Set data to a component data store, and return a key to the data

| Parameter     | Type                | Description                                |
| ------------- | ------------------- | ------------------------------------------ |
| data          | Any                 | Data to be stored                          |

```js
var dataKey = MesssageComponent.setData({ message: 'Hello!' });
// dataKey is a unique string that reference the data
// In this case, it would equal 'message-box1'
```

Note: 
A web component will be rendered with data if data-key attribute is set

```html
<message-box data-key="message-box1">
    <!-- ShadowDOM -->
    <style>
        div.message {
            display: block;
        }
    </style>
    <div class="message">
        Hello!
    </div>
</message-box>
```

***
#### component.getData( dataKey )
Get data reference by dataKey

| Parameter     | Type                | Description                                |
| ------------- | ------------------- | ------------------------------------------ |
| dataKey       | String              | Unique data key                            |

```js
var dataKey = MesssageComponent.setData({ message: 'I am good!' });

var data = MessageComponent.getData(dataKey);
// data would be { message: 'I am good!' }
```
***
#### component.createElement( data )
Rendered and return an element rendered with data

| Parameter     | Type                | Description                                |
| ------------- | ------------------- | ------------------------------------------ |
| data          | String              | Data to be rendered                        |

```js
var el = MesssageComponent.createElement({ message: 'Hello Trio!' });
```

el would be:
```html
<message-box>
    <!-- ShadowDOM -->
    <style>
        div.message {
            display: block;
        }
    </style>
    <div class="message">
        Hello Trio!
    </div>
</message-box>
```
***
#### component.patch( data )
Patch Web Component with data

| Parameter     | Type                | Description                                |
| ------------- | ------------------- | ------------------------------------------ |
| data          | String              | Data to be rendered                        |

```js
var el = MesssageComponent.createElement({ message: 'Hello Trio!' });

el.patch({ message: 'Hey What\'s up?' });
```

el would be:
```html
<message-box>
    <!-- ShadowDOM -->
    <style>
        div.message {
            display: block;
        }
    </style>
    <div class="message">
        Hey What's up?
    </div>
</message-box>
```