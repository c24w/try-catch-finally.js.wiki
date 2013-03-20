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

.finally ( _doAfter_ )

* function to execute after all try/catch behaviour, irrespective of any outcomes.



_error_ (optional)
* if not defined - catch indiscriminately.
* if defined - catch by (in order of precedence):
 * `Object` _value_ - error; or
 * `String` _name_ - error constructor name; or
 * `Function` - any ancestral constructor of error.

`Function` _catchCallback_ - executed if the defined error (if any) is caught, with the caught error as the only argument.

`Function` _finallyCallback_ - always executed after the try/catch, irrespective of any handled exceptions.



**finally**

`.finally` can be fluently chained to the try or catch, zero or one times.  It takes a function as its argument, containing the code to execute regardless of the outcome of the try or any catches (finally block).  Nothing can be chained to the finally.


Notes
=====

* as per normal try/catch behaviour, the most specific error to be caught must appear first.

Fluent Chaining
===============

`c24w.try` _chainable_ `;`

_chainable_ &rarr; _catch_ | _finally_ | ε

_catch_ &rarr; `.catch( [ Object error, ] Function catchCallback )` _chainable_

_finally_ &rarr; `.finally( Function finallyCallback )`