# wire/dojo/events

Simple Example. More coming soon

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