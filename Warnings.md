---
All errors are consumed
=======================

Due to the implementation, any thrown error is consumed.  If no catches are defined or correspond to the thrown error, the error will remain silently consumed, unless a _finally_ is used, causing it to be re-thrown and uncaught.

In the following code, the Error is silently consumed and not re-thrown.

	_try(function () {
		throw new Error('error message');
	})
	.catch(String, function (e) {
		console.log('Caught String: ' + e);
	});

Whereas in the following code, the Error is re-thrown and remains uncaught.

	_try(function () {
		throw new Error('error message');
	})
	.catch(String, function (e) {
		console.log('Caught String: ' + e);
	})
	.finally(function () {
		console.log('Error is thrown; consumed; not caught; re-thrown');
	});