---
_Regex-ish_ Definition
======================

`*` - preceding _token_ can exist zero or more times.

`?` - preceding _token_ is optional.

	c24w.try(tryBlock)
		.catch(error?, catchCallback)*
		.finally(finallyCallback)?
	;

_tryBlock_ &rarr; `Function`.

_error_ (optional)
* if not defined - catch indiscriminately.
* if defined - catch by (in order of precedence):
 * `Object` _value_ - error; or
 * `String` _name_ - error constructor name; or
 * `Function` - any ancestral constructor of error.

`Function` _catchCallback_ - executed if the defined error (if any) is caught, with the caught error as the only argument.

`Function` _finallyCallback_ - always executed after the try/catch, irrespective of any handled exceptions.


_Grammar-ish_ Definition
========================

`c24w.try` _chainable_ `;`

_chainable_ &rarr; _catch_ | _finally_ | ε

_catch_ &rarr; `.catch( [ Object error, ] Function catchCallback )` _chainable_

_finally_ &rarr; `.finally( Function finallyCallback )`


_Plain Engl-ish_ Definition
============================

**try**

`c24w.try` takes a function as its argument, containing the code to execute which may throw errors (the try block).  This argument function receives no arguments when called.

**catch**

`.catch` can be fluently chained to the try, zero or more times, taking one or two arguments:
* first argument (optional) - value (object), name (string) or constructor (function), identifying the error to catch; and/or
* second argument - a callback function which receives the caught error as its argument, only executed if the first argument:
 * is defined and corresponds to the error; or
 * is not defined
(bearing in mind any [quirks](./Examples-&-Quirks)).

**finally**

`.finally` can be fluently chained to the try or catch, zero or one times.  It takes a function as its argument, containing the code to execute regardless of the outcome of the try or any catches (finally block).  Nothing can be chained to the finally.


Notes
=====

* as per normal try/catch behaviour, the most specific error to be caught must appear first.