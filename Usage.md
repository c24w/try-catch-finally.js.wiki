---
Fluent Chaining
===============

* _italicised_ text references a rule
	* rule definition: _identifier_ &rarr; options | delimited | with | pipes
* `monospaced` text represents code, pseudo-code or a JavaScript type.
* &#949; is the terminal symbol (empty string)

| Grammatically | Visually |
|:--------------|:---------|
| <p>_start_ &rarr; `c24w.try(`...`)` _chainable_ `;`</p><p>_chainable_ &rarr; _catch_ &#124; _finally_ &#124; &#949;</p><p>_catch_ &rarr; `.catch(`...`)` _chainable_</p><p>_finally_ &rarr; `.finally(`...`)`</p>|`c24w.try(` ... `)` &larr; start with this<br>`.catch(` ... `)` &larr; chain zero or more of these<br>`.catch(` ... `)` &larr; like this<br>`.catch(` ... `)` &larr; and this<br>`.finally(` ... `)`&larr; optionally end the chain with this<br>`;` &larr; semicolon |


Definitions
===========

### c24w.try ( _tryBlock_ )
* _tryBlock_ `<Function>` - code which may throw errors.


### .catch ( _error_, _handleError_ )

* _error_ (optional) `<Function>`/`<primitive>`/`<String>` - error to catch.

	* _italicised_ text references a rule
		* rule definition: _identifier_ &rarr; options | delimited | with | pipes
	* `monospaced` text represents a code placeholder
	* &#949; is the terminal symbol (empty string)

	_error_ &rarr; _value_ | _name_ | _constructor_ | &#949;

	_value_ &rarr; `undefined` | `null` | <em>`String`</em> | <em>`Number`</em> | <em>`Boolean`</em>

	_name_ &rarr; _`String`_

	_constructor_ &rarr; <em>`Function`</em>

	__Note:__
	* when _error_ is not defined (&#949;), the catch is indiscriminate and will catch any error.
	* ambiguity between:
		* _value_ &rarr; <em>`String`</em>
		* _name_ &rarr; <em>`String`</em>

		(value takes precedence)

<p></p>

* _handleError_ `<Function>` - executed if an error is caught, with the error as its argument.

Bear in mind any [quirks](./Examples-&-Quirks).


### .finally ( _doLast_ )

* _doLast_ - function to execute after all try/catch behaviour.

Notes
=====

* as per normal try/catch behaviour, the most specific error to be caught must appear first.