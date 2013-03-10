---
`try`, `catch`, `finally` Pattern
=================================

* `try` - code that could throw an exception.
* `catch` - code to handle an exception.
* `finally` - code that will always be executed.


_Regex-ish_ Definition
======================

	c24w.try( Function tryBlock )
		[ .catch( [ Object error, ] Function catchCallback ) ]*
		[ .finally( Function finallyCallback ) ]?
	;

`Function` _tryBlock_ - code to execute inside the try block.

`Object` _error_ - error to catch; catches all errors if not defined.

`Function` _catchCallback_ - executed if the defined error (if any) is caught, with the caught error as the only argument.

`Function` _finallyCallback_ - always executed after the try/catch, irrespective of any handled exceptions.


_Grammar-ish_ Definition
========================

`c24w.try` _chainable_ `;`

_chainable_ → _catch_ | _finally_ | ε

_catch_ → `.catch( [ Object error, ] Function catchCallback )` _chainable_

_finally_ → `.finally( Function finallyCallback )`


_Plain Engl-ish_ Definition
============================

**try**

`c24w.try` takes a function as its argument, containing the code to execute which may throw errors (the try block).  This argument function receives no arguments when called.

**catch**

`.catch` can be fluently chained to the try, zero or more times, taking one or two arguments:
* a constructor function or a string, identifying the type of error to be caught (optional); and/or
* a callback function which receives the first error caught (if any) as its only argument.  If the first argument exists: the error will be of this type (bearing in mind any [quirks](./Examples-&-Quirks)); otherwise, the error will be of any type.

**finally*

`.finally` can be fluently chained to the try or catch, zero or one times.  It takes a function as its argument, containing the code to execute regardless of the outcome of the try or any catches (finally block).  Nothing can be chained to the finally.


Notes
=====

* as per normal try/catch behaviour, the most specific error to be caught must appear first.