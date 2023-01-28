Built on top of [PHP.Gt/Dom][dom], [PHP.Gt/DomTemplate][domtemplate] provides dynamic data binding to DOM Documents, document templating and reusable HTML components.

Directly manipulating the DOM in your code can lead to tightly coupling the logic and view. Binding data using custom elements and data attributes leads to highly readable, maintainable view files that are loosely coupled to the application logic.

An example of what this looks like in your HTML views:

```html
<h1>Your order</h1>

<p>The order total is <span data-bind:text="priceFormatted">£0.00</span></p>
<p>Items in your order:</p>
<ul>
	<li data-template>
		<span data-bind:text="name">Item Name</span>
		<span data-bind:text="priceFormatted">£0.00</span>
	</li>
</ul>
```

In the above example, the HTML can be maintained separately. The entire structure can change, without having to communicate this to PHP, as long as the `data-bind:*` and `data-template` attributes are applied to the appropriate elements. This is what's referred to as _loosely coupled_ - the page logic is loosely coupled to the page view, leading to highly maintainable systems.

*****

To get started, learn how to [Bind data to HTML elements with `data-bind` attributes](binding). 

[dom]: https://www.php.gt/dom
[domtemplate]: https://www.php.gt/domtemplate