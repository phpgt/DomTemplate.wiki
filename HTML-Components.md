All parts of a web application's user interface are made of HTML. Complex user interfaces like calendars or rich text editors can be made of many nested elements, which would be very difficult to maintain directly within the page. With HTML Components, it's possible to maintain nested HTML structures in separate HTML files and import them into the document by name, using custom HTML tags `<like-this>`. This has the added benefit of being able to reuse components of HTML across different pages (or multiple times within the same page).

Example HTML page:

```html
<p>Pick a date from the calendar</p>

<form method="post">
	<calendar-control />
	<button name="do" value="set-date">Pick selected date</button>
</form>
```

The `calendar-control` component can be stored in a separate file called `calendar-control.html`, in a component directory.

`_component/calendar-control.html`

```html
<form method="post">
	<select name="calendar-year" data-bind:value="selectedYear">
		<option data-template data-bind:text="year">0000</option>
	</select>
	<select name="calendar-month" data-bind:value="selectedMonth">
		<option data-template data-bind:text="monthName" data-bind:value="month">Month</option>
	</select>

	<ol>
		<li data-template>
			<label>
				<input type="radio" name="selectedDay" data-bind:value="day" />
				<span data-bind:text="day">0</span>
			</label>
		</li>
	</ol>
</form>
```

## Naming convention

// Hypens are required due to W3C.

## Storing components in subdirectories

// Default location is the component directory (_component)

// Can load a component from a subdirectory using src attribute.

// Possible to have components with the same name from different directories.

## Recursive components

// It's possible to have a component within another component.

## Planned new functionality

// Components will be able to have their own PHP execution. Tracked in https://github.com/PhpGt/DomTemplate/issues/331

*****

Next, learn how to [template pages using Partial HTML](partials).