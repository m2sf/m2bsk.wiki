# Predefined Identifiers #

Predefined identifiers are language defined and built-in. They are pervasive, that is, they are visible in every scope without import. Pervasive identifiers do not have qualified names and are always referenced unqualified. Unlike earlier versions of Modula-2, pervasive identifiers are now reserved and may not be redefined.

The following identifiers are predefined:

[`NIL`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#nil),
[`TRUE`](https://https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#false-and-true),
[`FALSE`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#false-and-true),
[`BOOLEAN`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#boolean),
[`OCTET`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#octet),
[`CHAR`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#char),
[`UNICHAR`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#unichar),
[`CARDINAL`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#cardinal),
[`LONGCARD`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#longcard),
[`INTEGER`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#integer),
[`LONGINT`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#longint),
[`REAL`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#real),
[`LONGREAL`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#longreal),
[`APPEND`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#append),
[`INSERT`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#insert),
[`REMOVE`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#remove),
[`CHR`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#chr),
[`UCHR`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#uchr),
[`COLLATION`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#collation),
[`ORD`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#ord),
[`ODD`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#odd),
[`ABS`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#abs),
[`SGN`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#sgn),
[`MIN`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#min),
[`MAX`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#max),
[`FLOG2`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#flog2),
[`POW2`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#pow2),
[`INT`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#int),
[`FRAC`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#frac),
[`PRED`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#pred),
[`SUCC`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#succ),
[`PTR`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#ptr),
[`CAPACITY`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#capacity),
[`COUNT`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#count),
[`LENGTH`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#length),
[`FIRST`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#first),
[`LAST`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#last),
[`PREV`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#prev),
[`NEXT`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#next),
[`TERMINATED`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#terminated),
[`TMIN`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#tmin),
[`TMAX`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#tmax),
[`TSIZE`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#tsize),
[`TLIMIT`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#tlimit);


## Predefined Constants ##

### NIL ###

Identifier `NIL` represents an invalid pointer or address value. It is per definition compatible with any pointer type, including all opaque pointer types and all procedure types.


### TRUE and FALSE ###

Identifiers `TRUE` and `FALSE` represent the values of type `BOOLEAN`.


## Predefined Types ##

### BOOLEAN ###

Type `BOOLEAN` is an [[enumerated type|Language-Description#type-enumerated]]. It represents logical truth values used in boolean expressions. It is defined as

```Modula-2
TYPE BOOLEAN = ( FALSE, TRUE );
```
The order is significant. `ORD(FALSE)` is always zero, `ORD(TRUE)` is always one.


### OCTET ###

Type `OCTET` is a [[cardinal type|Language-Description#type-cardinal]].

It represents the smallest addressable unit which is per definition 8 bits.

Its value range is always `[0..255]`.

Whole number literals are compatible with type `OCTET`.


### CHAR ###

Type `CHAR` is a [[countable type|Language-Description#type-countable]].

It represents the 7-bit character codes of [ISO 646](https://en.wikipedia.org/wiki/ISO/IEC_646) (aka ASCII).

Its value range is always `[0u0..0u7F]`.

Quoted literals of exactly one ISO 646 code point are compatible with type `CHAR`.


### UNICHAR ###

Type `UNICHAR` represents the 32-bit character codes of [ISO 10646](https://en.wikipedia.org/wiki/Universal_Coded_Character_Set) UCS-4.

Its value range is `[0u0..0u10FFFF]`.

Quoted literals of exactly one ISO 10646 code point are compatible with type `UNICHAR`.


### CARDINAL ###

Type `CARDINAL` is a [[cardinal type|Language-Description#type-cardinal]]. It represents unsigned whole numbers.

Its value range is `[0..TMAX(CARDINAL)]` where `TMAX(CARDINAL) = POW2(8*TSIZE(CARDINAL)) - 1`

The value of `TSIZE(CARDINAL)` is implementation defined, where `TSIZE(CARDINAL) <= TSIZE(LONGCARD)`.

Whole number literals are compatible with type `CARDINAL`.


### LONGCARD ###

Type `LONGCARD` is a [[cardinal type|Language-Description#type-cardinal]]. It represents unsigned whole numbers with extended range.

Its value range is `[0..TMAX(LONGCARD)]` where `TMAX(LONGCARD) = POW2(8*TSIZE(LONGCARD)) - 1`

The value of `TSIZE(LONGCARD)` is implementation defined where `TSIZE(LONGCARD) >= TSIZE(ADDRESS)`

Whole number literals are compatible with type `LONGCARD`.


### INTEGER ###

Type `INTEGER` is an [[integer type|Language-Description#type-integer]]. It represents signed whole numbers.

Its value range is `[TMIN(INTEGER)..TMAX(INTEGER)]`.

The internal representation of type `INTEGER` is always in two's complement. Thus

* `TMIN(INTEGER) = (-1) * POW2(8*TSIZE(INTEGER) - 1)`
* `TMAX(INTEGER) = POW2(8*TSIZE(INTEGER) - 1) - 1`

The value of `TSIZE(INTEGER)` is always equal to `TSIZE(CARDINAL)`.

Whole number literals are compatible with type `INTEGER`.


### LONGINT ###

Type `LONGINT` is an [[integer type|Language-Description#type-integer]]. It represents signed whole numbers with extended range.

Its value range is `[TMIN(LONGINT)..TMAX(LONGINT)]`.

The internal representation of type `LONGINT` is always in two's complement. Thus

* `TMIN(LONGINT) = (-1) * POW2(8*TSIZE(LONGINT) - 1)`
* `TMAX(LONGINT) = POW2(8*TSIZE(LONGINT) - 1) - 1`

The value of `TSIZE(LONGINT)` is always equal to `TSIZE(LONGCARD)`.

Whole number literals are compatible with type `LONGINT`.


### REAL ###

Type `REAL` is a [[real number type|Language-Description#type-real]]. It represents real numbers with standard range and precision.

Its value range is `[TMIN(REAL)..TMAX(REAL)]`.

The internal representation of type `REAL` is implementation defined but subject to the following constraints:

* Exact representations of all terminating decimal fractions are guaranteed
* `TMIN(REAL)` &le; `TMIN(LONGINT)` &and; `TMAX(REAL)` &ge; `TMAX(LONGCARD)`
* Range and precision must match or exceed range and precision of IEEE-754 binary32 format

Recommended representation: 32-bit decimal floating point format with 7-bit scale factor and 25-bit significand

```text
 31                25   24                                   0
┌─────────────────────┬───────────────────────────────────────┐
│ Signed Scale Factor │ Signed Significand (Two's Complement) │
└─────────────────────┴───────────────────────────────────────┘
 └───── 7 Bits ──────┘ └────────────── 25 Bits ──────────────┘
```

Real number literals are compatible with type `REAL`.


### LONGREAL ###

Type `LONGREAL` is a [[real number type|Language-Description#type-real]]. It represents real numbers with extended range or precision or both.

Its value range is `[TMIN(LONGREAL)..TMAX(LONGREAL)]`.

The internal representation of type `LONGREAL` is implementation defined but subject to the following constraints:

* Exact representations of all terminating decimal fractions are guaranteed
* `TMIN(LONGREAL)` &le; `TMIN(REAL)` &and; `TMAX(LONGREAL)` &ge; `TMAX(REAL)`
* the precision of type `REAL` must not exceed that of type `LONGREAL`

On target architectures with limited resources, type `REAL` and `LONGREAL` may share a common implementation while preserving name equivalence. On other targets, range and precision of type `LONGREAL` should match or exceed range and precision of IEEE-754 binary64 format.

Recommended representation: 64-bit decimal floating point format with 10-bit scale factor and 54-bit significand

```text
 63                54   53                                   0
┌─────────────────────┬───────────────────────────────────────┐
│ Signed Scale Factor │ Signed Significand (Two's Complement) │
└─────────────────────┴───────────────────────────────────────┘
 └───── 10 Bits ─────┘ └────────────── 54 Bits ──────────────┘
```

Real number literals are compatible with type `LONGREAL`.


## Predefined Procedures ##

### APPEND ###

Procedure `APPEND` appends one or more values to an array.

```Modula-2
PROCEDURE APPEND ( VAR array : ArrayType; values : ARGLIST OF ValueType );
```
Values to be appended must be of the component type of the array.


### INSERT ###

Procedure `INSERT` inserts one or more values of a given list into a set.

```Modula-2
PROCEDURE INSERT ( VAR set : SetType; values : ARGLIST OF ValueType );
```
Values passed in the list must be of the value type of the set.


### REMOVE ###

Procedure `REMOVE` has multiple signatures, depending on the type of its first argument.

If its first argument is a set, it removes the values in a given list from the set.

```Modula-2
PROCEDURE REMOVE ( VAR set : SetType; values : ARGLIST OF ValueType );
```
Values passed in the list must be of the value type of the set.

If its first argument is a dictionary, it removes the keys in a given list along with their values from the dictionary.

```Modula-2
PROCEDURE REMOVE ( VAR dict : DictType; values : ARGLIST OF KeyType );
```
Values passed in the list must be of the key type of the dictionary.

If its first argument is an array, it removes the values addressed by a given index range from the array.

```Modula-2
PROCEDURE REMOVE ( VAR array : ArrayType; startIndex, endIndex : LONGCARD );
```
Any relative (negative) indices passed are translated into absolute (positive) indices by the language processor.


## Predefined Functions ##

### CHR ###

Function `CHR` returns the character whose character code is its argument.

```Modula-2
PROCEDURE CHR ( n : T ) : CHAR;
```
where 0 &le; *n* &le; 127 &and; *T* &in; *T*<sub>*cardinal*</sub>. 


### UCHR ###

Function `UCHR` returns the unicode character whose character code is its argument.

```Modula-2
PROCEDURE UCHR ( n : T ) : UNICHAR;
```
where 0 &le; *n* &le; 0x10FFFF &and; *T* &in; *T*<sub>*cardinal*</sub>. 


### COLLATION ###

Function `COLLATION` returns the index within the prevailing collation sequence for a given character.

```Modula-2
PROCEDURE COLLATION ( ch : T ) : LONGCARD;
```
where *T* &in; *T*<sub>*char*</sub>. 

The return values are determined as follows:
* for tabulator `0u09` and newline `0u0A`, the index for whitespace `0u20` is looked up and returned
* for all other control characters, `TMAX(LONGCARD)` is returned &mdash; they are ignored by the collation algorithm
* for characters in range `[0u20..0u7E]`, the return value is looked up in the prevailing collation table
* for accented letters, the return value equals that of the corresponding unaccented letter
* for all other characters, the ordinal value of the character is returned

The default collation sequence for printable 7-bit characters is:
```
␣0123456789@aAbBcCdDeEfFgGhHiIjJkKlLmMnNoOpPqQrRsStTuUvVwWxXyYzZ!"#$%&’()*+,-./:;<=>?[\]∧_‘{|}~
```

The prevailing collation order may be changed by import of a collation library.


### ORD ###

Function `ORD` returns the ordinal value of its countable argument.

```Modula-2
PROCEDURE ORD ( value : T ) : LONGCARD;
```
where *T* &in; *T*<sub>*countable*</sub>.


### ODD ###

Function `ODD` returns `TRUE` if its argument is [[odd|Language-Description#odd-value]], otherwise `FALSE`.

```Modula-2
PROCEDURE ODD ( value : T ) : BOOLEAN;
```
where *T* &in; *T*<sub>*whole*</sub> &cup; *T*<sub>*machine*</sub>.


### ABS ###

Function `ABS` returns the absolute value of its scalar argument.

```Modula-2
PROCEDURE ABS ( x : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*signed*</sub> &cap; *T*<sub>*scalar*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### SGN ###

Function `SGN` returns the [[signum value|Language-Description#signum-value]]
of its argument.

```Modula-2
PROCEDURE SGN ( value : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*signed*</sub> &cap; *T*<sub>*scalar*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### MIN ###

Function `MIN` returns the smallest value in its variadic argument list.

```Modula-2
PROCEDURE MIN ( values : ARGLIST OF T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*countable*</sub> &cup; *T*<sub>*scalar*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### MAX ###

Function `MAX` returns the largest value in its variadic argument list.

```Modula-2
PROCEDURE MAX ( values : ARGLIST OF T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*countable*</sub> &cup; *T*<sub>*scalar*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### FLOG2 ###

Function `FLOG2` returns the floored [binary logarithm](https://en.wikipedia.org/wiki/Binary_logarithm)
of its cardinal argument.

```Modula-2
PROCEDURE FLOG2 ( n : T1 ) : T2;
```
where *n* &ne; 0 &and;
*T*<sub>*1*</sub> &in; *T*<sub>*cardinal*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### POW2 ###

Function `POW2` returns the value of its argument raised to the [power of 2](https://en.wikipedia.org/wiki/Power_of_two).

```Modula-2
PROCEDURE POW2 ( n : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*cardinal*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### INT ###

Function `INT` returns the integral part of its real number argument truncated to zero to satisfy `r = INT(r) + FRAC(r)`.

```Modula-2
PROCEDURE INT ( r : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*real*</sub> &and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.

### FRAC ###

Function `FRAC` returns the fractional part of its real number argument to satisfy `r = INT(r) + FRAC(r)`.

```Modula-2
PROCEDURE FRAC ( r : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*real*</sub> &and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### PRED ###

Function `PRED` returns the predecessor of its countable argument.

```Modula-2
PROCEDURE PRED ( value : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*countable*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### SUCC ###

Function `SUCC` returns the successor of its countable argument.

```Modula-2
PROCEDURE SUCC ( value : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*countable*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### PTR ###

Function `PTR` returns a pointer to its argument.
```Modula-2
PROCEDURE PTR ( value : T1 ) : POINTER TO T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*any*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>


### CAPACITY ###

Function `CAPACITY` returns the [[capacity|Language-Description#capacity]] of its argument.

```Modula-2
PROCEDURE CAPACITY ( entity : T ) : LONGCARD;
```
where *T* &in; *T*<sub>*collection*</sub>


### COUNT ###

Function `COUNT` returns the [[cardinality|Language-Description#cardinality]] of its argument.

```Modula-2
PROCEDURE COUNT ( entity : T ) : LONGCARD;
```
where *T* &in; *T*<sub>*collection*</sub> &#8726; *T*<sub>*string*</sub> &#8726; *T*<sub>*octetseq*</sub>

The argument must be either (1) an instance of a collection type that is not a string type, or (2) the identifier of a formal open array parameter whose value type is not a character type, or (3) the identifier of a variadic argument list.


### LENGTH ###

Function `LENGTH` returns the [[length|Language-Description#length]] of the character string or octet sequence denoted by its argument.

```Modula-2
PROCEDURE LENGTH ( s : T ) : LONGCARD;
```
where *T* &in; *T*<sub>*collection*</sub> &#8726; *T*<sub>*octetseq*</sub>

The argument must be either (1) a value of a string type, or (2) the identifier of an pen array parameter whose value type is a character type, or (3) the identifier of a record field or formal parameter of type `OCTETSEQ`.


### FIRST ###

Function `FIRST` returns the first key of the dictionary denoted by its argument.

```Modula-2
PROCEDURE FIRST ( dict : T1 ) : T2;
```
where *T* &in; *T*<sub>*dictionary*</sub> &and; *T*<sub>2</sub> **is-keytype-of** *T*<sub>1</sub>

The dictionary type must be a library ADT that implements key/value storage and provides a binding to `FIRST` otherwise a compile time error will occur. The function returns `NIL` if its argument is an empty dictionary.

### LAST ###

Function `LAST` returns the last key of the dictionary denoted by its argument.

```Modula-2
PROCEDURE LAST ( dict : T1 ) : T2;
```
where *T* &in; *T*<sub>*dictionary*</sub> &and; *T*<sub>2</sub> **is-keytype-of** *T*<sub>1</sub>

The dictionary type must be a library ADT that implements key/value storage and provides a binding to `LAST` otherwise a compile time error will occur. The function returns `NIL` if its argument is an empty dictionary.


### PREV ###

Function `PREV` returns the key that precedes the given key of the given dictionary.

```Modula-2
PROCEDURE PREV ( dict : T1; key : T2 ) : T2;
```
where *T* &in; *T*<sub>*dictionary*</sub> &and; *T*<sub>2</sub> **is-keytype-of** *T*<sub>1</sub>

The dictionary type must be a library ADT that implements key/value storage and provides a binding to `PREV` otherwise a compile time error will occur. The function returns `NIL` if the second argument is the first key.


### NEXT ###

Function `NEXT` returns the key that succeeds the given key of the given dictionary.

```Modula-2
PROCEDURE NEXT ( dict : T1; key : T2 ) : T2;
```
where *T* &in; *T*<sub>*dictionary*</sub> &and; *T*<sub>2</sub> **is-keytype-of** *T*<sub>1</sub>

The dictionary type must be a library ADT that implements key/value storage and provides a binding to `NEXT` otherwise a compile time error will occur. The function returns `NIL` if the second argument is the last key.


### TERMINATED ###

Function `TERMINATED` returns `TRUE` if its coroutine argument has terminated, otherwise `FALSE`.

```Modula-2
PROCEDURE TERMINATED ( coroutine : T ) : BOOLEAN;
```
where *T* &in; *T*<sub>*coroutine*</sub>

The argument must not be `NIL`.


## Built-in Macros ##

### TMIN ###

An invocation of macro `TMIN` is replaced by the smallest value of the type denoted by its argument.

```Modula-2
(*MACRO*) PROCEDURE TMIN ( TypeIdent ) : T;
```
where `TypeIdent` = **id** *T* &and; *T* &in; *T*<sub>*countable*</sub> &cup; *T*<sub>*scalar*</sub>


### TMAX ###

An invocation of macro `TMAX` is replaced by the largest value of the type denoted by its argument.

```Modula-2
(*MACRO*) PROCEDURE TMAX ( TypeIdent ) : T;
```
where `TypeIdent` = **id** *T* &and; *T* &in; *T*<sub>*countable*</sub> &cup; *T*<sub>*scalar*</sub>


### TSIZE ###

An invocation of macro `TSIZE` is replaced by the [[allocation size|Language-Description#allocation-size]] of the type denoted by its argument.

If the (primary) argument does **not** denote an indeterminate type, no second argument may be passed.
```Modula-2
(*MACRO*) PROCEDURE TSIZE ( TypeIdent ) : LONGCARD;
```

If the primary argument denotes a pointer type with indeterminate target, a second argument must be passed,
```Modula-2
(*MACRO*) PROCEDURE TSIZE ( TypeIdent; capacity : LONGCARD ) : LONGCARD;
```
and the result is the [[allocation size|Language-Description#allocation-size]] for the target with the capacity given by the second argument.

In any event, the (primary) argument must be a type identifier.


### TLIMIT ###

An invocation of macro `TLIMIT` is replaced by the [[capacity limit|Language-Description#capacity-limit]] of the type denoted by its argument.

```Modula-2
(*MACRO*) PROCEDURE TLIMIT ( TypeIdent ) : LONGCARD;
```
The argument must be the identifier of a collection type.


## Primitives ##

Primitives are **internal-use** procedures or macros that represent certain built-in syntax forms. They are **not** **callable** by user code but may be targeted by syntax bindings in ADT library modules. When a syntax form that is implemented by a primitive is found, it is internally replaced with an invocation of the associated primitive. The identifiers of primitives are reserved.

The following primitives are defined:

[`VALUE`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#Primitive-VALUE),
[`ATVALUE`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#Primitive-ATVALUE),
[`STORE`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#Primitive-STORE),
[`ATSTORE`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#Primitive-ATSTORE),
[`ATINSERT`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#Primitive-ATINSERT),
[`ATREMOVE`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#Primitive-ATREMOVE),
[`ALLOC`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#Primitive-ALLOC),
[`DEALLOC`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#Primitive-DEALLOC),
[`STDIN`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#Primitive-STDIN),
[`STDOUT`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#Primitive-STDOUT);


### Primitive VALUE ###

Primitive `VALUE` implements R-value subscript designators for dictionary types.
It returns the value stored for a given key in a key/value collection.

```Modula-2
PROCEDURE VALUE ( CONST dict : DictType; key : KeyType ) : KeyType;
```
Any R-value subscript designator `dict[key]` is replaced by a function call `VALUE(dict, key)`.


### Primitive ATVALUE ###

Primitive `ATVALUE` implements R-value subscript designators for array types.

It returns the value stored at a given index in an indexed collection.

```Modula-2
PROCEDURE ATVALUE ( CONST c : Collection; atIndex : LONGCARD ) : ValueType;
```
Any R-value subscript designator `a[i]` is replaced by a function call `ATVALUE(a, i)`.


### Primitive STORE ###

Primitive `STORE` implements L-value subscript designators for dictionary types.
It stores a given value for a given key in a key/value collection.

```Modula-2
PROCEDURE STORE ( VAR dict : DictType; key : KeyType; value : ValueType );
```
A statement of the form `dict[key] := value` is replaced by a procedure call `STORE(dict, key, value)`.


### Primitive ATSTORE ###

Primitive `ATSTORE` implements L-value subscript designators for array types.
It stores a given value at a given index in an indexed collection.

```Modula-2
PROCEDURE ATSTORE ( VAR c : Collection; atIndex : LONGCARD; value : ValueType );
```
A statement of the form `a[i] := v` is replaced by a procedure call `ATSTORE(a, i, v)`.


### Primitive ATINSERT ###

Primitive `ATINSERT` implements L-value subscript insertion designators.
It inserts one or more values into an indexed collection starting at a given index.

```Modula-2
PROCEDURE ATINSERT ( VAR c : Collection; atIndex : LONGCARD; values : ARGLIST OF ValueType );
```
A statement of the form `a[i..] := v` is replaced by a procedure call `ATINSERT(a, i, v)`.


### Primitive ATREMOVE ###

Primitive `ATREMOVE` implements syntax for indexed value removal.
It removes a range of values from an indexed collection within a given index range.

```Modula-2
PROCEDURE ATREMOVE ( VAR c : Collection; startIndex, endIndex : LONGCARD );
```
For values `a` of an array type, `s` of a string type, and `c` of any indexed collection type
* a statement of the form `a := {}` is replaced by a procedure call `ATREMOVE(a, 0, COUNT(a)-1)`
* a statement of the form `s := ""` is replaced by a procedure call `ATREMOVE(s, 0, LENGTH(s)-1)`
* a statement of the form `REMOVE(c, i, j)` is replaced by a procedure call `ATREMOVE(c, i, j)`


### Primitive ALLOC ###

Primitive `ALLOC` implements type independent memory allocation for `NEW` statements.

It allocates a memory block of a given size in octets and passes a pointer to it in its first argument.

```Modula-2
PROCEDURE ALLOC ( VAR p : CAST ADDRESS; size : LONGCARD );
```

### Primitive DEALLOC ###

Primitive `DEALLOC` implements type independent memory deallocation for `RELEASE` statements.

It deallocates a memory block pointed to by its argument and passes `NIL` back therein.

```Modula-2
PROCEDURE DEALLOC ( VAR p : CAST ADDRESS );
```


### Primitive STDIN ###

Primitive `STDIN` inserts the default value for an omitted input channel in `READ` statements.

```Modula-2
PROCEDURE STDIN : LibraryDefinedChannelType;
```


### Primitive STDOUT ###

Primitive `STDOUT` inserts the default value for an omitted output channel in `WRITE` statements.

```Modula-2
PROCEDURE STDOUT : LibraryDefinedChannelType;
```


## Restrictions ##

Predefined constants may be passed to function `UNSAFE.CAST()` but may not be passed to functions `PTR()` and `UNSAFE.ADR()`. Predefined procedures, functions and macros may not be assigned and may not be passed as arguments to any procedure, function or macro.