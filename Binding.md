One of the most common usages of DomTemplate is to bind data to the document. DomTemplate uses `data-bind` attributes on HTML elements to indicate what, where and how to bind data.

All examples in this section assume an `HTMLDocument` object is created with the example HTML and passed to the `DocumentBinder` constructor. Learn more about [[constructing DomTemplate objects]].

## Simplest example

```html
<h1 data-bind:text>Name</h1>
```

```php
function example(DocumentBinder $binder):void {
	$binder->bindValue("Cody");
}
```

What's happening in this example is the `<h1>` element is having its `textContent` set to `Cody`. You may choose to only bind the value under certain circumstances, like if the user has clicked a button for example. If the `bindValue()` method isn't called, the `textContent` of the element remains as `Name`. This allows default values to be set in the HTML source.

## The `data-bind` attribute

On any element that you wish to bind data to, an _bind attribute_ can be set that is made up of the following:

+ a **key** starting with `data-bind`
+ followed by a colon
+ followed by what property to bind to
+ optionally, a bind key can be supplied as the attribute's value 