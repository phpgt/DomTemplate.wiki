Built on top of [PHP.Gt/Dom][dom], [PHP.Gt/DomTemplate][domtemplate] provides dynamic data binding to DOM Documents, document templating and reusable HTML components.

Directly manipulating the DOM in your code can lead to tightly coupling the logic and view. Binding data using custom elements and data attributes leads to highly readable, maintainable view files that are loosely coupled to the application logic.

## Main functionality

+ [Bind data to HTML elements with `data-bind` attributes](binding)
+ [Bind key modifiers](modifier-characters)
+ [Inject data into HTML with `{{curly braces}}`](injection)
+ [Bind lists of data with `data-template` attributes](binding-lists)
+ [Bind tabular data into HTML tables](binding-tables)
+ [Using objects to represent bindable data](binding-objects)
+ [Template pages using Partial HTML](partials)

[dom]: https://www.php.gt/dom
[domtemplate]: https://www.php.gt/domtemplate