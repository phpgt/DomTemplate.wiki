The functionality of DomTemplate is split into ??? categories:

1. Bind data to HTML using `data-bind` attributes

2. Bind lists of data to HTML using `data-list` attributes

3. Use custom HTML elements to import fragments of HTML

4. Template pages 

Code examples in this guide
---------------------------

Throughout this guide, example code is provided as HTML and PHP snippets. All PHP code is enclosed within an `example()` function, and any objects that are used in the example are passed as a parameter to the function. If you're in the context of a WebEngine application, the example functions can be seen as your code's `go()` or `do()` functions.

To run the code examples locally, there is a need for some boilerplate code. Take a look at the examples directory for some pre-written scripts, or use the following as your boilerplate when running these examples:

```php
function example(DocumentBinder $binder):void {
	// Your code here!
}

$html = <<<HTML
<!-- Put your page's HTML here -->
HTML;

$document = new HTMLDocument($html);
$binder = new DocumentBinder($document);

// Call the example function...
example($binder);
// ...then output the manipulated document.
echo $document;
```


***

In the next section we will learn how to [bind data to HTML elements with `data-bind` attributes](binding).