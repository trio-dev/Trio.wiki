# Stylizer
Trio.Stylizer is a post-compiler for CSS. It provides a set of API in JavaScript to generate CSS text easily. It has features such as variables and mixins, similar to other CSS pre-compilers.

# Content
- [create](#create-)
- [registerVariable](#registervariable-key-value-)
- From a Stylizer Template
  - [select](#templateselect-cssselector-)
  - [css(adding one)](#templatecss-key-value-)
  - [css(adding multiples)](#templatecss-css-)
  - [toCSS](#templatetocss-)
- [Tips on using Variables] (#using-variables)

# API
All methods are accessed through
```js
Trio.Stylizer.*
```
***
#### create( )
Returns a style template object


Sample:
```js
var style = Trio.Stylizer.create();
```
***
#### registerVariable( key, value )
Register a CSS variable in Stylizer's store using key

| Parameter     | Type                | Description                                |
| ------------- | ------------------- | ------------------------------------------ |
| key           | String              | Key for CSS variable being registered      |
| value         | String              | CSS value being registered                 |

Sample:
```js
Trio.Stylizer.registerVariable('baseColor', '#FFFFFF');
Trio.Stylizer.registerVariable('baseBorder', '1px solid blue');
```

# API for a Stylizer Template
#### template.select( cssSelector )
Add css selector to template

| Parameter     | Type                | Description                                |
| ------------- | ------------------- | ------------------------------------------ |
| cssSelector   | String              | Regular CSS Selectors                      |

Sample:
```js
var template = Trio.Stylizer.create();

template.select('.container');
```

***
#### template.css( key, value )
Add one css to current selector

| Parameter     | Type                | Description                                |
| ------------- | ------------------- | ------------------------------------------ |
| key           | String              | CSS Key                                    |
| value         | String              | CSS Attribute                              |

Sample:
```js
var template = Trio.Stylizer.create();

template.select('.container')
    .css('width', '10px');

template.toCSS();
```

Generate:
```css
.container {
    width: 10px;
}
```

***
#### template.css( css )
Add multiples css to current selector

| Parameter     | Type                | Description                                |
| ------------- | ------------------- | ------------------------------------------ |
| css           | Object(key, value)  | key: css key, value: css attribute         |

Sample:
```js
var template = Trio.Stylizer.create();

template.select('.container')
    .css({
        width: '10px',
        height: '10px',
        'background-color': 'black'
    });

template.toCSS();
```

Generate:
```css
.container {
    width: 10px;
    height: 10px;
    background-color: black;
}
```
***
#### template.toCSS( )
Generate CSS text based on template

# Using Variables
Stylizer variable can be accessed easily using the '$' literal. It is also smart enough to transform HEX color to RGB color values based on context.

Sample:
```js
Trio.Stylizer.registerVariable('baseColor', '#FFFFFF');
Trio.Stylizer.registerVariable('fontColor', '#000000');
Trio.Stylizer.registerVariable('themeColor', '#333333');

var style = Trio.Stylizer.create();

style.select('div.container')
        .css({
            'background-color': '$baseColor',
            border: '1px solid rgba($themeColor, 0.2)'
        })
    .select('div.child')
        .css({
            color: 'rgba($fontColor, 0.7)'
        });

style.toCSS();
```

Generate:
```css
div.container {
    background-color: #FFFFFF;
    border: 1px solid rgba(51, 51, 51, 0.2);
}

div.child {
    color: rgba(0, 0, 0, 0.7);
}

```
