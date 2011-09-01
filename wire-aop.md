wire/aop
--------

This plugin lets you apply [AOP](http://en.wikipedia.org/wiki/Aspect-oriented_programming) techniques like decorators, introductions (mixins), and [pointcut-based advice](http://en.wikipedia.org/wiki/Aspect-oriented_programming#Terminology) aspects to components during the wiring process.

Options
=======

```javascript
{
	module: 'wire/debug',
	
	// aspects
	// Array of aspects to apply during wiring
	aspects: [
		// Can reference aspects declared later in the wire spec
		'refToAspect1',
		'refToAspect2',
		// Or pointcuts can be declared explicitly
		{
			// pointcut can be Array of Strings, RegExp, or String ref
			// name of pointcut declared later in the wire spec
			pointcut: ['aMethodNameToAdvise', 'anotherMethodNameToAdvise'],
			// Reference to advice declared later in the wire spec
			advice: 'refToAdvice'
		}
		// ... more aspects ...
	]
}
```

Decorators
==========

Decorators allow you to apply a standard decorator pattern explicitly to components in the wire spec.

*More coming soon*

Introductions
=============

Introductions allow you to mixin functionality to components in the wire spec.

*More coming soon*

Advice
======

*More coming soon*

Pointcut-based Advice
=====================

*More coming soon*
