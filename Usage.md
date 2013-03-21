---
Fluent Chaining
===============

_rule_ &rarr;

* `monospaced` text represents actual or pseudo code
* _italicised_ text represents a rule identifier
* &#949; represents the empty string, i.e. terminates the chain

| Grammatically                                        | Visually
|:-----------------------------------------------------|:-----------------------------|
| <p>_start_ &rarr; `c24w.try(`...`)` _chainable_ `;`</p><p>_chainable_ &rarr; _catch_ &#124; _finally_ &#124; &#949;</p><p>_catch_ &rarr; `.catch(`...`)` _chainable_</p><p>_finally_ &rarr; `.finally(`...`)`</p>|`c24w.try(` ... `)`<br>`.catch(` ... `)` &larr; optional and can be used any number of times<br>`.catch(` ... `)` &larr; like this<br>`.catch(` ... `)` &larr; and this<br>`.finally(` ... `);`  &larr; optional and can only be at the end of the chain |


Definitions
===========

### c24w.try ( _tryBlock_ )
* _tryBlock_ - function to execute (which may throw errors).


### .catch ( _error_, _handleError_ )

* _error_ (optional) - identifies error to catch.

	_error_ &rarr; _value_ | _name_ | _constructor_ | &#949;

	_value_ &rarr; primitive

	_name_ &rarr; string

	_constructor_ &rarr; function

When not defined (ε), the catch is indiscriminate and will catch any error.

_handleError_ - function to execute if an error is caught, receiving the error as its argument.

Bear in mind any [quirks](./Examples-&-Quirks).


### .finally ( _doLast_ )

* _doLast_ - function to execute after all try/catch behaviour.

Notes
=====

* as per normal try/catch behaviour, the most specific error to be caught must appear first.