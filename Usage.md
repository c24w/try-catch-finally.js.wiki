__Conventions__

Some descriptions use a [grammar-like syntax][], where:

* _italicised_ text represents a non-terminal symbol
* `monospaced` text represents code
* pipes denote choice
* &#949; is the empty string terminal symbol

Also:
* an argument and its type are defined using:
	* _**identifier**_ `<Type>` - [ _optional_ flag ] description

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

* _**error**_ `<primitive>`|`<String>`|`<Function>` - _optional_ error to catch.

	Ways to catch (in order of precedence):

	* `primitive` - Exact Object value

	* `String` - Object type by name

	* `Function` - Object type by constructor function

	Note:
	* when _error_ is not defined (&#949;), the catch is indiscriminate and will catch any error.
	* ambiguity between catching:
		* the value 'String'; and
		* the type 'String' by name.

		(value takes precedence)

<p></p>

* _**handleError**_ `<Function>` - executed if an error is caught, with the error as its argument.

Bear in mind any [quirks](./Examples-&-Quirks).


### .finally ( _doLast_ )

* _**doLast**_ - function to execute after all try/catch behaviour.

Notes
=====

* as per normal try/catch behaviour, the most specific error to be caught must appear first.

[grammar-like syntax]: http://en.wikipedia.org/wiki/Production_(computer_science)#Grammar_generation