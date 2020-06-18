# Terms of Reference #

*This section belongs to the Language Description but Github's Wiki Software SUCKS SO BADLY
that it is unable to render it all contiguously. A perfect example what happens when using
inadequate inefficient egg-laying-woolmilk-sow languages like Python.*

### Allocation Size ###

The *allocation size* of a type *T*, denoted as **tsize** *T* is the size of the memory required to allocate an instance of&nbsp;*T*. It is measured in units of 8 bits called octets.


### Capacity ###

The *capacity* of a collection *c* is the maximal number of values that can be stored in *c*. Its value is determined by the type of of *c*. Its definition is
* **capacity** *c* = **tlimit** *T* where *T* is the type of *c*.

The *capacity* of a ***pass-by-value*** open array parameter *p<sub>val</sub>* is equivalent to the [[cardinality|Language-Description#cardinality]] or [[value count|Language-Description#value-count]] of the collection passed to *p<sub>val</sub>*. Its definition is
* **capacity** *p<sub>val</sub>* = **count** *c* where *c* is the collection passed to *p<sub>val</sub>*.

The *capacity* of a ***pass-by-reference*** open array parameter *p<sub>ref</sub>* is equivalent to the capacity of the collection passed to *p<sub>ref</sub>*. Its definition is
* **capacity** *p<sub>ref</sub>* = **capacity** *c* where *c* is the collection passed to *p<sub>ref</sub>*.


### Capacity Limit ###

The *capacity limit* of a collection type *T*, denoted as **tlimit** *T* is the maximum number of items that an instance of *T* can store. A capacity limit of zero indicates that the collection type does not impose any hard limit.


### Cardinality ###

In mathematics, the *cardinality* of a set *A*, denoted as |*A*| or **card** *A* is a measure of the number of elements in *A*. In this specification, the definition is extended to include collections, open array parameters and variadic argument lists.
* the cardinality of a collection *c* is the number of components stored in *c*
* the cardinality of an open array parameter *p* is that of of the collection passed in *p*
* the cardinality of a variadic argument list *v* is the number of arguments passed in *v*


### Compatibility ###

*Compatibility* is a property that determines whether one entity may be assigned to, copied to, passed to or used in an expression with another entity.

* a literal is *fully compatible* with type *T* if it is assignment, copy, by&#8209;value and by&#8209;reference passing compatible to and expression compatible with type&nbsp;*T*
* type *T*<sub>*1*</sub> is *fully compatible* with type *T*<sub>*2*</sub> if it is assignment, copy, by&#8209;value and by&#8209;reference passing compatible to and expression compatible with type&nbsp;*T*<sub>*2*</sub>


### Compatibility, Assignment ###

*Assignment compatibility* is a property that determines whether one entity may be assigned to another entity.

* a literal is *assignment compatible* to type *T* if it may be assigned to a value of type&nbsp;*T*
* type *T*<sub>*1*</sub> is *assignment compatible* to type *T*<sub>*2*</sub> if an R&#8209;value of type&nbsp;*T*<sub>*1*</sub> may be assigned to an L&#8209;value of type&nbsp;*T*<sub>*2*</sub>


### Compatibility, Copy ###

*Copy compatibility* is a property that determines whether one entity may be copied to another entity.

* a literal is *copy compatible* to type *T* if it may be copied to a value of type&nbsp;*T*
* type *T*<sub>*1*</sub> is *copy compatible* to type *T*<sub>*2*</sub> if an R&#8209;value of type&nbsp;*T*<sub>*1*</sub> may be copied to an L&#8209;value of type&nbsp;*T*<sub>*2*</sub>


### Compatibility, Passing ###

Parameter *passing compatibility* is a property that determines whether an entity may be passed to a formal parameter.

* a literal is *by-value passing compatible* to type *T* if it may be passed to a formal by&#8209;value parameter of type&nbsp;*T*
* a literal is *by-reference passing compatible* to type *T* if it may be passed to a formal `CONST`&nbsp;parameter of type *T*
* type *T*<sub>*1*</sub> is *by-value passing compatible* to type *T*<sub>*2*</sub> if a value of type&nbsp;*T*<sub>*1*</sub> may be passed to a formal by&#8209;value parameter of type&nbsp;*T*<sub>*2*</sub>
* type *T*<sub>*1*</sub> is *by-reference passing compatible* to type *T*<sub>*2*</sub> if a value of type&nbsp;*T*<sub>*1*</sub> may be passed to a formal by&#8209;reference parameter of type&nbsp;*T*<sub>*2*</sub>


### Compatibility, Expression ###

*Expression compatibility* is a property that determines whether an entity may be used together with another entity as operands in a binary expression.

* a literal is *expression compatible* to type *T* in respect of operation&nbsp;*M* if it may be used together with a value of type&nbsp;*T* as the operands in a binary expression with any operator representing operation&nbsp;*M*
* types *T*<sub>*1*</sub> and *T*<sub>*2*</sub> are *expression compatible* in respect of operation&nbsp;*M* if a value of type&nbsp;*T*<sub>*1*</sub> and a value of type&nbsp;*T*<sub>*2*</sub> may be used together as the operands in a binary expression with any operator representing operation&nbsp;*M*


### Constant Expression ###

A constant expression is an expression that is computable at compile time. A constant expression does not reference any variables nor invoke any library functions.


### Fractional Part ###

The *fractional part* of a real number *x* is the value that represents the digits of *x* after the decimal point if *x* was to be written out in decimal notation without an exponent.

Its definition is
* **frac** *x* = *x* - **int** *x*


### Integral Part ###

The *integral part* of a real number *x* is the value that represents the digits of *x* before the decimal point if *x* was to be written out in decimal notation without an exponent.

Its definition is
* **int** *x* = **sgn** *x* &middot; **entier** **abs** *x*


### Largest Integer or Entier ###

The *entier* value of a real number *x* is the largest integer less than *x*. Its definition is
* **entier** *x* = **max** *i* for *i* &in; { &#8484; | i < x }


### Length ###

The *length* of a character string *s* is the number of characters stored in *s* excluding its NUL terminator. Its definition is
* **length** *s* = **min** *n* for *n* &in; { &#8469; | *s*<sub>*n*</sub> = ASCII.NUL }

The *length* of an octet sequence *s* is the allocation size of the actual parameter *p* passed in to a formal parameter of type octet sequence. Its definition is
* **length** *s* = **tsize** *p* where *p* **passed-to** *s*


### Number Sets ###

In this specification abstract number sets are defined as follows:
* the set of the abstract natural numbers ℕ = { 0, 1, 2, 3, ... &infin; }
* the set of the abstract ordinal numbers 𝕆 = { 0, 1, 2, 3, ..., ω, ω+1, ω+2, ... }
* the set of the abstract whole numbers ℤ = { -&infin; ... -3, -2, -1, 0, 1, 2, 3, ... +&infin; }


### Odd Value ###

The *odd* value of a whole number *i* indicates whether *i* is odd. Its definition is
* **odd** *i* = ***true*** for *i* &in; { &#8484; | **abs** *i* **mod** 2 = 1 }
* **odd** *i* = ***false*** for *i* &in; { &#8484; | **abs** *i* **mod** 2 = 0 }

### Signum Value ###

The *signum* or ***sgn*** value of a signed number *x* indicates the sign of *x*. Its definition is
* **sgn** *x* = 1 for *x* &in; { &#8477; | *x* > 0 }
* **sgn** *x* = 0 for *x* &in; { &#8477; | *x* = 0 }
* **sgn** *x* = -1 for *x* &in; { &#8477; | *x* < 0 }


### Type, Any ###

A *type* is a classification of storage units defined by a set of three properties: storage representation, value range and semantics.

The set of all types is denoted *T*<sub>*any*</sub>.


### Type, Builtin ###

A *builtin type* is a type that is built into the language, that is, either a predefined type or a type provided by builtin module `UNSAFE`.

The set of all builtin types is denoted *T*<sub>*builtin*</sub>.


### Type, Countable ###

A *countable type* is a type that represents a set of values with a 1:1 correspondence to the first *m* ordinal numbers 𝕆 where *m* &in; 𝕆.
* **countable** *T* if &exist; *f* : *T* &rarr; 𝕆;

The set of all countable types is denoted *T*<sub>*countable*</sub>.
* &forall; **countable** *T*, *T* &in; *T*<sub>*countable*</sub>


### Type, Enumerated ###

An *enumerated type* is a type that represents a finite ordered set of identifiers.
* **enumerated** *T* if &forall; *e* &in; { *T* | **identifier** *e* } &and; &exist; *f* : *T* &rarr; &#8469;

The set of all enumerated types is denoted *T*<sub>*enum*</sub>.
* &forall; **enumerated** *T*, *T* &in; *T*<sub>*enum*</sub>


### Type, Machine ###

A *machine type* is a type that represents storage units that precisely match the storage units of the target architecture and have modular arithmetic semantics.

The set of all machine types is denoted *T*<sub>*machine*</sub>.


### Type, Signed ###

A *signed type* is a numeric type that represents both positive and negative scalar numeric values..
* **signed** *T* if &exist; *x*, *y* &in; { *T* | *x* < 0 &and; *y* > 0 }

The set of all signed types is denoted *T*<sub>*signed*</sub>.
* &forall; **signed** *T*, *T* &in; *T*<sub>*signed*</sub>


### Type, Unsigned ###

An *unsigned type* is a numeric type that represents non-negative scalar numeric values.
* **unsigned** *T* if &forall; *x* &in; { *T* | *x* &ge; 0 }

The set of all unsigned types is denoted *T*<sub>*unsigned*</sub>.
* &forall; **unsigned** *T*, *T* &in; *T*<sub>*unsigned*</sub>


### Type, Whole Number ###

A *whole number type* is a numeric type that represents a subset of the set of integers &#8484;.
* **whole** *T* if &forall; *n* &in; { *T* | *n* &in; &#8484; }

The set of all whole number types is denoted *T*<sub>*whole*</sub>.
* &forall; **whole** *T*, *T* &in; *T*<sub>*whole*</sub>


### Type, Real Number ###

A *real number type* is a numeric type that represents a subset of the set of real numbers &#8477;.
* **real** *T* if &forall; *r* &in; { *T* | *r* &in; &#8477; }

The set of all real number types is denoted *T*<sub>*real*</sub>.
* &forall; **real** *T*, *T* &in; *T*<sub>*real*</sub>


### Type, Cardinal ###

A *cardinal type* is a numeric type that represents a subset of the unsigned whole numbers &#8484;&#8314;.
* **cardinal** *T* if **unsigned** *T* &and; **whole** *T*

The set of all cardinal types is denoted *T*<sub>*cardinal*</sub>.
* &forall; **cardinal** *T*, *T* &in; *T*<sub>*cardinal*</sub>


### Type, Integer ###

An *integer type* is a numeric type that represents a subset of the signed whole numbers &#8484;.
* **integer** *T* if **signed** *T* &and; **whole** *T*

The set of all integer types is denoted *T*<sub>*integer*</sub>.
* &forall; **integer** *T*, *T* &in; *T*<sub>*integer*</sub>


### Type, Scalar ###

A *scalar type* is a numeric type that represents scalar values.

The set of all scalar types is denoted *T*<sub>*scalar*</sub>.


### Type, Collection ###

A *collection type* represents n-tuples of an arbitrary component type, where *n* is bounded by its capacity.

The set of all collection types is denoted *T*<sub>*collection*</sub>.


### Type, Array ###

An *array type* is an ordered collection type whose components are mapped to the set of the first *m* ordinal numbers 𝕆 where *m* is the [[capacity limit|Language-Description#capacity-limit]] of the array type.

The set of all array types is denoted *T*<sub>*array*</sub>.


### Type, String ###

An *string type* is an array type whose components are characters.

The set of all string types is denoted *T*<sub>*string*</sub>.


### Type, Record ###

The set of all record types is denoted *T*<sub>*record*</sub>.


### Type, Extensible Record ###

The set of all extensible record types is denoted *T*<sub>*extrec*</sub>.


### Type, Extensible Record Pointer ###

The set of all extensible record pointer types is denoted *T*<sub>*recptr*</sub>.

* *T*<sub>*recptr*</sub> = { *T* &in; *T*<sub>*pointer*</sub> &#8726; *T*<sub>*opaque*</sub> | **target-type** *T* &in; *T*<sub>*extrec*</sub> }


### Type, Opaque ###

The set of all opaque types is denoted *T*<sub>*opaque*</sub>.


### Type, Open Array ###

An *open array type* is a formal array type whose capacity is indeterminate at compile time.

The set of all open array types is denoted *T*<sub>*openarray*</sub>.


### Type, Variadic Parameter List ###

A *variadic parameter list* is a formal collection type whose cardinality is indeterminate at compile time.

The set of all variadic parameter lists is denoted *T*<sub>*arglist*</sub>.


### Value Count ###

The *value count* of an entity *e* is synonym with the [[cardinality|Language-Description#cardinality]] of *e*. Its definition is
* **count** *e* &equiv; **card** *e*, where **card** *e* is the cardinality of entity *e*


### Wirthian Macro ###

A *Wirthian macro* is a built-in syntactic entity whose occurrence is replaced with an appropriate library call, possibly filling in omitted arguments. The macro may be a statement or a built-in procedure or function. The mapped-to library must be explicitly imported.

Wirthian macros allow more convenient syntax than ordinary library calls and make a facility such as memory management or I/O&nbsp;appear to be built into the language even though it is actually provided by a library. Classic examples of Wirthian macros are procedures `NEW` and `DISPOSE` in earlier versions of Modula-2.