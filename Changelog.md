# 0.8.0 RC1

This is Release Candidate 1 for wire.js 0.8.0.  The feature set is fairly stable, and while there won't be major changes, it's possible there will be small changes and tweaks to these features before the final release.

Many of the new features are not fully documented on the wiki, but there are examples inline in the release notes.

## Getting it

### Browser/AMD:

1. `git clone https://github.com/cujojs/wire`
1. `git checkout '0.8.0-rc1'`
1. `cd wire; git submodule init && git submodule update`

Or:

1. [download it](https://github.com/cujojs/wire/tags) as a zip.
1. You'll also need [when.js 1.0.4](https://github.com/cujojs/when) and [aop.js 0.5.3](https://github.com/cujojs/aop)

### Node

1. `npm install git://github.com/cujojs/wire#0.8.0-rc1`

### RingoJS

 1. `ringo-admin install cujojs/when`
 1. `ringo-admin install cujojs/aop`
 1. `ringo-admin install https://github.com/cujojs/wire/zipball/0.8.0-rc1`

## core

* Runs in Node
  * `var wire = require('wire');`
* Runs in RingoJS
  * `var wire = require('wire');`
* wire factory now has a `waitParent` option that forces the child to wait until the parent has completed before starting to wire.
  * **NOTE:** This is a stopgap feature for forcing wire to wait for situations that are outside of it's knowledge or control.  *It will likely be removed in a future version in favor of a more fine-grained approach*
* Reorganized directory structure that simplifies AMD package config.  Example:

    ```javascript
    packages: [
        { name: 'wire', location: 'path/to/wire', main: 'wire' }
        // other packages...
    ]
    ```

## New wire/dom/render plugin

* Provides `render` factory that renders simple HTML templates from wire specs, for situations where you don't need a full-blown templating engine.

    ```javascript
    myNode: {
        render: {
            // HTML template. This must resolve to text, so we can use an AMD
            // text! plugin to load text
            template: { module: 'text!my/template.html' },
            // or a plain string
            // template: '<h1>${title}</h1><h2>${subtitle}</h2>',
            // or a $ref to anything that resolves to a string
            // template: { $ref: 'myTemplate' }

            // CSS can be added via any AMD css loading technique, such as the
            // css! plugin.  Again, $refs work here, too.
            css: { module: 'css!my/layout.css' },

            // The template can contain placeholders that will be replaced
            // with this data.  For example, the placeholder ${title} will be
            // replaced by the value of the title property, etc.
            replace: { title: 'Cool stuff', subtitle: 'Simple templating' }
            // The data can be any standard wire construct, like a create, module,
            // $ref, etc.  For example, you could take advantage of an AMD
            // i18n! plugin to inject localized strings into the template
            // replace: { module: 'i18n!my/localizedStrings' }
        }

        // See wire/dom/render insert info below
        // insert it into the dom
        insert: { at: { $ref: 'dom.first!.container' } }
    }
    ```

## wire/dom, wire/dojo/dom, wire/jquery/dom, wire/sizzle

* All dom plugins have been standardized.  The following features are available no matter which one you use.
* Available resolvers: dom!, dom.all!, dom.query! (synonym for dom.all!), and dom.first!

    ```javascript
    // Get a node by id
    aNodeById: { $ref: 'dom!nodeId' },

    // Get a node list by query, e.g. all phone numbers for all persons
    aNodeList: { $ref: 'dom.all!.person .phone' }

    // Get the first node that matches a query, e.g. the first person's first phone number
    theFirstNodeByQuery: { $ref: 'dom.first!.person .phone' }
    ```

  * Note that wire/dom uses the browser's native querySelectorAll and querySelector, and so only supports dom.all/query! and dom.first! in environments where querySelectorAll and querySelector are available.
  * If you need dom.all/query! and dom.first! support in older browsers, use the framework-specific dom plugin that best fits your project: wire/dojo/dom, wire/jquery/dom, wire/sizzle.

* Adding classes to, and removing classes from `<html>` during wiring

    ```javascript
    // <dom-plugin> can be any of the dom plugins
    { module: '<dom-plugin>', classes: { init: 'page-initializing', ready: 'page-ready' } }
    ```

* Injecting a reference to the dom.all/query! and dom.first! functions into components so that those components can be written to be more portable across javascript libraries/frameworks.

    ```javascript
    myComponent: {
        create: 'my/Component',
        properties: {
            // Inject a reference to a dom selector function without
            // it having to know what the underlying implementation is.  This
            // could be native querySelectorAll, dojo.query, jQuery, sizzle, etc.
            _querySelectorAll: { $ref: 'dom.all!' },

            // Works with dom! and dom.first! too
            _querySelector: { $ref: 'dom.first!' },

            _byId: { $ref: 'dom!' }
        }
    }

    // myComponent can now do:
    var people = this._querySelectorAll('.person');

    var firstPerson = this._querySelector('.person');

    var personById = this._byId('Bob');
    ```

* All dom plugins provide an `insert` facet that allows inserting nodes into the dom.  Combine with wire/dom/render for templating directly from wire specs.

    ```javascript
    myNode: {
        // Create a node using wire/dom/render.  See above.
        render: {
            // ...
        }

        // Insert into the DOM.  The format is:
        // position: refNode
        // position can be "at", "first", "last", "before", or "after"
        // refNode can be a $ref to any other node
        insert: {
            // "at" inserts myNode as the only child, removing any existing children
            // Any dom $ref will work here, as long as it resolves to a single node.
            at: { $ref: 'dom!anotherNodeId' }

            // Other examples:
            // at: { $ref: 'dom.first!.container' }
            // at: { $ref: 'anotherNode' }

            // Insert myNode as first child of anotherNode
            // first: { $ref: 'anotherNode' }

            // Or as the last child
            // last: { $ref: 'anotherNode' }

            // Before anotherNode (i.e. previous sibling)
            // before: { $ref: 'anotherNode' }

            // After anotherNode (i.e. next sibling)
            // after: { $ref: 'anotherNode' }
        }
    }
    ```

## wire/aop

* Easy single advices: before, on, after, afterReturning, afterThrowing

    ```javascript
    component1: {
        create: //...
        before: {
            // This will call component2's doSomethingBefore method
            // before component1's doSomething method
            doSomething: 'component2.doSomethingBefore'

            // Can add multiple methods here
            doSomethingElse: 'component2.doSomethingElseBefore'
        }

        // Similarly for other advice types
        afterReturning: {
            // component2.doSomethingAfterReturning will be invoked after
            // component1.doSomething returns (but not if it throws, see
            // afterThrowing below)
            doSomething: 'component2.doSomethingAfterReturning'
        },

        afterThrowing: {
            // component2.handleError will be invoked after component1.doSomething,
            // but only if it throws.
            doSomething: 'component2.handleError'
        },

        after: {
            // component2.alwaysDoSomethingAfter will be invoked after
            // component1.doSomething regardless of whether it returns normally
            // or throw.
            doSomething: 'component2.alwaysDoSomethingAfter'
        }
    }
    ```

  * Meant for simple, single advices.  More complex aspects, advice, or connections can still use:
      * wire/aop's aspect weaving
      * wire/connect
      * wire/dojo/events

* AOP on promises via single advice types: afterResolving, afterRejecting, and afterPromise (a.k.a. "always")

    ```javascript
    component1: {
        create: //...
        afterResolving: {
            // This will call component2.doSomethingAfterResolving when
            // the promise returned by component1.doSomethingAsync resolves
            doSomethingAsync: 'component2.doSomethingAfterResolving'

            // Can add multiple methods here
            doSomethingElseAsync: 'component2.doSomethingElseAfterResolving'
        }

        // Similarly for afterRejecting
        afterRejecting: {
            // component2.doSomethingAfterRejecting will be invoked when
            // the promise returned by component1.doSomethingAsync rejects
            doSomethingAsync: 'component2.doSomethingAfterRejecting'
        },

        afterPromise: {
            // component2.doSomethingAfterRejecting will be invoked when
            // the promise returned by component1.doSomethingAsync either
            // resolves or rejects
            doSomethingAsync: 'component2.doSomethingAfterRejecting'
        }
    }
    ```

## wire/dojo/store

* The `resource!` resolver allows specifying the store's `idProperty` for data sources that don't use `id`.  This can be combined with any of the existing options, such as `query`, `get`, and `wait`.

    ```javascript
    // For example, if we have a data source uses 'name' as the primary key:
    myStore: { $ref: 'resource!url/to/data/endpoint', idProperty: 'name' }
    ```

## wire/debug

* Improved output on wiring time-out, lists components and their current lifecycles state.
* Improved stack traces

# 0.7.6

* New `waitParent` option for the [wire factory](https://github.com/cujojs/wire/wiki/Factories).  When set to `true`, it guarantees a child context will not even start wiring until the encompassing parent has completed.
* Update to [when.js](https://github.com/cujojs/when) v1.0.2

# 0.7.5

* Minor fix for using wire in a non-AMD browser environment
* Update to [when.js](https://github.com/cujojs/when) v0.10.4
* Update to [aop.js](https://github.com/cujojs/aop) v0.5.2

# 0.7.4

* `wire/debug` plugin now supports runtime app tracing.  Check out the [new options](https://github.com/cujojs/wire/wiki/wire-debug).
* Fix for all known instances where wire would not notice errors that happen during wiring.
* Baby steps toward Node compatibility for the wire.js core.  *We're currently targetting v0.8.0 as the first Node-compatible version*.
* Update to [when.js](https://github.com/cujojs/when) v0.10.3
* Update to [aop.js](https://github.com/cujojs/aop) v0.5.0

# 0.7.3

* Updated `wire/domReady` helper to work with latest [RequireJS](https://github.com/jrburke/requirejs) `domReady!` plugin, while maintaining backward compatibility with older versions of RequireJS that use `require.ready`
* Updates for compatibility with [curl](https://github.com/unscriptable/curl) v0.5.4 and curl `domReady!` plugin
* `wire/debug` plugin - Simplified solution for broken/missing console in IE < 8

# 0.7.2

* Updated build/optimizer support for [cram](https://github.com/unscriptable/cram) v0.2+

# 0.7.1

* Improved logging in `wire/debug`, now with stack traces, and guards against missing `console` in IE.
* Guard against null when scanning plugins
* Update to [when.js](https://github.com/cujojs/when) v0.9.4

# 0.7.0

* New [wire factory](https://github.com/cujojs/wire/wiki/Factories) (aka wire inception!) that allows wiring chains of other specs, or injecting functions for deferred wiring.  [See the docs](https://github.com/cujojs/wire/wiki/Factories)
* [wire/dojo/dijit](https://github.com/cujojs/wire/wiki/wire-dojo-dijit) plugin:
    * `placeAt` feature that allows easier placement of Dijit widgets.
    * supports easy dijit theming via its `theme` option
* New [wire/dojo/data](https://github.com/cujojs/wire/wiki/wire-dojo-data) plugin that supports legacy `dojo/data` datastores
* [wire/dom](https://github.com/cujojs/wire/wiki/wire-dom) plugin now supports options for adding/removing classes to `<html>` during wiring.
* Now using [when.js](https://github.com/cujojs/when) v0.9.3 for promises and async handling.  See also the Deprecated Functionality below.
* The wire.js core is now **only 2.5k** with Google Closure + gzip!
* **Limited support** for using wire in a non-AMD setup.  This is intended to aid in transitioning to AMD and CommonJS modules, and *it's unlikely that wire's full functionality will ever be extended to cover non-AMD/CommonJS environments.*
	* wire.js can now create components using raw constructors in addition to AMD module ids.  This allows wire.js to create components instances from libraries that haven't yet fully committed to AMD or CommonJS.
* **Deprecated functionality** - to be removed in v0.8.0
    * Injecting a reference to the [full current context](https://github.com/cujojs/wire/wiki/Contexts) via `{ $ref: 'wire!context' }`
    	* The components in the current context will always be in an incomplete state, and relying on this is potentially dangerous.
    	* I may consider allowing injecting a *promise* for the current context, which would resolve after the current context has finished wiring.
    	* If you were using the `wire()` method of a context injected via `{ $ref: 'wire!context' }`, you can use `{ $ref: 'wire!' }` instead, which provides a direct reference to the `wire()` method itself--i.e. it injects a *function* that works just like `context.wire()`.
	* Many plugin methods received a `wire` parameter that had several promise helper methods, such as `wire.when`, `wire.whenAll`, etc.  These are deprecated in favor of simply using [when.js](https://github.com/cujojs/when) instead, which is provided as a submodule in the support dir.

# 0.6.0

* [wire/aop](https://github.com/cujojs/wire/wiki/wire-aop) plugin: AOP weaving with pointcuts, and before, after, afterReturning, afterThrowing, after (aka "afterFinally") advice using [aop.js](https://github.com/cujojs/aop)
* Experimental optimizer/build tool support for [cram](https://github.com/unscriptable/cram). Point cram at your wire spec and let it optimize your entire app! *Docs coming soon*
* [wire/debug](https://github.com/cujojs/wire/wiki/wire-debug) plugin: tracks components and tells you which ones couldn't be wired and why
* Improved memory management, especially when destroying contexts.
* **Breaking Changes**
    * The plugin format has changed to support new, more powerful async plugins.  See the [Plugin format wiki](https://github.com/cujojs/wire/wiki/Plugin-format) for more information
    * [wire/aop](https://github.com/cujojs/wire/wiki/wire-aop) decorator and introduction options have changed.  See the [wire/aop wiki](https://github.com/cujojs/wire/wiki/wire-aop) for more information

# 0.5.2

* Fix for [wire/sizzle](https://github.com/cujojs/wire/wiki/wire-aop) plugin
* Updated to work with [curl v0.5](https://github.com/unscriptable/curl) domReady.
* **NOTE** wire.js v0.5.2 now requires curl.js 0.5 or later.  It will also work with any recent version of RequireJS, and with dojo 1.6 or later.

# 0.5.1

* `create` factory now supports the `isConstructor` option, when `true`, forces an object instance to be created using `new`.
* Improved debug output when using [wire/debug](https://github.com/cujojs/wire/wiki/wire-debug) plugin,
* Slimmed down [wire/aop](https://github.com/cujojs/wire/wiki/wire-aop) plugin in preparation for a new version in an upcoming release,
* Automated unit tests using [Dojo DOH](http://dojotoolkit.org/reference-guide/util/doh.html), 
* Semantic versioning

# 0.5

* Re-engineered core: smaller, faster, and more loader-independent,
* Can be used as either an AMD module or an AMD plugin,
* Tested with [curl.js](https://github.com/unscriptable/curl), and [RequireJS](http://requirejs.org/).  Should also work with the upcoming [dojo 1.7 loader](http://dojotoolkit.org/) (but hasn't been tested yet),
* Improved plugin system,
* AOP plugin, [wire/aop](https://github.com/cujojs/wire/wiki/wire-aop): Decorators and Introductions.  *Coming Soon*: before, after, afterReturning, afterThrowing, and around advice,
* Prototype factory plugin allows using the JS prototype chain to create new objects directly from other objects in your wire spec.
* Sizzle plugin, `wire/sizzle`, courtesy of [@unscriptable](https://twitter.com/unscriptable)
* Not entirely new to 0.5, but worth mentioning Dojo integration, including:
	* pubsub connector, subscribe *and publish* non-invasively using `dojo.publish/subscribe`
	* event connector that uses dojo.connect
	* easy JsonRest datastores via `resource!` reference resolver
	* `dom.query!` reference resolver that uses `dojo.query`