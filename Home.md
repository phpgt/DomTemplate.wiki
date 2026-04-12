Built on top of [PHP.Gt/Dom][dom], this project provides dynamic data binding to DOM Documents, document templating, and reusable HTML components.

Directly manipulating the DOM in your PHP code can lead to tightly coupling the logic and view. Binding data using custom elements and data attributes leads to highly readable, maintainable view files that are loosely coupled to the application logic.

HTML can be made dynamic with `data-bind` and `data-list` attributes, placeholders such as `{{name}}`, reusable `<custom-components>`, and partial page templates.

> [!NOTE]
> If you are building with WebEngine, this library is provided ready to use without setup. The framework constructs the binder objects, expands partials and components automatically, and cleans the document after your page logic runs.

## What this library does

- Binds scalar values and key/value data to HTML elements.
- Repeats sections of markup from iterable data.
- Binds nested objects and iterable objects to corresponding HTML structure.
- Builds tables from several compatible data structures.
- Expands custom HTML components from separate files.
- Extends page templates using partial HTML documents.

## Recommended reading order

1. [[Overview]]
2. [[Getting started]]
3. [[Binding basics]]
4. [[Bind properties and modifiers]]
5. [[Binding lists]]
6. [[Binding objects]]
7. [[Binding tables]]
8. [[Conditional and optional elements]]
9. [[HTML components]]
10. [[Partials]]
11. [[Debugging]]
12. [[API reference]]

## A simple example

```html
<!doctype html>
<h1>Hello, <span data-bind:text="name">you</span>!</h1>
```

```php
use Gt\Dom\HTMLDocument;
use GT\DomTemplate\BindableCache;
use GT\DomTemplate\DocumentBinder;

function example(DocumentBinder $binder):void {
	$binder->bindKeyValue("name", "Cody");
	$binder->cleanupDocument();
	echo $document;
}
```

Output HTML:

```html
<!doctype html>
<h1>Hello, <span>Cody</span>!</h1>
```

In a nutshell: the HTML says what can change, the PHP supplies the data, and DomTemplate joins the two together.

---

To see the whole shape of the library before we start wiring it up, move on to [[Overview]].
