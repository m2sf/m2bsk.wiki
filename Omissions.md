The Bootstrap Kernel (BSK) subset omits the following features:

* re-export suffix in import directive
* `GENLIB` directive to invoke external template engine
* Immutable Type definition/declaration
* multi-dimensional array type definition/declaration
* Opaque fields in record type definition
* Coroutine types and coroutine support
* initialisation for immutable instances in `NEW` statement
* `RETAIN` statement
* `YIELD` statement
* `BY` in structured values
* `BLUEPRINT` compilation unit
* binding of library procedures to built-in syntax
* various built-in entities used only in combination with binding
* built-in module `ATOMIC` and various procedures in module `UNSAFE`
* all language defined pragmas except foreign function interfacing