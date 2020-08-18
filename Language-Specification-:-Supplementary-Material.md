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

