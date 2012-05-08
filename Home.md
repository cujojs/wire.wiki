Wire.js is an [[Inversion of Control|IOC]] (IOC) Container for Javascript.  It takes a [[wiring spec|Wire specs]] as input, and [[creates, connects, manages, and destroys|Component lifecycles]] components in your application.  It can be used both at startup time to bootstrap an application, or at runtime to bring whole sections of an application into and out of existence as needed.

## Intro
* [[What are IOC, Dependency Inversion, Dependency Injection, etc.?|IOC]]

## History
* [[Changelog]]

## Concepts
* [[Wire specs]]
* [[Wired contexts|contexts]]
* [[Component lifecycles]]
* [[References]]
* [[Factories]]
* [[Facets]]

## Tutorials

### Things you'll do a lot

* [[Create things]]
* [[Connect things]]

## Features
* Component lifecycle management
* Dependency Inversion via constructor and setter Dependency Injection
* Automatic dependency ordering
* Connectors
* Service locator pattern and reference resolution

## Using wire.js
* In an AMD environment
  * AMD loader configuration
  * As a module
  * As an AMD loader plugin
* [[Dealing with DOMReady|domready]]
* In a non-AMD environment

## Plugins
* What can they do?
* [[Anatomy of a plugin|Plugin format]]
* [[Plugin API]]
* [[Using wire/domReady|wire-domReady]]

## Core plugins
* [[wire/debug]] - debugging your wire specs
* [[wire/dom]] - basic DOM node injection and other DOM integration
* [[wire/aop]] - decorators, mixins, and pointcut-based aspects and advice

## Sizzle plugins
* [[wire/sizzle]] - sizzle query integration

## Dojo plugins
* [[wire/dojo/dom]] - dojo.query integration
* [[wire/dojo/dijit]] - dijit integration
* [[wire/dojo/events]] - dojo.connect integration
* [[wire/dojo/pubsub]] - dojo.publish/subscribe integration
* [[wire/dojo/store]] - dojo/store integration
* [[wire/dojo/data]] - dojo/data legacy datastore integration

## jQuery plugins
* [[wire/jquery/dom]] - jQuery DOM selector integration