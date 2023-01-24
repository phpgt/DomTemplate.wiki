HTML tables are the best way to display tabular data in rows, cells and headings. There are multiple ways of binding tabular data, depending on the use case and the type of data you have.

## Binding heading and row data to an empty table

The simplest way to bind tabular data to a table is to pass a 2D array of strings - the outer array representing each row of data as an array of strings, and each string representing the cell contents. When passing a 2D array of strings, the first row is always treated as the header row.

HTML:

```html
<table data-bind:table></table>
```

PHP:

```php
function example(DocumentBinder $binder):void {
	$tableData = [
		["Name", "Position"], // The first row is the header row
		["Alan Statham", "Head of Radiology"],
		["Sue White", "Staff Liason Officer"],
		["Mac Macartney", "General Surgeon"],
		["Joanna Clore", "HR"],
		["Caroline Todd", "Surgical Registrar"],
	];
	$binder->bindTable($tableData);
}
```

Output HTML:

```html
<table>
	<thead>
		<tr>
			<th>Name</th>
			<th>Position</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Alan Statham</td>
			<td>Head of Radiology</td>
		</tr>
		<tr>
			<td>Sue White</td>
			<td>Staff Liason Officer</td>
		</tr>
		<tr>
			<td>Mac Macartney</td>
			<td>General Surgeon</td>
		</tr>
		<tr>
			<td>Joanna Clore</td>
			<td>HR</td>
		</tr>
		<tr>
			<td>Joanna Clore</td>
			<td>HR</td>
		</tr>
		<tr>
			<td>Caroline Todd</td>
			<td>Surgical Registrar</td>
		</tr>
	</tbody>
</table>
```

*****

Next, learn how to [use objects to represent bindable data](binding-objects).