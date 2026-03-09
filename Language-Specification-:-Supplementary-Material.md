# Supplementary Material #

Library interfaces **not** included in the printed edition.

## Templating ##

Libraries expanding placeholders in templates.

### StringTE, UniStringTE ###

```Modula-2
INTERFACE MODULE <#StringTypeIdent#>TE;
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
INTERFACE MODULE <#TitlecasedCharTypeIdent#>RegexIO;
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
INTERFACE MODULE <#TitlecasedCharTypeIdent#>RegexConv;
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
INTERFACE MODULE FPChannel;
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
  Open : PROCEDURE ( FPChannel; (*filename:*) CONST ARRAY OF CHAR; FileMode; VAR IOStatus );
  OpenWithBufferSize :
    PROCEDURE ( FPChannel; (*filename:*) CONST ARRAY OF CHAR; FileMode; IOSize; VAR IOStatus );
  ReOpen : PROCEDURE ( FPChannel; FileMode );
  (* method slots for access mode and filename query *)
  modeOf : PROCEDURE ( FPChannel ) : FileMode;
  nameLen : PROCEDURE ( FPChannel ) : LONGCARD;
  GetName : PROCEDURE ( FPChannel; (*filename:*) VAR ARRAY OF CHAR );
  (* positioning *)
  isValidPos : PROCEDURE ( FPChannel; FilePos ) : FilePos;
  lastValidSetPos : PROCEDURE ( FPChannel ) : FilePos;
  SetPos : PROCEDURE ( FPChannel; (*position:*) FilePos );
  Advance : PROCEDURE ( FPChannel; (*offset:*) FilePos );
  Rewind : PROCEDURE ( FPChannel );
  handle : FilePtrIO.File (* file handle is a file pointer *)
END (*Descriptor*)
END FPChannel.
```

### FDChannel ###

```Modula-2
INTERFACE MODULE FDChannel;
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
  Open : PROCEDURE ( FDChannel; (*filename:*) CONST ARRAY OF CHAR; FileMode; VAR IOStatus );
  ReOpen : PROCEDURE ( FDChannel; FileMode );
  (* method slots for access mode and filename query *)
  modeOf : PROCEDURE ( FDChannel ) : FileMode;
  nameLen : PROCEDURE ( FDChannel ) : LONGCARD;
  GetName : PROCEDURE ( FDChannel; (*filename:*) VAR ARRAY OF CHAR );
  (* positioning *)
  isValidPos : PROCEDURE ( FDChannel; FilePos ) : FilePos;
  lastValidSetPos : PROCEDURE ( FileDescChannel ) : FilePos;
  SetPos : PROCEDURE ( FDChannel; (*position:*) FilePos );
  Advance : PROCEDURE ( FDChannel; (*offset:*) FilePos );
  Rewind : PROCEDURE ( FDChannel );
  handle : FileDescIO.File (* file handle is a token, falsely called "file descriptor" *)
END; (*Descriptor*)
END FDChannel.
```

## Character Sets ##

### CharSet ###

```Modula-2
INTERFACE MODULE CharSet;
CONST [TLIMIT] Capacity = ORD(TMAX(CHAR));
TYPE CharSet = OPAQUE [Capacity DIV 8];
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
INTERFACE MODULE CharSetIO;
IMPORT CharSet, IOChannel;
PROCEDURE [READ] Read ( chan : IOChannel; VAR value : CharSet );
PROCEDURE [WRITE] Write ( chan : IOChannel; value : CharSet );
PROCEDURE [WRITE#] WriteF ( chan : IOChannel; CONST fmtStr : ARRAY OF CHAR; value : CharSet );
END CharSetIO.
```

## Numeric Subrange Types ##

### Quartet ###

```Modula-2
INTERFACE MODULE QUARTET;
TYPE QUARTET = [0..15] OF OCTET;
END QUARTET.
```

### Septet ###

```Modula-2
INTERFACE MODULE SEPTET;
TYPE SEPTET = [0..127] OF OCTET;
END SEPTET.
```

### POSINT ###

```Modula-2
INTERFACE MODULE POSINT;
TYPE POSINT = [0..TMAX(INTEGER)] OF INTEGER;
END POSINT.
```

### LONGPOSINT ###

```Modula-2
INTERFACE MODULE LONGPOSINT;
TYPE LONGPOSINT = [0..TMAX(LONGINT)] OF LONGINT;
END LONGPOSINT.
```

## Legacy Functions ##

### Legacy ###

```Modula-2
INTERFACE MODULE Legacy;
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
INTERFACE MODULE ATOMIC; (* OPTIONAL *)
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
INTERFACE MODULE ASSEMBLER; (* OPTIONAL *)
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

### ARM ###

```Modula-2
CONST ARCH = "arm";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15 );
```

### Atmel AVR ###

```Modula-2
CONST ARCH = "avr";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, x, y, z, rampx, rampy, rampz, rampd, eind );
```

### Intel MCS-51 (aka 8051) ###

```Modula-2
CONST ARCH = "i8051";
TYPE REGISTER = ( a, b, r0, r1, r2, r3, r4, r6, r7, dp, sp, psw );
```

### Intel IA-32 (aka x86) ###

```Modula-2
CONST ARCH = "x86";
TYPE REGISTER = ( ah, al, bh, bl, ch, cl, dh, dl, ax, bx, cx, dx, eax, ebx, ecx, edx, cs, ds, es, fs, gs,
  ss, di, si, bp, sp, ip, edi, esi, ebp, esp, eip, eflags, xmm0, xmm1, xmm2, xmm3, xmm4, xmm5, xmm6, xmm7,
  xmm8, xmm9, xmm10, xmm11, xmm12, xmm13, xmm14, xmm15, ymm0, ymm1, ymm2, ymm3, ymm4, ymm5, ymm6, ymm7,
  ymm8, ymm9, ymm10, ymm11, ymm12, ymm13, ymm14, ymm15 );
```

### LatticeMico32 ###

```Modula-2
CONST ARCH = "lm32";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, gp, fp, sp, ra, ea, ba, pc, ie, im, ip, icc,
  dcc, cc, cfg, eba );
```


### Xilinx MicroBlaze ###

```Modula-2
CONST ARCH = "microblaze";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, pc, msr, ear, esr, btr, fsr, edr, pid, zpr,
  tlblo, tlbhi, tlbx, tlbsx, pvr0, pvr1, pvr2, pvr3, pvr4, pvr5, pvr6, pvr7, pvr8, pvr9, pvr10, pvr11 );
```


### MIPS ###

```Modula-2
CONST ARCH = "mips";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, zero, at, v0, v1, a0, a1, a2, a3, t0, t1, t2,
  t3, t4, t5, t6, t7, s0, s1, s2, s3, s4, s5, s6, s7, t8, t9, k0, k1, gp, sp, fp, ra, s8 );
```

### Motorola M68K and ColdFire ###

```Modula-2
CONST ARCH = "m68k";
TYPE REGISTER = ( d0, d1, d2, d3, d4, d5, d6, d7, a0, a1, a2, a3, a4, a5, a6, a7, a7tick,
  sp, usp, ssp, pc, ccr );
```

### Texas Instruments MSP430 ###

```Modula-2
CONST ARCH = "msp430";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15 );
```

### Altera Nios II ###

```Modula-2
CONST ARCH = "nios2";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, zero, at, et, bt, gp, sp, fp, ea, ba, ra );
```

### IBM PowerPC ###

```Modula-2
CONST ARCH = "ppc64";
TYPE REGISTER = ( r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15, r16, r17, r18, r19,
  r20, r21, r22, r23, r24, r25, r26, r27, r28, r29, r30, r31, fr0, fr1, fr2, fr3, fr4, fr5, fr6, fr7, fr8,
  fr9, fr10, fr11, fr12, fr13, fr14, fr15, fr16, fr17, fr18, fr19, fr20, fr21, fr22, fr23, fr24, fr25, fr26,
  fr27, fr28, fr29, fr30, fr31, cr, lr, ctr, xer, fpscr, pc );
```

### Berkeley University RISC-V ###

```Modula-2
CONST ARCH = "riscv";
TYPE REGISTER = ( x0, x1, x2, x3, x4, x5, x6, x7, x8, x9, x10, x11, x12, x13, x14, x15, x16, x17, x18, x19,
  x20, x21, x22, x23, x24, x25, x26, x27, x28, x29, x30, x31, f0, f1, f2, f3, f4, f5, f6, f7, f8, f9, f10,
  f11, f12, f13, f14, f15, f16, f17, f18, f19, f20, f21, f22, f23, f24, f25, f26, f27, f28, f29, f30, f31 );
```

### Fujitsu/Oracle/Sun SPARC ###

```Modula-2
CONST ARCH = "sparc";
TYPE REGISTER = ( g0, g1, g2, g3, g4, g5, g6, g7, g8, g9, g10, g11, g12, g13, g14, g15, g16, g17, g18, g19,
  g20, g21, g22, g23, g24, g25, g26, g27, g28, g29, g30, g31 );
```

### Zilog Z80/eZ80 ###

```Modula-2
CONST ARCH = "z80";
TYPE REGISTER = ( A, F, B, C, D, E, H, L, Atick, Ftick, Btick, Ctick, Dtick, Etick, Htick, Ltick, BC, DE, HL,
  BCtick, DEtick, HLtick, PC, SPS, SPL, I, MBASE, ADL, MADL, IEF1, IEF2, R, IXH, IXL, IXL, IYL, IX, IY );
```

Legal Notice: Any trademarks mentioned are the property of their respective owners and mentioned here only for reference.


## Foreign Identifier Option ##

While the `FFIDENT` pragma is perfectly adequate for mapping Modula-2 identifiers to foreign API identifiers, the ability to define or declare certain foreign identifiers directly may be desirable on some platforms where the use of such identifiers is ubiquitous such as is the case on OpenVMS. For this purpose an optional language extension is specified below.

### Foreign Identifiers ###

In addition to letters and digits, a foreign identifier may contain leading, non-trailing, non-consecutive `$` characters and non-leading, non-trailing, non-consecutive `_` characters.

```antlr
ForeignIdent :=
  ’$’ ( Letter | Digit ) ForeignIdentTail* | StdIdent ForeignIdentTail+ ;
ForeignIdentTail :=
  ( ’$’ | ’_’ ) ( Letter | Digit )+ ;
```
Foreign identifiers must be disabled by default. Their use must be enabled by compiler option.

### Caution ###

The use of foreign identifiers will render source code **non-portable**.

The use of pragma `FFIDENT` should therefore be given preference.

### Implementation Notes ###

This language extension should only be deployed on implementations for platforms where the use of foreign identifiers is ubiquitous in the platform’s operating system API.

If this language extension is deployed, it should be implemented **exactly** as specified in order to prevent potential conflicts with the Modula-2 core language not only at present but also in the future.

An implementation that provides this language extension should also provide a compiler switch to issue compile time infor- mational messages for each use of a foreign identifier so that these uses can be easily located.


## Compiler Presets Pragma Option ##

A language processor may provide implementation defined pragmas to control compiler settings. It may then provide the compiler presets pragma to read such pragmas from an external file. Provision is **optional**. 

### Pragma PRESETS ###

A `PRESETS` pragma may be placed anywhere before or after a token in a compilation unit. It represents a directive to read and apply compiler settings from a pragma file. The `PRESETS` pragma lists one or more pragma files without their suffixes. A compile time warning shall be emitted if a given pragma file cannot be found.


```antlr
PresetsPragma := ’<*’ PRESETS '=' identList ’*>’ ;
```

```Modula-2
MODULE Main; <*PRESETS=common, fooproj*>
```

A pragma file may contain any number of block comments and any number of implementation defined pragmas for compiler settings, in any order, but not any other syntax.

```antlr
pragmaFile := ( blockComment* implDefinedPragma+ blockComment* )* ;
```

The filename of a pragma file consists of its basename, the short identifier of the language processor and a suffix identifying the file as a pragma file. Each supporting language processor shall automatically select pragma files whose implementation identifier matches that of the processor.

```antlr
pragmaFileName := basename '.' compilerID '.prag'
```

## Debugging Aid ##

During debugging it is useful to temporarily disable sections of source code. However, comment delimiters should categorically **never** be used for this purpose. Instead, language processors should provide syntax specifically for this purpose.

### Disabling Source Code ###

```antlr
DisabledCodeSection :=
  ’?<’ /* strictly in first column of a line */
  ( AnyPrintable | BlockComment | EndOfLine )*
  ’>?’ /∗ strictly in first column of a line ∗/ ;
AnyPrintable := 0u20 .. 0u7E ; /* greedy */
```

Where a language processor distinguishes between debug and production builds, the syntax should be automatically enabled when compiling in debug mode and disabled when compiling in production mode.

For every disabled section of source code a compile time warning should be emitted.
