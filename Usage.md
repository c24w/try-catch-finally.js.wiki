__Conventions__

Some descriptions use a [grammar-like syntax][], where:

* _italicised_ text represents a non-terminal symbol
* `monospaced` text represents code
* pipes denote choice
* &#949; is the empty string terminal symbol

Fluent Chaining
===============

| Grammatically | Visually |
|:--------------|:---------|
| <p>_start_ &rarr; `c24w.try(`...`)` _chainable_ `;`</p><p>_chainable_ &rarr; _catch_ &#124; _finally_ &#124; &#949;</p><p>_catch_ &rarr; `.catch(`...`)` _chainable_</p><p>_finally_ &rarr; `.finally(`...`)`</p>|`c24w.try(` ... `)` &larr; start with this<br>`.catch(` ... `)` &larr; chain zero or more of these<br>`.catch(` ... `)` &larr; like this<br>`.catch(` ... `)` &larr; and this<br>`.finally(` ... `)`&larr; optionally end the chain with this<br>`;` &larr; semicolon |


Definitions
===========

### c24w.try ( _tryBlock_ )
* _**tryBlock**_ `<Function>` - code which may throw errors.


### .catch ( _error_, _handleError_ )
* _**error**_ (optional)
	* [`<primitive>`]("javascript:;" "undefined | null | String | Number | Boolean") - exact value
	* `<String>` - type by name
	* `<Function>` - type by constructor function
	* _not defined_ - type by constructor function

	Note:
	* when _error_ is not defined, the catch is indiscriminate and will catch any error.
	* ambiguity between catching:
		* the value 'String'; and
		* the type 'String' by name.

		(value takes precedence)

<p></p>

* _**handleError**_ `<Function>` - executed if a corresponding error is caught, with the error as its argument.

Bear in mind any [quirks](./Examples-&-Quirks).


### .finally ( _doLast_ )

* _**doLast**_ `<Function>` - executed after all try/catch behaviour, with no arguments.

Notes
=====

* as per normal try/catch behaviour, the most specific error to be caught must appear first.

[grammar-like syntax]: http://en.wikipedia.org/wiki/Production_(computer_science)#Grammar_generation