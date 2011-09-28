Wire.js is an [[Inversion of Control|IOC]] (IOC) Container for Javascript.  It takes a [[wiring spec|Wire specs]] as input, and [[creates, connects, manages, and destroys|Component lifecycles]] components in your application.  It can be used both at startup time to bootstrap an application, or at runtime to bring whole sections of an application into and out of existence as needed.

Contents
--------

* **Intro**
  * [[What are IOC, Dependency Inversion, Dependency Injection, etc.?|IOC]]
* **Concepts**
  * [[Wire specs]]
  * [[Wired contexts|contexts]]
  * [[Component lifecycles]]
  * [[References]]
  * [[Factories]]
  * [[Facets]]
* **Features**
  * Component lifecycle management
  * Dependency Inversion via constructor and setter Dependency Injection
  * Automatic dependency ordering
  * Connectors
  * Service locator pattern and reference resolution
* **Using wire.js**
  * As a module
  * As an AMD loader plugin
* **Plugins**
  * What can they do?
  * [[Anatomy of a plugin|Plugin format]]
  * [[Plugin API]]
* **Core plugins**
  * [[wire/debug]]
  * [[wire/dom]]
  * wire/sizzle
  * [[wire/aop]]
* **Dojo plugins**
  * wire/dojo/dom
  * wire/dojo/dijit
  * wire/dojo/events
  * wire/dojo/pubsub
  * wire/dojo/store