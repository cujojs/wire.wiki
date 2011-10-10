wire/dojo/store
---------------

The `wire/dojo/data` plugin uses wire.js's [[JSON-reference-like|references]] syntax to provide an easy way to create and inject [Dojo datastores](http://dojotoolkit.org/reference-guide/quickstart/data/usingdatastores.html).  This plugin can help when working with Dijits, since many haven't yet been converted to use the newer [Dojo object stores](http://dojotoolkit.org/features/1.6/object-store), such as [JsonRest](http://dojotoolkit.org/reference-guide/dojo/store/JsonRest.html).

Note that behind the scenes, this plugin uses a `dojo/store/JsonRest` object store wrapped with the [dojo/data/ObjectStore](http://dojotoolkit.org/reference-guide/dojo/data/ObjectStore.html) adapter, and so *requires Dojo 1.6 or later*.

Options
=======

```javascript
{
	module: 'wire/dojo/data'

	// Easy!  There are no options, just include the plugin.
}
```

resource! References
====================

### Syntax

The following is a reference to a Dojo datastore whose target is the REST endpoing at `url/of/datastore/target`.

```javascript
{ $ref: 'datastore!url/of/datastore/target' }
```
