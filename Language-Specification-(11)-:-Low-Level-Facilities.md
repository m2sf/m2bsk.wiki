# Low-Level Facilities #

**Note:** This page has not yet been synchronised with the authoritative PDF.

Low-level facilities are provided by special module `UNSAFE`. It appears like a library but is built into the language. Its facilities are potentially unsafe, that is to say the use of the facilities may bypass the type regime of the language and they must therefore be used with caution. Although built-in, the module must be imported before its facilities can be used.

The following identifiers are provided:

[`BitsPerByte`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bitsperbyte),
[`BytesPerWord`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bytesperword),
[`BytesPerLongWord`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bytesperlongword),
[`BitsPerAddress`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bitsperaddress),
[`BYTE`](https://github.com/m2sf/m2bsk/wiki/Language-Description#byte),
[`WORD`](https://github.com/m2sf/m2bsk/wiki/Language-Description#word),
[`LONGWORD`](https://github.com/m2sf/m2bsk/wiki/Language-Description#longword),
[`ADDRESS`](https://github.com/m2sf/m2bsk/wiki/Language-Description#address),
[`OCTETSEQ`](https://github.com/m2sf/m2bsk/wiki/Language-Description#octetseq),
[`ADD`](https://github.com/m2sf/m2bsk/wiki/Language-Description#add),
[`SUB`](https://github.com/m2sf/m2bsk/wiki/Language-Description#sub),
[`SETBIT`](https://github.com/m2sf/m2bsk/wiki/Language-Description#setbit),
[`HALT`](https://github.com/m2sf/m2bsk/wiki/Language-Description#halt),
[`ADR`](https://github.com/m2sf/m2bsk/wiki/Language-Description#adr),
[`CAST`](https://github.com/m2sf/m2bsk/wiki/Language-Description#cast),
[`BIT`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bit),
[`SHL`](https://github.com/m2sf/m2bsk/wiki/Language-Description#shl),
[`SHR`](https://github.com/m2sf/m2bsk/wiki/Language-Description#shr),
[`BWNOT`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bwnot),
[`BWAND`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bwand),
[`BWOR`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bwor);


## Low-Level Constants ##

### BitsPerByte ###

Constant `BitsPerByte` represents the bit width of the smallest addressable machine unit of the target architecture measured in bits. Its value is therefore target architecture dependent. For the overwhelming majority of platforms in use this value will be eight.

**Note** All memory allocation in Modula-2 is strictly in units of eight bits and multiples thereof. On (legacy) platforms where the smallest addressable machine unit is not eight bits, the mapping of type `OCTET` to machine bytes is implementation defined.


### BytesPerWord ###

Constant `BytesPerWord` represents the number of bytes that fit into a machine register of the target architecture smaller than the largest machine register. Its value is target architecture dependent. If the target architecture does not support machine registers of different sizes, the value of `BytesPerWord` equals that of `BytesPerLongWord`.

**Note** The availability of machine registers may be dependent on the memory model of the language processor. The memory model may be implementation defined or it may be user selectable by compiler option or by implementation defined pragma.


### BytesPerLongWord ###

Constant `BytesPerLongWord` represents the number of bytes that fit into the largest machine register of the target architecture. Its value is target architecture dependent. If the target architecture does not support machine registers of different sizes, the value of `BytesPerLongWord` equals that of `BytesPerWord`.

**Note** The availability of machine registers may be dependent on the memory model of the language processor. The memory model may be implementation defined or it may be user selectable by compiler option or by implementation defined pragma.


### BitsPerAddress ###

Constant `BitsPerAddress` represents the bit width of the (semi-abstract) reference type `ADDRESS`, where `POW2(BitsPerAddress)-1` is the largest address in the addressable memory space available to the runtime environment. 


## Low-Level Types ##

### BYTE ###

Type `BYTE` is a machine type.

It represents the smallest addressable storage unit of the target architecture.

Its bit width is defined by constant `BitsPerByte`.

Its value range is `[0..POW2(BitsPerByte)-1]`.

Whole number literals are compatible with type `BYTE`.

**Note** Unlike in earlier versions of Modula-2, `ARRAY OF BYTE` is **not** a casting formal type. Only arrays of value type `BYTE` are passing compatible to formal type `ARRAY OF BYTE`.


### WORD ###

Type `WORD` is a machine type.

It represents a storage unit equivalent to the size of a machine register of the target architecture.

Its bit width is defined by constants `BitsPerByte` and `BytesPerWord`.

Its value range is `[0..POW2(BitsPerByte*BytesPerWord)-1]`.

Whole number literals are compatible with type `WORD`.

**Note** Unlike in earlier versions of Modula-2, `ARRAY OF WORD` is **not** a casting formal type. Only arrays of value type `WORD` are passing compatible to formal type `ARRAY OF WORD`.


### LONGWORD ###

Type `LONGWORD` is a machine type.

It represents a storage unit equivalent to the size of the largest machine register of the target architecture.

Its bit width is defined by constants `BitsPerByte` and `BytesPerLongWord`.

Its value range is `[0..POW2(BitsPerByte*BytesPerLongWord)-1]`.

Whole number literals are compatible with type `LONGWORD`.


### ADDRESS ###

Type `ADDRESS` is a (semi-abstract) reference type.

On platforms where the smallest addressable storage unit is eight bits, type `ADDRESS` represents machine addresses of the target architecture. On (legacy) platforms where the smallest addressable unit is **not** eight bits, the type represents abstract addresses that need to be mapped to the platform's actual machine addresses. On such platforms, the mapping of `ADDRESS` values to machine addresses is implementation defined.

Its definition is

```Modula-2
TYPE ADDRESS = POINTER TO OCTET;
```

Its value range is `[0..POW2(BitsPerAddress)-1]`.

Whole number literals and `NIL` are compatible with type `ADDRESS`.

An entity *a* of type `ADDRESS` may be dereferenced using the `^` operator. An expression of the form `a^` is of type `OCTET` and represents the octet value stored at address *a*.

```Modula-2
VAR a : ADDRESS; x : CARDINAL;

a := ADR(x); x := 0x1234'5678;
FOR offset IN [0..TSIZE(CARDINAL)-1] OF LONGCARD DO
  WRITE "octet value at offset ", offset, " is ", a^;
  a++ (* increment address to next octet *)
END; (* FOR *) 
```

An entity *a* of type `ADDRESS` may also be dereferenced by subscript. An expression of the form `a[n]` is of type `OCTET` and represents the octet value stored at address *a* + *n*, where *n* is an offset of type `LONGCARD`. Negative indices are not permitted.

```Modula-2
VAR a : ADDRESS; x : CARDINAL;

a := ADR(x); x := 0x1234'5678;
FOR offset IN [0..TSIZE(CARDINAL)-1] OF LONGCARD DO
  WRITE "octet value at offset ", offset, " is ", a[offset]
END; (* FOR *) 
```


### OCTETSEQ ###

Type `OCTETSEQ` is a casting formal type.

It represents a sequence of `OCTET` values and its length is indeterminate at compile time.

It may only be used as a casting formal type in a procedure or procedure type institution.

It follows that the type may not be the target type in any `ALIAS` or `POINTER` type institution and that no variables and no record fields of the type may be instituted.

Any type and any value is passing compatible to formal parameters of type `OCTETSEQ`, but a parameter of type `OCTETSEQ` is passing compatible **only** to formal parameters of type `OCTETSEQ`.

The only operations supported on parameters of the type are `[`&nbsp;`]` subscript, `FOR` iteration and `LENGTH`. Type transfer to or from type `OCTETSEQ` is not permitted.

The values of `TSIZE(OCTETSEQ)` and `TLIMIT(OCTETSEQ)` are zero by definition.


## Low-Level Procedures ##

### ADD ###

Procedure `ADD` interprets the bit patterns of its operands as unsigned numbers and adds the value of the second to the first operand, ignoring overflow. Its definition is

```Modula-2
PROCEDURE ADD ( VAR x : T1; y : T2 );
```
where *T*<sub>*1*</sub>,*T*<sub>*2*</sub> &in;
*T*<sub>*builtin*</sub> &#8726; *T*<sub>*real*</sub> &#8726; *T*<sub>*octetseq*</sub>
&and; **tsize** *T*<sub>*2*</sub> &le; **tsize** *T*<sub>*1*</sub>


### SUB ###

Procedure `SUB` interprets the bit patterns of its operands as unsigned numbers and subtracts the value of the second from the first operand, ignoring underflow. Its definition is

```Modula-2
PROCEDURE SUB ( VAR x : T1; y : T2 );
```
where *T*<sub>*1*</sub>,*T*<sub>*2*</sub> &in;
*T*<sub>*builtin*</sub> &#8726; *T*<sub>*real*</sub> &#8726; *T*<sub>*octetseq*</sub>
&and; **tsize** *T*<sub>*2*</sub> &le; **tsize** *T*<sub>*1*</sub>


### SETBIT ###

Procedure `SETBIT` sets the bit at the zero-based index given by its second argument of the value given by its first argument to the bit value given by its third argument. Its definition is

```Modula-2
PROCEDURE SETBIT ( VAR target : T1; bitIndex : T2; bit : BOOLEAN );
```
where *T*<sub>*1*</sub> &in; *T*<sub>*builtin*</sub> &#8726; *T*<sub>*octetseq*</sub>
&and; *T*<sub>*2*</sub> &in; *T*<sub>*cardinal*</sub>
&and; 0 &le; *bitIndex* &lt; 8 &middot; **tsize** *T*

The bit index of the least significant bit is always zero. A `bit` value of `FALSE` represents zero, a value of `TRUE` represents one.


### HALT ###

Procedure `HALT` aborts the running program and passes an exit value to its host environment. Its definition is

```Modula-2
PROCEDURE HALT ( exitValue : T );
```
where *T* &in; *T*<sub>*whole*</sub>

On platforms that do not support an exit value, the exit value is discarded. On platforms that support an exit value, the interpretation of the value is platform dependent.


## Low-Level Functions ##

### ADR ###

Function `ADR` returns the address of its argument. Its definition is

```Modula-2
PROCEDURE ADR ( value : AnyType ) : ADDRESS;
```
The argument may be of any type except `OCTETSEQ`.


### CAST ###

Function `CAST` represents an unsafe type transfer operation. It returns the value of its second argument, interpreted as if it was of the type given by its first argument, regardless of whether the value makes sense for the target type or not. Its definition is

```Modula-2
PROCEDURE CAST ( targetTypeIdent; value : AnyType ) : TargetType;
```
The first argument must be a type identifier. The second argument may be any constant or variable of any type except `OCTETSEQ`. The return type is the type indicated by the first argument. If the allocation size of the second argument is smaller than the allocation size of the target type, the higher bits will be filled with zeroes up to the bit width of the target type.


### BIT ###

Function `BIT` returns `TRUE` if the bit at the zero-based index given by its second argument of the value given by its first argument is set, otherwise `FALSE`. Its definition is

```Modula-2
PROCEDURE BIT ( value : T1; bitIndex : T2 ) : BOOLEAN;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*builtin*</sub> &#8726; *T*<sub>*octetseq*</sub>
&and; *T*<sub>*2*</sub> &in; *T*<sub>*cardinal*</sub>

The bit index of the least significant bit is always zero.


### SHL ###

Function `SHL` returns the value of its first argument bit-shifted to the left by the number of positions passed in its second argument. Its definition is
```Modula-2
PROCEDURE SHL ( value : T1; shiftFactor : T2 ) : T3;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*builtin*</sub> &#8726; *T*<sub>*octetseq*</sub>
&and; *T*<sub>*2*</sub> &in; *T*<sub>*cardinal*</sub>
&and; *T*<sub>*3*</sub> = *T*<sub>*1*</sub>

Bits that are shifted out to the left are discarded and will not cause underflow.


### SHR ###

Function `SHR` returns the value of its first argument bit-shifted logically to the right by the number of positions passed in its second argument. Its definition is
```Modula-2
PROCEDURE SHR ( value : T1; shiftFactor : T2 ) : T3;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*builtin*</sub> &#8726; *T*<sub>*octetseq*</sub>
&and; *T*<sub>*2*</sub> &in; *T*<sub>*cardinal*</sub>
&and; *T*<sub>*3*</sub> = *T*<sub>*1*</sub>

Bits that are shifted out to the right are discarded and will not cause overflow.


### BWNOT ###

Function `BWNOT` returns the bitwise NOT of its argument. Its definition is
```Modula-2
PROCEDURE BWNOT ( value : T1 ) : T2;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*builtin*</sub> &#8726; *T*<sub>*octetseq*</sub>
&and; *T*<sub>*2*</sub> = *T*<sub>*1*</sub>


### BWAND ###

Function `BWAND` returns the bitwise AND of its first argument and a mask given by its second argument. Its definition is
```Modula-2
PROCEDURE BWAND ( value : T1; mask : T2 ) : T3;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*builtin*</sub> &#8726; *T*<sub>*octetseq*</sub>
&and; *T*<sub>*2*</sub> &in; *T*<sub>*cardinal*</sub>
&and; **tsize** *T*<sub>*2*</sub> = **tsize** *T*<sub>*1*</sub>
&and; *T*<sub>*3*</sub> = *T*<sub>*1*</sub>


### BWOR ###

Function `BWOR` returns the bitwise OR of its first argument and a mask given by its second argument. Its definition is
```Modula-2
PROCEDURE BWOR ( value : T1; mask : T2 ) : T3;
```
where *T*<sub>*1*</sub> &in; *T*<sub>*builtin*</sub> &#8726; *T*<sub>*octetseq*</sub>
&and; *T*<sub>*2*</sub> &in; *T*<sub>*cardinal*</sub>
&and; **tsize** *T*<sub>*2*</sub> = **tsize** *T*<sub>*1*</sub>
&and; *T*<sub>*3*</sub> = *T*<sub>*1*</sub>
