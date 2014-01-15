---

Set-up
======

### Standalone

	<script type="text/javascript" src="try-catch-finally.js"></script>

	console.log(typeof window.try) // -> function
	console.log(typeof window._try) // -> function

### [AMD][]

	define(['try-catch-finally'], function (_try) {
		console.log(typeof _try); // -> function
	});


[AMD]: https://github.com/amdjs/amdjs-api/wiki/AMD