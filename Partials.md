In any multi-page web application, page documents will inevitably share chunks of HTML, such as the `<head>` and any `<nav>`, or `<footer>` elements that are present on all pages. This is done by _extending_ a "partial" document. Partials can extend other partials, leading to a simple yet powerful page templating.

Like with HTML components, a special directory is used for storing partial views. In WebEngine applications, this defaults to `page/_partial`.

## Extending a partial

Any page's content can be "injected" into a partial view by using INI syntax in a comment at the top of the HTML. For example:

`page/index.html`:

```html
<!--
extends=base-page
-->
<h2>Welcome!</h2>
<p>I made this website all myself!</p>
```

In the comment, the partial view `base-page` is chosen. This loads the HTML from `page/_partial/base-page.html` and injects the current page's HTML into a an element specified with the `data-partial` attribute.

`page/_partial/base-page.html`:


```html
<!doctype html>
<html>
<head>
	<meta charset="utf-8" />
	<title data-bind:test="title">My website</title>
</head>
<body>
	<header>
		<h1>My website!</h1>
	</header>
	<main data-partial>
		The page content will go in here.
	</main>
	<footer>
		<p>Thank you for visiting!</p>
	</footer>
</body>
</html>
```

In the above example, the `<main>` element is used to contain the HTML content of the `page/index.html` file.

If there are more than one elements with the `data-partial` attribute, an exception of type `PartialInjectionMultiplePointException` will be thrown.

[webengine-headers-footers]: https://www.php.gt/docs/webengine/headers-and-footers