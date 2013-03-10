---
_Regexy_ Definition
===================

	c24w.try( Function tryBlock )
		[ .catch( [ Object error, ] Function catchCallback ) ]*
		[ .finally( Function finallyCallback ) ]?
	;

`Function` `tryBlock` - code to execute inside the try block.

`Object` `error` - error to catch; catches all errors if not defined.

`Function` `catchCallback` - executed if the defined error (if any) is caught, with the caught error as the only argument.

`Function` `finallyCallback` - always executed after the try/catch, irrespective of any handled exceptions.


_Grammary_ Definition
=====================

`c24w.try` _func_ `;`

_func_ → _catchFunc_ | _finallyFunc_ | ε

_catchFunc_ → `.catch( [ Object error, ] Function catchCallback )` _func_

_finallyFunc_ → `.finally( Function finallyCallback )`


Plain English
=============

`c24w.try` takes a function as its argument, containing the code to execute which may throw errors (the try block).

`.catch` can be fluently chained to this, zero or more times, taking one or two arguments:
* a constructor function or a string, identifying the type of error to be caught (optional); and/or
* a callback function which receives the first error caught (if any) as its only argument.  The error will correspond to the type of the first argument (bearing in mind any [quirks](./wiki/Examples-&-Quirks))


Notes
=====

* as per normal try/catch behaviour, the most specific error to be caught must appear first.