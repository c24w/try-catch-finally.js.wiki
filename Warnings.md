---

Catching precedence
===================

Error will be caught by:
* value; then
* constructor name; then
* constructor function.

Examples where error is caught by value:

``` javascript
try(function () {
  throw 'String';
})
.catch('String', function (e) {
  console.log('Caught: ' + e);
});

_try(function () {
  throw Object;
})
.catch(Object, function (e) {
  console.log('Caught: ' + e);
});
```

Catch by constructor name
=========================

[REVIEW THIS - Object.prototype.toString.call(new TypeError()) -> 'Error'!]

Unlike catching by constructor function, catching by constructor name doesn't honour inheritance.

For example:

``` javascript
_try(function () {
  throw TypeError('My error');
})
.catch('Error', function (e) {
  console.log('Caught by constructor name: ' + e);
})
.catch(Error, function (e) {
  console.log('Caught by constructor function: ' + e);
});
```

Errors are swallowed
====================

**Any error thrown in the try block is swallowed by this library.**

An indiscriminate `catch` ensures all errors are handled:

``` javascript
try(function () {
  throw new Error('kaboom');
})
.catch(String, function (e) {
  // Catch doesn't apply
})
.catch(function (e) {
  // Handle any unhandled error
});
```

Alternatively, a `finally` block will cause any swallowed error to be re-thrown:

``` javascript
try(function () {
  throw new Error('kaboom');
})
.catch(String, function (e) {
  // Catch doesn't apply
})
.finally(function () {
  // Error is re-thrown
});
```