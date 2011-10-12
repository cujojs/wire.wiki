wire/sizzle
-------------

The `wire/sizzle` plugin provides integration with [sizzle](http://sizzlejs.com/).  It provides a [[reference resolver|references]] for querying DOM nodes that makes it easy to inject DOM nodes or *lists of DOM nodes* into your components.  While the [[wire/dom]] plugin provides simple id-based DOM node injection, `wire/sizzle` allows full DOM querying, basically anything supported by sizzle itself.

Options
=======

```javascript
{
	module: 'wire/sizzle'

	// Easy!  There are no options, just include the plugin.
}
```

dom.query! References
=====================

### Syntax

The following is a reference to a *list of* DOM nodes with the class "my-class", using wire's standard JSON-reference-like syntax:

```javascript
{ $ref: 'dom.query!.my-class' }
```

You can extract a single node by index from the query results.  For example, the following is a reference to the first DOM node with the class "my-class"

```javascript
{ $ref: 'dom.query!.my-class', i: 0 }
```

### Examples

Here is an example of a [[wire spec|wire-specs]] that creates a simple view component (using the builtin [[create syntax|factories]], and supplies a DOM node to the view's constructor.

```javascript
{
	plugins: [
		{
			module: 'wire/sizzle'
		}
	],

	// Create a view component, calling its constructor with a single arg,
	// the first DOM Node returned by a query for nodes with the class
	// 'myview-class'.
	// Think of this as similar to
	// new MyView(dojo.query('.myview-class')[0])
	myView: {
		create: {
			module: 'my/View',
			// Array of Constructor args.  In this case, the DOM node
			// as the only argument.
			args: [{ $ref: 'dom.query!.myview-class', i: 0 }]
		}
	}
}
```
