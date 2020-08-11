# Predefined Identifiers #

**Note:** This page has not yet been synchronised with the authoritative PDF version.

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
[`LOG2`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#log2),
[`POW2`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#pow2),
[`ENTIER`](https://github.com/m2sf/m2bsk/wiki/Language-Specification-(9)-:-Predefined-Identifiers#entier),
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

The internal representation of type `REAL` is implementation defined where

* `TMIN(REAL) <= TMIN(LONGINT)` and `TMAX(REAL) >= TMAX(LONGCARD)`

IEEE 754 [single](https://en.wikipedia.org/wiki/Single-precision_floating-point_format)
or [double](https://en.wikipedia.org/wiki/Double-precision_floating-point_format)
precision format is recommended for type `REAL`.

Real number literals are compatible with type `REAL`.


### LONGREAL ###

Type `LONGREAL` is a [[real number type|Language-Description#type-real]]. It represents real numbers with extended range or precision or both.

Its value range is `[TMIN(LONGREAL)..TMAX(LONGREAL)]`.

The internal representation of type `LONGREAL` is implementation defined where

* `TMIN(LONGREAL) <= TMIN(REAL)` and `TMAX(LONGREAL) >= TMAX(REAL)`
* the precision of type `REAL` must not exceed that of type `LONGREAL`

IEEE 754 [double](https://en.wikipedia.org/wiki/Double-precision_floating-point_format)
or [quadruple](https://en.wikipedia.org/wiki/Quadruple-precision_floating-point_format)
precision format is recommended for type `LONGREAL`.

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

Function `ORD` returns the ordinal value of its countable argument. Its definition is

```Modula-2
PROCEDURE ORD ( value : T ) : LONGCARD;
```
where *T* &in; *T*<sub>*countable*</sub>.


### ODD ###

Function `ODD` returns `TRUE` if its argument is [[odd|Language-Description#odd-value]], otherwise `FALSE`. Its definition is

```Modula-2
PROCEDURE ODD ( value : T ) : BOOLEAN;
```
where *T* &in; *T*<sub>*whole*</sub> &cup; *T*<sub>*address*</sub> &cup; *T*<sub>*machine*</sub>.


### ABS ###

Function `ABS` returns the absolute value of its scalar argument. Its definition is

```Modula-2
PROCEDURE ABS ( x : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*signed*</sub> &cap; *T*<sub>*scalar*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### SGN ###

Function `SGN` returns the sign or [[signum value|Language-Description#signum-value]]
of its argument. Its definition is

```Modula-2
PROCEDURE SGN ( value : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*signed*</sub> &cap; *T*<sub>*scalar*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### MIN ###

Function `MIN` returns the smallest value in its variadic argument list. Its definition is

```Modula-2
PROCEDURE MIN ( values : ARGLIST OF T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*scalar*</sub> &cup; *T*<sub>*enum*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### MAX ###

Function `MAX` returns the largest value in its variadic argument list. Its definition is

```Modula-2
PROCEDURE MAX ( values : ARGLIST OF T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*scalar*</sub> &cup; *T*<sub>*enum*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### LOG2 ###

Function `LOG2` returns the truncated [binary logarithm](https://en.wikipedia.org/wiki/Binary_logarithm)
of its argument. Its definition is

```Modula-2
PROCEDURE LOG2 ( n : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*cardinal*</sub>
&and; *n* &in; { *T*<sub>*1*</sub> | *n* &ne; 0 }
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### POW2 ###

Function `POW2` returns the value of its argument raised to the [power of 2](https://en.wikipedia.org/wiki/Power_of_two). Its definition is

```Modula-2
PROCEDURE POW2 ( n : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*cardinal*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### ENTIER ###

Function `ENTIER` returns the [[largest integer|Language-Description#largest-integer-or-entier]] or **entier** of its argument. Its definition is

```Modula-2
PROCEDURE ENTIER ( r : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*real*</sub> &and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### PRED ###

Function `PRED` returns the predecessor of its argument. Its definition is

```Modula-2
PROCEDURE PRED ( value : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*enum*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### SUCC ###

Function `SUCC` returns the successor of its argument. Its definition is

```Modula-2
PROCEDURE SUCC ( value : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*enum*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>.


### PTR ###

Function `PTR` returns a pointer to its argument. Its definition is
```Modula-2
PROCEDURE PTR ( value : T1 ) : POINTER TO T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*any*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>


### CAPACITY ###

Function `CAPACITY` returns the [[capacity|Language-Description#capacity]] of its argument. Its definition is

```Modula-2
PROCEDURE CAPACITY ( entity : T ) : LONGCARD;
```
where *T* &in; *T*<sub>*collection*</sub> &cup; *T*<sub>*openarray*</sub>


### COUNT ###

Function `COUNT` returns the [[cardinality|Language-Description#cardinality]] or value-count of its argument. Its definition is

```Modula-2
PROCEDURE COUNT ( entity : T ) : LONGCARD;
```
where *T* &in; *T*<sub>*collection*</sub> &#8726; *T*<sub>*string*</sub>
&or; *T* &in; *T*<sub>*openarray*</sub> &#8726; *T*<sub>*string*</sub>
&or; *T* &in; *T*<sub>*arglist*</sub>

The argument must be (1) an instance of a collection type whose component type is not a character type, (2) the identifier of a formal open array parameter whose component type is not a character type or (3) the identifier of a variadic argument list.

For arguments of opaque types, the function acts as a Wirthian macro. An invocation of `COUNT` with an argument of an opaque type is replaced with a library call to function `count` qualified with the type identifier of the opaque type.


### LENGTH ###

Function `LENGTH` returns the [[length|Language-Description#length]] of the character string or octet sequence denoted by its argument. Its definition is

```Modula-2
PROCEDURE LENGTH ( s : T ) : LONGCARD;
```
where *T* &in; *T*<sub>*collection*</sub> &cap; *T*<sub>*string*</sub>
&or; *T* &in; *T*<sub>*openarray*</sub> &cap; *T*<sub>*string*</sub>
&or; *T* &in; *T*<sub>*octetseq*</sub>

The argument must be (1) an instance of a collection type that represents a character string or (2) the identifier of a formal open array parameter whose component type is a character type or (3) the identifier of a casting formal parameter of type `OCTETSEQ`.

For arguments of opaque types, function `LENGTH` acts as a Wirthian macro. An invocation with an argument of an opaque type is replaced with a library call to function `length` qualified with the type identifier of the opaque type.


## Built-in Macros ##

### NOP ###

Macro `NOP` represents an empty statement. An invocation is replaced by a no-operation instruction of the target architecture. Its pseudo-definition is

```Modula-2
(*MACRO*) PROCEDURE NOP;
```
If the target is not an assembly or machine language or if it does not support a no-operation instruction, then `NOP` shall be translated into an empty statement of the target language. If the target language does not support empty statements, then `NOP` shall be ignored.

### TMIN ###

An invocation of macro `TMIN` is replaced by the smallest value of the type denoted by its argument. Its pseudo-definition is

```Modula-2
(*MACRO*) PROCEDURE TMIN ( typeIdent ) : ArgType;
```
The argument must be the identifier of a scalar type. The replacement value is of the argument type.


### TMAX ###

An invocation of macro `TMAX` is replaced by the largest value of the type denoted by its argument. Its pseudo-definition is

```Modula-2
(*MACRO*) PROCEDURE TMAX ( typeIdent ) : ArgType;
```
The argument must be the identifier of a scalar type. The replacement value is of the argument type.


### TSIZE ###

An invocation of macro `TSIZE` is replaced by the [[allocation size|Language-Description#allocation-size]] of the type denoted by its argument. Its pseudo-definition is

```Modula-2
(*MACRO*) PROCEDURE TSIZE ( typeIdent ) : LONGCARD;
```
The argument must be the identifier of a type or the dereferenced identifier of a pointer type.


### TLIMIT ###

An invocation of macro `TLIMIT` is replaced by the [[capacity limit|Language-Description#capacity-limit]] of the collection type denoted by its argument. Its pseudo-definition is

```Modula-2
(*MACRO*) PROCEDURE TLIMIT ( typeIdent ) : LONGCARD;
```
The argument must be the identifier of a collection type.

For arguments of opaque types, macro `TLIMIT` acts as a [[Wirthian macro|Language-Description#wirthian-macro]].
An invocation with an argument of an opaque type is replaced with a library constant `CapacityLimit` qualified with the type identifier of the opaque type.
