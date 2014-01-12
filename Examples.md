---

Catching explicitly
-------------------

	try(function () {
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
-------------------

	try(function () {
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