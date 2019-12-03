jQuery
It is a JS file that you include that find elements using CSS-style selectors and puts them through a method.

Find the element
$()
Example $(‘li’)
Similar to DOM queries but syntax is simpler.
Can be stored in a variable.
Do something with the element
Add method using dot notation
Example $(‘li’).addClass(‘complete’);
Cross-browser
Uses one method as event handler
Effects all selected elements without having to iterate through
If one or more elements are selected, a jQuery object is returned known as a match set or a jQuery selection.

Some jQuery methods retrieve information from and updates elements, but sometimes do not apply to all elements.

‘.html()’ method is used to get information from the element and returns the content of the first element within the match set.
jQuery stores a reference to the elements in the DOM, not copies. Use a variable to do this once.

Finds matching nodes in the DOM tree
Creates jQuery Object
Stores references to the nodes in the object
You can use more than one method on the same selection by chaining the methods.

Use $(document).ready(); to check that the page is ready for your code to work with.

            1.Shorthand: $(function() { } );

To get element’s content:

Use .html() or .text()
Updating elements:

.html(), .text(), .replaceWith(), .remove()
Inserting elements:

.before(), .after(), .prepend(), .append()
Setting attributes:

.attr(), .removeAttr(), .addClass(), .removeClass()
.css() lets you retrieve and set the values of CSS properties

.each() allows you to perform one or more statements on each of the items in the selection

            Uses this or $(this)

.on() method is used to handle all events

 

Ways to include JQuery
 

A Content Delivery Network (CDN) can be used as static files in a series of servers.