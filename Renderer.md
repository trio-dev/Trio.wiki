# Renderer
Trio.Renderer is the rendering library for Trio. It is designed to:
 1. Expose a set of API for creating HTML template in JavaScript
 2. Expose a patching function to efficiently diff and update DOM incrementally

Instead of storing a virtual DOM for diff-ing, Trio.Renderer diff each DOM node as it is being generated. It is designed with Web Component in mind, and it's patching algorithm is compatible with nested shadow DOM. 

# Content
- [createTemplate](#createtemplate-)
- From the template object
  - [open] (#templateopen-tagname-)
  - [close] (#templateclose-)

# API
The following methods are accessed through:
```js
Trio.Renderer.*
```
***
#### createTemplate( )
Return a template object

Sample:
```js
var tmpl = Trio.Renderer.createTemplate();
```
***
# API of a template object
#### template.open( tagName ) 
Open a HTML tag. 

| Parameter        | Type                | Description                                                        |
| ---------------- | ------------------- | ------------------------------------------------------------------ |
| tagName          | String              | HTML/Custom Tag Name. Accept .className and #id as part of tag name|

***
#### template.close( ) 
Close a HTML tag. Just like writing HTML, any open tag must be closed.

Sample:
```js
var template = Trio.Renderer.createTemplate();
template.open('div.container')
        .open('div#child').close()
    .close();
template.render();
```
Generate:
```html
<div class="container">
    <div id="child"></div>
</div>
```
***

