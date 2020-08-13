# Low-Level Facilities #

**Note:** This page has not yet been synchronised with the authoritative PDF.

Low-level facilities are provided by special module `UNSAFE`. Although presented as a library it is built into the language. Its facilities are potentially unsafe, their use may bypass the type safety of the language and they must therefore be used with caution. The module must be imported before its facilities can be used.

Module `UNSAFE` provides the following identifiers:

[`BitsPerByte`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bitsperbyte),
[`BytesPerWord`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bytesperword),
[`BytesPerLongWord`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bytesperlongword),
[`BitsPerAddress`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bitsperaddress),
[`MachineTypeMaxBits`](https://github.com/m2sf/m2bsk/wiki/Language-Description#machinebytesmaxbits),
[`BitOpsMaxBits`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bitopsmaxbits),
[`BYTE`](https://github.com/m2sf/m2bsk/wiki/Language-Description#byte),
[`WORD`](https://github.com/m2sf/m2bsk/wiki/Language-Description#word),
[`LONGWORD`](https://github.com/m2sf/m2bsk/wiki/Language-Description#longword),
[`ADDRESS`](https://github.com/m2sf/m2bsk/wiki/Language-Description#address),
[`ADD`](https://github.com/m2sf/m2bsk/wiki/Language-Description#add),
[`SUB`](https://github.com/m2sf/m2bsk/wiki/Language-Description#sub),
[`SETBIT`](https://github.com/m2sf/m2bsk/wiki/Language-Description#setbit),
[`HALT`](https://github.com/m2sf/m2bsk/wiki/Language-Description#halt),
[`ADR`](https://github.com/m2sf/m2bsk/wiki/Language-Description#adr),
[`CAST`](https://github.com/m2sf/m2bsk/wiki/Language-Description#cast),
[`BIT`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bit),
[`SHL`](https://github.com/m2sf/m2bsk/wiki/Language-Description#shl),
[`SHR`](https://github.com/m2sf/m2bsk/wiki/Language-Description#shr),
[`ASHR`](https://github.com/m2sf/m2bsk/wiki/Language-Description#ashr),
[`BWNOT`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bwnot),
[`BWAND`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bwand),
[`BWOR`](https://github.com/m2sf/m2bsk/wiki/Language-Description#bwor);


## Low-Level Constants ##

### BitsPerByte ###

Constant `BitsPerByte` represents the bit width of the smallest addressable machine unit of the target architecture measured in bits. Its value is therefore target architecture dependent. For the overwhelming majority of platforms in use this value will be eight.

Memory allocation in Modula-2 is strictly in units of eight bits and multiples thereof. On (legacy) targets where the smallest addressable machine unit is not eight bits, the mapping of type `OCTET` to machine types is implementation defined.

### BytesPerWord ###

Constant `BytesPerWord` represents the size of a machine register of the target architecture smaller than the
largest machine register. Its value is target architecture dependent.

### BytesPerLongWord ###

Constant `BytesPerLongWord` represents the size of the largest machine register of the target architecture. Its value is target architecture dependent. If the target architecture does not support machine registers of different sizes, `BytesPerLongWord` is equal to `BytesPerWord`.

### BitsPerAddress ###

Constant `BitsPerAddress` represents the bit width of type `ADDRESS`.

### MachineTypeMaxBits ###

Constant `MachineTypeMaxBits` represents the bit width of the largest machine type.

### BitOpsMaxBits ###

Constant `BitOpsMaxBits` represents the bit width of the largest operand supported by the `UNSAFE` bit operations `ADD()`, `SUB()`, `SETBIT()`, `BIT()`, `SHL()`, `SHR()`, `ASHR()`, `BWNOT()`, `BWAND()` and `BWOR()`.


## Low-Level Types ##

### BYTE ###

Type `BYTE` is a machine type.

It represents the smallest addressable storage unit of the target architecture.

Its bit width is defined by constant `BitsPerByte`.

Its value range is `[0..POW2(BitsPerByte)-1]`.

Whole number literals are compatible with type `BYTE`.


### WORD ###

Type `WORD` is a machine type.

It represents a storage unit equivalent to the size of a machine register of the target architecture.

Its bit width is defined by constants `BitsPerByte` and `BytesPerWord`.

Its value range is `[0..POW2(BitsPerByte*BytesPerWord)-1]`.

Whole number literals are compatible with type `WORD`.


### LONGWORD ###

Type `LONGWORD` is a machine type.

It represents a storage unit equivalent to the size of the largest machine register of the target architecture.

Its bit width is defined by constants `BitsPerByte` and `BytesPerLongWord`.

Its value range is `[0..POW2(BitsPerByte*BytesPerLongWord)-1]`.

Whole number literals are compatible with type `LONGWORD`.


### ADDRESS ###

Type `ADDRESS` is a (semi-abstract) reference type.

It represents the addressable memory space available to the Modula-2 runtime environment.

Its bit width is defined by constant `BitsPerAddress`.

Its value range is `[0..POW2(BitsPerAddress)-1]`.

Whole number literals and `NIL` are compatible with type `ADDRESS`.

#### Address Mapping ###

On platforms where the smallest addressable storage unit is eight bits, type `ADDRESS` represents machine addresses of the target architecture. On (legacy) platforms where the smallest addressable unit is not eight bits, the type represents abstract addresses that need to be mapped to the platform’s actual address space. On such platforms, address mapping is implementation defined.

Regardless of the underlying architecture, type `ADDRESS` is classified as a machine type.


#### Dual Representation ####

Type `ADDRESS` exhibits type duality. It is presented both as a pointer type and as an octet sequence. It may thus be thought of as having two overlapping definitions
```Modula-2
TYPE ADDRESS = (* Pseudo-Definition *)
| POINTER TO OCTET
| OCTETSEQ [POW2(BitsPerAddress)]
END; (* ADDRESS *)
```

##### Presentation as a Pointer #####

An entity `a` of type `ADDRESS` may be dereferenced using the `^` operator. An expression of the form `a^` is of type `OCTET` and represents the octet value stored at address `a`.
```Modula-2
adr := UNSAFE.ADR(x);
WRITE "octet value at address ", adr, " is ", adr^;
```

##### Presentation as a Stream #####

An entity `a` of type `ADDRESS` may also be referenced by subscript. An expression of the form `a[n]` is of type `OCTET` and represents the octet value stored at address `a+n`, where `n` is an offset of type `LONGCARD`. Negative indices are not supported.
```Modula-2
adr := UNSAFE.ADR(x);
WRITE "octet value at address ", adr, "[", offset, "] is ", adr[offset];
```

### Casting Formal Types ###

Import of module `UNSAFE` enables the use of casting formal type syntax `CAST` `ADDRESS` and `CAST` `OCTETSEQ` within the importing module scope. Without such import the syntax is unavailable and any attempt to use it will cause a syntax error at compile time.

#### CAST ADDRESS ####

An argument passed to a parameter of formal type `CAST` `ADDRESS` is cast to type `ADDRESS`. That is, within the body of the procedure, the argument is interpreted as a value of type `ADDRESS`. It must be of a pointer type.
```Modula-2
PROCEDURE Allocate ( VAR ptr : CAST ADDRESS; size : LONGCARD );
...
TYPE FooPtr = POINTER TO Foo; VAR foo : FooPtr;
Allocate(foo, TSIZE(Foo));
```
All pointer types are passing compatible to formal type `CAST` `ADDRESS`.

#### CAST OCTETSEQ ####

An argument passed to a parameter of formal type `CAST` `OCTETSEQ` is cast to an octet sequence*. That is, within the body of the procedure, the parameter is interpreted as a stream of values of type OCTET , individually addressable by subscript. The argument may be of any type.

[*] This replaces the implicit casting semantics of `ARRAY` `OF` `WORD` and `ARRAY` `OF` `LOC` in earlier versions of Modula-2.

```Modula-2
PROCEDURE HexDump ( dataSeq : CAST OCTETSEQ );
...
VAR foo : Foo; bar : Bar; baz : Baz;
HexDump(foo), HexDump(bar); HexDump(baz);
```
Any entity regardless of its type is passing compatible to formal parameters of type `CAST` `OCTETSEQ`, but a parameter of type `OCTETSEQ` is passing compatible only to formal parameters of type `OCTETSEQ`.

When an argument is passed to a parameter of formal type `CAST` `OCTETSEQ`, the allocation size of the argument is passed as a hidden parameter of type `LONGCARD` immediately before the casting parameter.
```Modula-2
PROCEDURE HexDump ( (*hidden size : LONGCARD;*) dataSeq : CAST OCTETSEQ );
```
The value of the hidden parameter may be obtained within the procedure body by calling function `LENGTH` with the identifier of the casting parameter as its argument.
```Modula-2
LENGTH(dataSeq) (* number of octets passed to dataSeq *)
```

Operations on parameters of type `OCTETSEQ` are strictly limited to subscript, `FOR` iteration, `ADR()` , `CAST()` and `LENGTH()`. The limitation does not apply to the octet values of an octet sequence parameter.

##### Addressing by Subscript #####

The values of an octet sequence parameter are addressable by subscript. Negative indices are not supported.
```Modula-2
WRITE "octet value at index ", index, " is ", dataSeq[index];
```

##### Iteration by FOR Loop #####

An octet sequence parameter is iterable by `FOR` loop.
```Modula-2
PROCEDURE HexDump ( VAR dataSeq : CAST OCTETSEQ );
BEGIN
  FOR value IN dataSeq DO
    WRITE value, " "
  END (* FOR *)
  WRITE "\n", LENGTH(dataSeq), " values\n"
END HexDump;
```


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
