---

Catching precedence
===================

Error will be caught by:
* value; then
* constructor name; then
* constructor function.

Examples where error is caught by value:

	_try(function () {
		throw 'String';
	})
	.catch('String', function (e) {});

	_try(function () {
		throw Object;
	})
	.catch(Object, function (e) {});

Examples


Catch by constructor name
=========================

[REVIEW THIS - Object.prototype.toString.call(new TypeError()) -> 'Error'!]

Unlike catching by constructor function, catching by constructor name doesn't honour inheritance.

For example:

	_try(function () {
		throw TypeError('My error');
	})
	.catch('Error', function (e) {
		console.log('Inheritance not honoured and this never outputs');
	})
	.catch(Error, function (e) {
		console.log('Inheritance honoured - caught: ' + e);
	});


All errors are consumed
=======================

Any thrown error is consumed.  If no catches are defined or correspond to the thrown error, the error will remain silently consumed, unless a _finally_ is used, causing it to be re-thrown.

Example where the Error is silently consumed and not re-thrown:

	_try(function () {
		throw new Error('error message');
	})
	.catch(String, function (e) {
		console.log('Caught String: ' + e);
	});

Example where the Error is re-thrown and remains uncaught:

	_try(function () {
		throw new Error('error message');
	})
	.catch(String, function (e) {
		console.log('Caught String: ' + e);
	})
	.finally(function () {
		console.log('Error is thrown; consumed; not caught; re-thrown');
	});