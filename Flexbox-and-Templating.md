# Handlebars.js
## What is it?

* Templating engine which is simple to use and based on the Mustache template language.
* Can separate the generation of HTML from the rest of the JavaScript.

## Add it to a project
```
    // From File
    <script src="handlebars-v2.0.0.js"></script>

    // From CDN
    <script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/2.0.0/handlebars.js"></script>
```
## Templates

* include them in a <script> tag with the type attribute linking to the template

## Expressions

* Expressions are wrapped in double or triple curly braces.
* which tells Handlebars to include the value of variables or to execute helper functions
* these need to be ran in a JavaScript function before use

## Context
* The JavaScript object that you pass to the compiled template.
* #each and #with to modify

## Helpers

* JavaScript functions that help you reuse code and create complex templates

# Flexbox

* A more efficient way to layout, align, and distribute space amount items within a container when size is unknown or dynamic

## Code

* Parent/container is given `display: flex or inline-flex`.
* Children elements are laid out in source order using the `order` property to control the order.

### Flex direction

* row(default): left to right in ltr and right to left in rtl
* row-reverse: right to left in ltr; left to right in rtl
* column: same as row but top to bottom
* column-reverse: same as row-reverse but bottom to top

### Flex grow

* use flex-grow  to dictate the amount of space inside the container the item should take.

### Flex wrap

* flex items will try to fit in one line, use
```
    flex-wrap: nowrap | wrap | wrap-reverse;
```
### Flex shrink

`flex-shrink: <number>;`

### flex flow

`flex-flow: <‘flex-direction’> || <‘flex-wrap’>`

### flex basis
    
`flex-basis: <length> | auto;`