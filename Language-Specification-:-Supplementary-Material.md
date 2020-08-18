# Supplementary Material #

Library interfaces **not** included in the printed edition.

## Templating ##

Libraries expanding placeholders in templates.

### StringTE, UniStringTE ###

```Modula-2
DEFINITION MODULE <#StringTypeIdent#>TE;
IMPORT <#StringTypeIdent#>, Status;
CONST MaxKeyLength = 32;
TYPE Key = ARRAY MaxKeyLength OF CHAR;
CONST MaxValueLength = 80;
TYPE Value = ARRAY MaxValueLength OF <#CharTypeIdent#>;
TYPE KeyValuePair = RECORD
key : Key; value : Value END; (*KeyValuePair*)
PROCEDURE expandWithList
  ( CONST template, openingDelim, closingDelim : ARRAY OF <#CharTypeIdent#>;
    list : ARGLIST OF KeyValuePair; VAR status : Status ) : String;
PROCEDURE expandWithDict
  ( CONST template, openingDelim, closingDelim : ARRAY OF <#CharTypeIdent#>;
    dict : KeyValueDict; VAR status : Status ) : String;
END <#StringTypeIdent#>TE.
```
Replace `<#StringTypeIdent#>` with `String` / `UniString` and `<#CharTypeIdent#>` with `CHAR` / `UNICHAR`.


## Regular Expression IO ##

Libraries for IO through regular expressions.

### CharRegexIO, UnicharRegexIO ###

```Modula-2
DEFINITION MODULE <#TitlecasedCharTypeIdent#>RegexIO;
IMPORT IOChannel, <#TitlecasedCharTypeIdent#>RegexNFA, RegexStatus;
PROCEDURE SkipMatchingStr
  ( chan : IOChannel; nfa : <#TitlecasedCharTypeIdent#>RegexNFA; VAR status : RegexStatus );
PROCEDURE ReadMatchingStr
  ( chan : IOChannel; nfa : <#TitlecasedCharTypeIdent#>RegexNFA;
VAR str : ARRAY OF <#CharTypeIdent#>; VAR status : RegexStatus );
PROCEDURE WriteMatchingStr
  ( chan : IOChannel; nfa : <#TitlecasedCharTypeIdent#>RegexNFA;
    CONST str : ARRAY OF <#CharTypeIdent#>; VAR status : RegexStatus );
```
Replace `<#CharTypeIdent#>` with `CHAR` / `UNICHAR` and `<#TitlecasedCharTypeIdent#>` with `Char` / `Unichar`.


## Regular Expression Conversion ##

Libraries for converting regular expressions between AWK and Modula-2.

### CharRegexConv, UnicharRegexConv ###

```Modula-2
DEFINITION MODULE <#TitlecasedCharTypeIdent#>RegexConv;
IMPORT <#StringTypeIdent#>, RegexStatus;
PROCEDURE akwToM2 ( CONST awkRe : ARRAY OF <#CharTypeIdent#>; VAR status : RegexStatus ) : <#StringTypeIdent#>;
PROCEDURE m2ToAwk ( CONST m2Re : ARRAY OF <#CharTypeIdent#>; VAR status : RegexStatus ) : <#StringTypeIdent#>;
END <#TitlecasedCharTypeIdent#>RegexConv.
```
Replace `<#StringTypeIdent#>` with `String` / `UniString` and `<#TitlecasedCharTypeIdent#>` with `Char` / `Unichar`.


## Alternative File Channels ##

File channels bypassing the `FileIO` abstraction layer.

### FPChannel ###

```Modula-2
DEFINITION MODULE FPChannel;
(* FilePtrIO Specific IO Channel Type *)
IMPORT IOChannel, IOStatus, FileMode, IOSize, FilePtrIO;
TYPE FPChannel = POINTER TO Descriptor;
PROCEDURE [NEW] New ( VAR chan : FPChannel ); (* allocates channel, initialises method slots *)
PROCEDURE [RETAIN] Retain ( VAR chan : FPChannel ); (* prevents inadvertent closing of channel *)
PROCEDURE [RELEASE] Release ( VAR chan : FPChannel ); (* closes channel when refcount is zero *)
PROCEDURE isFPChannel ( chan : IOChannel ) : BOOLEAN;
CONST DefaultBufferSize = FilePtrIO.DefaultBufferSize;
TYPE FilePos = ALIAS OF IOSize;
TYPE Descriptor = RECORD ( IOChannel )
  (* inherits generic channel method slots *)
  (* FPChannel specific method slots *)
  Open : PROCEDURE ( FPChannel, (*filename:*) CONST ARRAY OF CHAR, FileMode, VAR IOStatus );
  OpenWithBufferSize :
    PROCEDURE ( FPChannel, (*filename:*) CONST ARRAY OF CHAR, FileMode, IOSize, VAR IOStatus );
  ReOpen : PROCEDURE ( FPChannel, FileMode );
  (* method slots for access mode and filename query *)
  modeOf : PROCEDURE ( FPChannel ) : FileMode;
  nameLen : PROCEDURE ( FPChannel ) : LONGCARD;
  GetName : PROCEDURE ( FPChannel, (*filename:*) VAR ARRAY OF CHAR );
  (* positioning *)
  isValidPos : PROCEDURE ( FPChannel, FilePos ) : FilePos;
  lastValidSetPos : PROCEDURE ( FPChannel ) : FilePos;
  SetPos : PROCEDURE ( FPChannel, (*position:*) FilePos );
  Advance : PROCEDURE ( FPChannel, (*offset:*) FilePos );
  Rewind : PROCEDURE ( FPChannel );
  handle : FilePtrIO.File (* file handle is a file pointer *)
END (*Descriptor*)
END FPChannel.
```

### FDChannel ###

```Modula-2
DEFINITION MODULE FDChannel;
(* FileDescIO Specific IO Channel Type *)
IMPORT IOChannel, IOStatus, FileMode, IOSize, FileDescIO;
TYPE FDChannel = POINTER TO Descriptor;
PROCEDURE [NEW] New ( VAR chan : FDChannel ); (* allocates channel, initialises method slots *)
PROCEDURE [RETAIN] Retain ( VAR chan : FDChannel ); (* prevents inadvertent closing of channel *)
PROCEDURE [RELEASE] Release ( VAR chan : FDChannel ); (* closes channel when refcount is zero *)
PROCEDURE isFDChannel ( chan : IOChannel ) : BOOLEAN;
TYPE FilePos = ALIAS OF IOSize;
TYPE Descriptor = RECORD ( IOChannel )
  (* inherits generic channel method slots *)
  (* FDChannel specific method slots *)
  Open : PROCEDURE ( FDChannel, (∗filename:∗) CONST ARRAY OF CHAR, FileMode, VAR IOStatus );
  ReOpen : PROCEDURE ( FDChannel, FileMode );
  (* method slots for access mode and filename query *)
  modeOf : PROCEDURE ( FDChannel ) : FileMode;
  nameLen : PROCEDURE ( FDChannel ) : LONGCARD;
  GetName : PROCEDURE ( FDChannel, (*filename:*) VAR ARRAY OF CHAR );
  (* positioning *)
  isValidPos : PROCEDURE ( FDChannel, FilePos ) : FilePos;
  lastValidSetPos : PROCEDURE ( FileDescChannel ) : FilePos;
  SetPos : PROCEDURE ( FDChannel, (*position:*) FilePos );
  Advance : PROCEDURE ( FDChannel, (*offset:*) FilePos );
  Rewind : PROCEDURE ( FDChannel );
  handle : FileDescIO.File (* file handle is a token, falsely called "file descriptor" *)
END; (*Descriptor*)
END FDChannel.
```

## Character Sets ##

### CharSet ###

```Modula-2
DEFINITION MODULE CharSet;
TYPE CharSet = RECORD segment : OCTETSEQ [16] END;
(* element insertion and removal *)
PROCEDURE Insert ( VAR set : CharSet; chars : ARGLIST OF CHAR );
PROCEDURE InsertAll ( VAR set : CharSet );
PROCEDURE Remove ( VAR set : CharSet; chars : ARGLIST OF CHAR );
PROCEDURE RemoveAll ( VAR set : CharSet );
(* membership and subset tests *)
PROCEDURE isSubset ( CONST set1, set2 : CharSet ) : BOOLEAN;
PROCEDURE isSubsetOrEq ( CONST set1, set2 : CharSet ) : BOOLEAN;
PROCEDURE charsInSet ( CONST set : CharSet; chars : ARGLIST OF CHAR ) : BOOLEAN;
(* set operations *)
PROCEDURE setUnion ( CONST set1, set2 : CharSet ) : CharSet;
PROCEDURE setDiff ( CONST set1, set2 : CharSet ) : CharSet;
PROCEDURE interSect ( CONST set1, set2 : CharSet ) : CharSet;
PROCEDURE symDiff ( CONST set1, set2 : CharSet ) : CharSet;
END CharSet.
```

### CharSetIO ###

```Modula-2
DEFINITION MODULE CharSetIO;
IMPORT CharSet, IOChannel;
PROCEDURE [READ] Read ( chan : IOChannel; VAR value : CharSet );
PROCEDURE [WRITE] Write ( chan : IOChannel; value : CharSet );
PROCEDURE [WRITE#] WriteF ( chan : IOChannel; CONST fmtStr : ARRAY OF CHAR; value : CharSet );
END CharSetIO.
```

## Numeric Subrange Types ##

### Quartet ###

```Modula-2
DEFINITION MODULE QUARTET;
TYPE QUARTET = [0..15] OF OCTET;
END QUARTET.
```

### Septet ###

```Modula-2
DEFINITION MODULE SEPTET;
TYPE SEPTET = [0..127] OF OCTET;
END SEPTET.
```

### POSINT ###

```Modula-2
DEFINITION MODULE POSINT;
TYPE POSINT = [0..TMAX(INTEGER)] OF INTEGER;
END POSINT.
```

### LONGPOSINT ###

```Modula-2
DEFINITION MODULE LONGPOSINT;
TYPE LONGPOSINT = [0..TMAX(LONGINT)] OF LONGINT;
END LONGPOSINT.
```

## Legacy Functions ##

### Legacy ###

```Modula-2
DEFINITION MODULE Legacy;
(* primarily for documentation, actual use is discouraged *)
PROCEDURE CAP ( ch : CHAR ) : CHAR; (* better: replace with Char.toUpper() *)
PROCEDURE FLOAT ( i : INTEGER ) : REAL; (* better: replace with i::REAL *)
PROCEDURE TRUNC ( r : REAL ) : INTEGER; (* better: replace with RealMath.trunc(r)::INTEGER *);
(* PROCEDURE HIGH ( a : ARRAY OF T ); replace with COUNT(a)−1 *)
(* PROCEDURE HIGH ( str : ARRAY OF CHAR ); replace with LENGTH(str)−1 *)
(* PROCEDURE MAX/MIN ( x : T ); replace with TMAX/TMIN(x) *)
(* PROCEDURE SIZE ( T ); replace with TSIZE(T) *)
(* PROCEDURE VAL ( T, v ) : T; replace with v::T *)
(* PROCEDURE INC/DEC ( n ); replace with n++/n−− *)
(* PROCEDURE INCL/EXCL ( s, e ); replace with INSERT/REMOVE(s, e) *)
END Legacy.
```

## Atomic Operations ##

Built-in module `ATOMIC` provides type-safe atomic operations. Its provision is **optional**.

### ATOMIC ###

```Modula-2
DEFINITION MODULE ATOMIC; (* OPTIONAL *)
(* Atomic Operations *)
TYPE OPERATION =
  ( SWAP,    (* atomic swap *)
    CAS,     (* atomic compare and swap *)
    INC,     (* atomic increment *)
    DEC,     (* atomic decrement *)
    BWAND,   (* atomic bitwise AND *)
    BWNAND,  (* atomic bitwise NAND *)
    BWOR,    (* atomic bitwise OR *)
    BWXOR ); (* atomic bitwise XOR *)
PROCEDURE AVAIL ( op : OPERATION; bitwidth : CARDINAL ) : BOOLEAN;
(* Returns TRUE if the given operation is available for the given bitwidth,
   otherwise FALSE. The value of bitwidth must be a compile time expression. *)
PROCEDURE SWAP = ( VAR target : T; newVal : T ) : T;
(* Atomically writes newVal to target and returns the prior value of target.
   Both arguments must be of the same type. The return type matches the argument type. *)
PROCEDURE CAS ( VAR target : T; oldVal, newVal : T ) : T;
(* Atomically compares oldVal and target. If they match, newVal is written to
   target and oldVal is returned. Otherwise, the prior value of target is returned.
   All arguments must be of the same type. The return type matches the argument type. *)
PROCEDURE INC ( VAR target : T; increment : T ) : T;
(* Atomically increments target by increment and returns the prior value of target.
   Both arguments must be of the same type, which must be a built−in whole number type.
   The increment must be larger than zero. The returned type matches the target type. *)
PROCEDURE DEC ( VAR target : T; decrement : T ) : T;
(* Atomically decrements target by decrement and returns the prior value of target.
   Both arguments must be of the same type, which must be a built−in whole number type.
   The decrement must be larger than zero. The returned type matches the target type. *)
PROCEDURE BWAND ( VAR target : T; mask : T ) : T;
(* Atomically performs bitwise AND of target and mask, writes the result to target and
   returns the prior value of target. The arguments may be of a built−in whole number type
   or a record with an octet sequence field. The returned type matches the target type. *)
PROCEDURE BWNAND ( VAR target : T; mask : T ) : T;
(* Atomically performs bitwise NAND of target and mask, writes the result to target and
   returns the prior value of target. The arguments may be of a built−in whole number type
   or a record with an octet sequence field. The returned type matches the target type. *)
PROCEDURE BWOR ( VAR target : T; mask : T ) : T;
(* Atomically performs bitwise OR of target and mask, writes the result to target and
   returns the prior value of target. The arguments may be of a built−in whole number type
   or a record with an octet sequence field. The returned type matches the target type. *)
PROCEDURE BWXOR ( VAR target : T; mask : T ) : T;
(* Atomically performs bitwise XOR of target and mask, writes the result to target and
   returns the prior value of target. The arguments may be of a built−in whole number type
   or a record with an octet sequence field. The returned type matches the target type. *)
END ATOMIC.
```
Functions of module `ATOMIC` may not be assigned nor passed as arguments to any procedure, function or macro.


## Inline Assembler ##

Built-in module `ASSEMBLER` provides a target dependent inline assembler facility. Its provision is **optional**.

### ASSEMBLER ###

```Modula-2
DEFINITION MODULE ASSEMBLER; (* OPTIONAL *)
(* This module provides access to CPU registers and a raw machine code
 * inline facility. Use of this module is unsafe and non−portable.
 * All facilities are optional, subject to the following constraints:
 * o  module ASSEMBLER may not be provided void of any facilities
 * o  type REGISTER is required for SETREG and GETREG
 * o  SETREG and GETREG are required if macro CODE is provided
 * o  SETREG and GETREG may only be provided as a pair *)
CONST ARCH = <string constant with architecture name>;
TYPE REGISTER = <target architecture dependent enumeration type>;
(* Type REGISTER is a target architecture dependent enumeration
   with mnemonics for the target architecture’s registers. *)
(* Access to CPU registers *)
PROCEDURE SETREG( r : REGISTER; value : <ValueType> ) <*INLINE*>;
(* Copies <value> to register <r> where <value> may be of any type
   as long as TSIZE(ValueType) does not exceed the bitwidth of <r>. *)
PROCEDURE GETREG( r : REGISTER; VAR value : <ValueType> ) <*INLINE*>;
(* Copies the contents of <r> to <value> where <value> may be of any
type as long as the bitwidth of <r> does not exceed TSIZE(ValueType). *)
(* Raw machine code inline facility *)
PROCEDURE CODE( <arglist> ) <*INLINE*>;
(* Inserts the raw machine code represented by <arglist>. Its EBNF is:
 *   arglist := code ( ’,’ code )∗ ;
 *   code := <any constant expression of type [0..255] OF CARDINAL> ;
 * A compile time error occurs if any argument value is out of range. *)
END ASSEMBLER.
```
Procedures of module `ASSEMBLER` may not be assigned nor passed as arguments to any procedure, function or macro.

### AMD64 (aka x86-64)

```Modula-2
CONST ARCH = "amd64";
TYPE REGISTER = ( ah, al, bh, bl, ch, cl, dh, dl, ax, bx, cx, dx, eax, ebx, ecx, edx, cs, ds, es, fs, gs,
  ss, di, si, bp, sp, ip, edi, esi, ebp, esp, eip, eflags, rax, rbx, rcx, rdx, rsi, rdi, rsp, rbp, rflags,
  r8, r9, r10, r11, r12, r13, r14, r15, r8d, r9d, r10d, r11d, r12d, r13d, r14d, r15d, r8w, r9w, r10w, r11w,
  r12w, r13w, r14w, r15w, r8b, r9b, r10b, r11b, r12b, r13b, r14b, r15b, xmm0, xmm1, xmm2, xmm3, xmm4, xmm5,
  xmm6, xmm7, xmm8, xmm9, xmm10, xmm11, xmm12, xmm13, xmm14, xmm15, ymm0, ymm1, ymm2, ymm3, ymm4, ymm5,
  ymm6, ymm7, ymm8, ymm9, ymm10, ymm11, ymm12, ymm13, ymm14, ymm15 );
```