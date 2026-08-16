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
pragmaFile := ( blockComment* implDefinedPragma* )* ;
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
