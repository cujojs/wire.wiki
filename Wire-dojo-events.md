# wire/dojo/events

The `wire/dojo/events` plugin provides integration with [dojo.connect](http://dojotoolkit.org/reference-guide/dojo/connect.html), allowing you to make connections between components declaratively.  It provides a single [[facet|facets]], `connect`, that you can use to make any number of connections.  Since it uses `dojo.connect`, it can also be used to make connect to DOM events.

## Options

```javascript
{
	module: 'wire/dojo/dom'

	// Easy!  There are no options, just include the plugin.
}
```

## Simple Example

*More coming soon*

```javascript
{
	plugins: [
		// Load the dojo events plugin
		{ module: 'wire/dojo/events' }
	],
	view: {
		// Let's say that MyView has an onClick method that exposes click events
		create: {
			module: 'MyView'
		}
	},
	controller: {
		// Let's say MyController has a handleClick method that needs to be hooked up
		// to receive the view's onClick event, similar to using dojo.connect
		create: {
			module: 'MyController'
		},
		// Use the dojo/events plugin to connect the view's onClick "event" (just a method)
		// to the controller's handleViewClick method.
		// This is very much like using dojo.connect
		connect: {
			view: {
				onClick: 'handleViewClick'
			}
		}
	}
}
```