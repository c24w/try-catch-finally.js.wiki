---
# _Regexy_ Definition

	c24w.try( Function tryBlock )
		[ .catch( [ Object error, ] Function catchCallback ) ]*
		[ .finally( Function finallyCallback ) ]?
	;

`Function` `tryBlock` - code to execute inside the try block.

`Object` `error` - error to catch; catches all errors if not defined.

`Function` `catchCallback` - executed if the defined error (if any) is caught, with the caught error as the only argument.

`Function` `finallyCallback` - always executed after the try/catch, irrespective of any handled exceptions.

# _Grammary_ Definition

`c24w.try``func``;`

`func` → `catchFunc` | `finallyFunc` | _empty_

`catchFunc` → `.catch( [ Object error, ] Function catchCallback )` `func`

`finallyFunc` → `.finally( Function finallyCallback )`

---

Note: as with normal try/catch behaviour, the most specific error to be caught must appear first.