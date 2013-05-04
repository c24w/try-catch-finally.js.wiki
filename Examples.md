*Setup*

AMD:

	require(['try-catch-finally'], function (_try) { /* examples go here */ } );

Namespaced:

	var _try = c24w.try; // where c24w is a property of the global object

Catching explicitly
==================

	_try(function () {
		throw 'My error';
	})
	.catch(Error, function (e) {
		console.log('Caught Error: ' + e);
	})
	.catch(String, function (e) {
		console.log('Caught String: ' + e);
	})
	.catch(function (e) {
		console.log('Caught other: ' + e);
	})
	.finally(function () {
		console.log('Error was caught explicitly');
	});

Catching implicitly
===================

	_try(function () {
		throw new Error('My error');
	})
	.catch(Number, function (e) {
		console.log('Caught Number: ' + e);
	})
	.catch(String, function (e) {
		console.log('Caught String: ' + e);
	})
	.catch(function (e) {
		console.log('Caught other: ' + e);
	})
	.finally(function () {
		console.log('Error was caught implicitly');
	});