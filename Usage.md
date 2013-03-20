---
Fluent Chaining
===============

`c24w.try(...)` _chainable_ `;`

_chainable_ &rarr; _catch_ | _finally_ | ε

_catch_ &rarr; `.catch(...)` _chainable_

_finally_ &rarr; `.finally(...)`



Definitions
===========

__try__

c24w.try ( _tryBlock_ )
* _tryBlock_ - function to execute (which may throw errors).



__catch__

.catch ( _error_, _handleError_ )

* _error_ (optional) - identifies error to catch.

	_error_ &rarr; _value_ | _name_ | _constructor_ | ε

	_value_ &rarr; primitive

	_name_ &rarr; string

	_constructor_ &rarr; function

When not defined (ε), the catch is indiscriminate and will catch any error.

* _handleError_ - function to execute if an error is caught, receiving the error as its argument.

Bear in mind any [quirks](./Examples-&-Quirks).



__finally__

.finally ( _doLast_ )

* _doLast_ - function to execute after all try/catch behaviour.




Notes
=====

* as per normal try/catch behaviour, the most specific error to be caught must appear first.