In any multi-page web application, page documents will inevitably share chunks of HTML, such as the `<head>` and any `<nav>`, or `<footer>` elements that are present on all pages. This is done by _extending_ a "partial" document. Partials can extend other partials, leading to a simple yet powerful templating feature.

// Base pages are called partials