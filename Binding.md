One of the most common usages of DomTemplate is to bind data to the document. DomTemplate uses `data-bind` attributes on HTML elements to indicate what, where and how to bind data.

All examples in this section assume an `HTMLDocument` object is construced and passed to the `DocumentBinder` constructor. Learn more about [[constructing DomTemplate objects]].

## Simplest example

```html
<h1 data-bind:text>Name</h1>
```

```php
function example(DocumentBinder $binder):void {
	$binder->bindValue("Cody");
}
```

What's happening in this example is the `<h1>` element is having its `textContent` set to `Cody`. You may choose to only bind the value under certain circumstances, like if the user has clicked a button for example. If the `bindValue()` function isn't called, the `textContent` of the element remains as `Name`. This allows default values to be set in the HTML source.

## The `data-bind` attribute

On any element that you wish to bind data to, a _bind attribute_ can be set that is made up of the following:

+ the attribute name starting with `data-bind`
+ followed by a colon
+ followed by the _bind property_ - what property to bind to
+ optionally, a _bind key_ can be supplied as the attribute's value

### Bind properties

Here is a list of the bind properties that have special behaviour:

+ `text`, `innertext`, `inner-text`, `text-content` and `text-content` are synonyms that will set the `textContent` of the element
+ `html`, `inner-html` and `innerhtml` are synonyms that will set the `innerHTML` of the element (what's the [[difference between innerText and innerHTML]]?)
+ `class` will either **add** a value to the `classList` of the element, or using _modifier characters_ can toggle the presence of a class in the list
+ `table` will bind data to rows and cells, maintaining integrity with any headers specified on the table. [[Tables]] are explained in more depth in their own section.

Additionally to the above list, any bind property can be used to set the corresponding element attribute to the bound value with optional usage of _modifier characters_.

### Quick examples

+ `<h1 data-bind:text>Name</h1>` - the _bind property_ is `text`, and there is no _bind key_ specified. A value can be passed to the `bindValue` function, which will set the `h1`'s innerText. The value passed must be a `string` or `Stringable` object, or a `callable` that returns a `string`/`Stringable`.
+ `<input name="user" data-bind:value="username" required />` - the _bind property_ is `value`, and the _bind key_ is specified as `username`.
+ `<img src="/blank.png" alt="Profile image" data-bind:src="profileImage" />` - the _bind property_ is `src`, and the _bind key_ is specified as `profileImage`.
+ `<li class="menu-option" data-bind:class=":selected"><a href="/contact">Contact us</a></li>` - the _bind property_ is `class` and the _bind key_ is `selected`, with a boolean _bind modifier_. More about bind modifiers later in this section.

### Bind keys

Bind keys are the optional value of the `data-bind` attribute on an element. For example, `<a data-bind:href="url">Click me</a>` here you can see a bind key of `url`.

Adding a bind key to a bind attribute is optional. When `$binder->bindValue($value)` is called, it will bind the value to all elements in the Document that have a bind attribute without a bind key. It's possible to pass a context element as the second parameter like this: `$binder->bindValue($value, $element)`, which can be used to reduce the scope of what elements are bound, but there are many other possibilities available by adding a bind key.

When elements have a bind key, they can be bound by calling `$binder->bindKeyValue($key, $value);`, where `$key` is the name of the bind key to set. This technique allows a single element to set multiple bind properties, but also enables us to use more advanced DOM Template functionality.

Rather than setting each key and value with individual calls to the `bindKeyValue` function, it's possible to pass a key-value-pair data structure to the [`bindData` function](#bind-functions), and it's possible to mark any object's method as a _bind getter_ for a particular bind key. This allows you to pass any model of your application directly into the document binder without having to process the data first. Learn more about [[binding objects]].

### Bind functions

With an instance of the `DocumentBinder`, the following bind functions are available to you: `bindValue($value, [$context])`, `bindKeyValue($key, $value, [$context])`, `bindData($kvp, [$context])`, `bindTable($tableData, [$context])`, `bindList($list, [$context])` and `bindListCallback($list, $callback, [$context])`.

All functions take appropriate arguments for binding the type of data they deal with, along with an optional `$context` argument, which allows you to pass an `HTMLElement` to restrict the scope of the binding within the document.

#### `bindValue(string|callable():string $value, ?HTMLElement $context = null):void`

#### `bindKeyValue(string $key, string|callable():string $value, ?HTMLElement $context = null):void`

#### `bindData(mixed $data, ?HTMLElement $context = null):void`

#### `bindTable(mixed $tableData, ?HTMLElement $context = null):void`

#### `bindList(iterable $listData, ?HTMLElement $context = null):int`

#### `bindListCallback(iterable $listData, callable $callback, ?HTMLElement $context = null):int`