# Approaches

## Interface
* define `Erector` class
* create `IErector` interface as function and properties
	* e.g. `{ (strings, exps): Statement; raw: Raw... }`
  * **deal breaker:** `IErector` interface must repeat function signatures from `Erector` class
* assign `erector: IErector` using `Object.assign(fn, properties)`
	* set properties to `Erector.*`
* export assignment of `erector.*` to const `*` in the main module

## Namespace
* functions defined in `erector` namespace as constants
* `erector` function defined as a template tag function
* re-exported with assignment of `erector.*` to const `*` in main module
* pros
	* only one signature/definition per function and one extra assignment
	* `erector.*` functions have `this`
* cons
	* `erector.if` cannot be defined *
		* cannot defined `if` on erector in namespace
		* cannot export `_if as if` from namespace
		* \* - can modify erector namespace in main module