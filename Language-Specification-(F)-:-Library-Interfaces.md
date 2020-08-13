# Library Interfaces #

## Standard Library ##

### Status ###
```Modula-2
DEFINITION MODULE Status;
(* Status Root Type *)
TYPE Status = RECORD ( NIL )
  failed : BOOLEAN
END; (*Status*)
END Status.
```

### StatusCode ###
```Modula-2
DEFINITION MODULE StatusCode;
(* Status−Code Base Type *)
TYPE StatusCode = ( Success, Failure );
END StatusCode.
```

## Characters ##

### ISO646 ###
```Modula-2
DEFINITION MODULE ISO646;
CONST (* Control Codes *)
  NUL=0u0; SOH=0u1; STX=0u2; ETX=0u3; EOT=0u4; ENQ=0u5; ACK=0u6; BEL=0u7; BS=0u8; TAB=0u9; LF=0u0A;
  VT=0u0B; FF=0u0C; CR=0u0D; SO=0u0E; SI=0u0F; DLE=0u10; DC1=0u11; DC2=0u12; DC3=0u13; DC4=0u14; NAK=0u15;
  SYN=0u16; ETB=0u17; CAN=0u18; EN=0u19; SUB=0u1A; ESC=0u1B; FS=0u1C; GS=0u1D; RS=0u1E; US=0u1F; DEL=0u7F;
CONST (* Printables *)
  SP=0u20; Exclamation=0u21; DoubleQuote=0u22; Octothorpe=0u23; Dollar=0u24; Percent=0u25; Ampersand=0u26;
  SingleQuote=0u27; LeftParenthesis=0u28; RightParenthesis=0u29; Asterisk=0u2A; Plus=0u2B; Comma=0u2C;
  Minus=0u2D; Period=0u2E; Solidus=0u2F; Colon=0u3A; Semicolon=0u3B; Less=0u3C; Equals=0u3D; Greater=0u3E;
  QuestionMark=0u3F; AtSign=0u40; LeftBracket=0u5B; Backslash=0u5C; RightBracket=0u5D; Caret=0u5E;
  Lowline=0u5F; Backquote=0u60; LeftBrace=0u7B; VerticalBar=0u7C; RightBrace=0u7D; Tilde=0u7E;
CONST (* Common Synonyms *)
  Whitespace=SP; Apostrophe=SingleQuote; LeftParen=LeftParenthesis; RightParen=RightParenthesis;
  HyphenMinus=Minus; Dot=Period; Slash=Solidus; LeftAngularBracket=Less; RightAngularBracket=Greater;
END ISO646.
```

### Char, Unichar ###
```Modula-2
DEFINITION MODULE <#TitlecasedCharTypeIdent#>;
PROCEDURE isDigit ( ch : <#CharTypeIdent#> ) : BOOLEAN; (* any digit *)
PROCEDURE isLetter ( ch : <#CharTypeIdent#> ) : BOOLEAN; (* any letter *)
PROCEDURE isLower ( ch : <#CharTypeIdent#> ) : BOOLEAN; (* any lowercase letter *)
PROCEDURE isUpper ( ch : <#CharTypeIdent#> ) : BOOLEAN; (* any uppercase letter *)
PROCEDURE isControl ( ch : <#CharTypeIdent#> ) : BOOLEAN; (* 0u0..0u2F or 0u7F *)
PROCEDURE isAlphaNum ( ch : <#CharTypeIdent#> ) : BOOLEAN; (* any digit or letter *)
PROCEDURE isPrintable ( ch : <#CharTypeIdent#> ) : BOOLEAN; (* any non−alpha−numeric printable *)
PROCEDURE toLower ( ch : <#CharTypeIdent#> ) : <#CharTypeIdent#>;
  (* returns argument transformed to lowercase *)
PROCEDURE toUpper ( ch : <#CharTypeIdent#> ) : <#CharTypeIdent#>;
  (* returns argument transformed to uppercase *)
END <#TitlecasedCharTypeIdent#>.
```
Replace `<#TitlecasedCharTypeIdent#>` with `Char` / `Unichar` , and `<#CharTypeIdent#>` with `CHAR` / `UNICHAR`.


## Collation Order ##

Collation libraries bind custom collation tables to the language processor’s internal table used by function `COLLATION()`.

Library collation tables contain the collation indices for characters in range `[0u20..0u7E]`. Control characters are excluded.

### AsciiCollation ###
```Modula-2
DEFINITION MODULE AsciiCollation;
(* ASCII Collation Order *)
CONST [COLLATION] Order = { 0..94 }; (* 95 values *)
END AsciiCollation.
```

### EbcdicCollation ###
```Modula-2
(* EBCDIC Collation Order *)
CONST [COLLATION] Order = { 0, 6, 25, 21, 7, 15, 5, 23, 3, 9, 8, 4, 14, 11, 1, 12, 85, 86, 87, 88, 89, 90,
  91, 92, 93, 94, 20, 10, 2, 24, 17, 18, 22, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71,
  72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 54, 84, 55, 53, 16, 19, 26, 27, 28, 29, 30, 31, 32, 33, 34,
  35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 56, 13, 83, 52 }; (* 95 values *)
END EbcdicCollation.
```

## Dynamic Strings ##

### String, UniString ###

Template for dynamic string libraries `String` and `UniString`.

```Modula-2
DEFINITION MODULE <#StringTypeIdent#>;
TYPE <#StringTypeIdent#> = OPAQUE;
CONST [TLIMIT] = CapacityLimit 0;
PROCEDURE [NEW] New ( VAR s : <#StringTypeIdent#> );
PROCEDURE [NEW+] NewWithStr ( VAR s : <#StringTypeIdent#>; CONST initStr : ARRAY OF <#CharTypeIdent#> );
PROCEDURE [NEW#] NewWithCapacity ( VAR s : <#StringTypeIdent#>; capacity : LONGCARD );
PROCEDURE [RETAIN] Retain ( VAR s : <#StringTypeIdent#> );
PROCEDURE [RELEASE] Release ( VAR s : <#StringTypeIdent#> );
PROCEDURE [@ATVALUE] charAtIndex ( CONST s : <#StringTypeIdent#>; atIndex : LONGCARD ) : <#CharTypeIdent#>;
PROCEDURE [@ATSTORE] storeAtIndex ( VAR s : <#StringTypeIdent#>; atIndex : LONGCARD; ch : <#CharTypeIdent#> );
PROCEDURE [LENGTH] length ( CONST s : <#StringTypeIdent#> ) : LONGCARD;
PROCEDURE [APPEND] AppendChars ( VAR s : <#StringTypeIdent#>; CONST chars : ARRAY OF <#CharTypeIdent#> );
PROCEDURE [@ATINSERT] InsertChars
  ( VAR s : <#StringTypeIdent#>; atIndex : LONGCARD; CONST chars : ARRAY OF <#CharTypeIdent#> );
PROCEDURE [@ATREMOVE] RemoveChars ( VAR s : <#StringTypeIdent#>; startIndex, endIndex : LONGCARD );
END <#StringTypeIdent#>.
```
Replace `<#TypeIdent#>` with desired name, `<#KeyTypeIdent#>` with key type and `<#ValueTypeIdent#>` with value type.


## Math ##

### CardinalMath, LongCardMath ###

Template* for `CARDINAL` and `LONGCARD` math libraries `CardinalMath` and `LongCardMath`.

```Modula-2
DEFINITION MODULE <#TitlecasedTypeIdent#>Math;
PROCEDURE power ( n, exponent : <#TypeIdent#> ) : <#TypeIdent#>; (* n to the power of exponent *)
PROCEDURE digitCount ( n : <#TypeIdent#> ) : CARDINAL; (* number of digits of n in decimal notation *)
END <#TitlecasedTypeIdent#>Math.
```

### IntegerMath, LongIntMath ###

Template* for `INTEGER` and `LONGINT` math libraries `IntegerMath` and `LongIntMath`.

```Modula-2
DEFINITION MODULE <#TitlecasedTypeIdent#>Math;
PROCEDURE fdiv ( a, n : <#TypeIdent#> ) : <#TypeIdent#>; (* floored integer division *)
PROCEDURE fmod ( a, n : <#TypeIdent#> ) : <#TypeIdent#>; (* modulus of floored integer division *)
PROCEDURE tdiv ( a, n : <#TypeIdent#> ) : <#TypeIdent#>; (* truncated integer division *)
PROCEDURE tmod ( a, n : <#TypeIdent#> ) : <#TypeIdent#>; (* modulus of truncated integer division *)
PROCEDURE power ( i, exponent : <#TypeIdent#> ) : <#TypeIdent#>; (* i to the power of exponent *)
PROCEDURE digitCount ( i : <#TypeIdent#> ) : CARDINAL; (* number of digits of i in decimal notation *)
END <#TitlecasedTypeIdent#>Math.
```

### RealMath, LongRealMath ###

Template* for `REAL` and `LONGREAL` math libraries `RealMath` and `LongRealMath`.

```Modula-2
DEFINITION MODULE <#TitlecasedTypeIdent#>Math;
CONST
  e = 2.7182818284590452353602874713526;
  pi = 3.1415926535897932384626433832795;
  phi = 1.6180339887498948482045868343656;
  tau = 6.2831853071795864769252867665590;
PROCEDURE frac ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* fractional part of r*)
PROCEDURE ceil ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* ⌈r⌉ *)
PROCEDURE floor ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* ⌊r⌋ *)
PROCEDURE trunc ( r : <#TypeIdent#>; n : CARDINAL ) : <#TypeIdent#>; (* truncation of r to n places *)
PROCEDURE round ( r : <#TypeIdent#>; n : CARDINAL ) : <#TypeIdent#>; (* rounding of r to n places *)
PROCEDURE inv ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* multiplicative inverse of r *)
PROCEDURE power ( r, exponent : <#TypeIdent#> ) : <#TypeIdent#>; (* r to the power of exponent *)
PROCEDURE sqrt ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* square root of r *)
PROCEDURE ln ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* natural logarithm of r *)
PROCEDURE log ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* base−10 logarithm of r *)
PROCEDURE sin ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* sine of r *)
PROCEDURE cos ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* cosine of r *)
PROCEDURE tan ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* tangent of r *)
PROCEDURE arcsin ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* arcsine of r *)
PROCEDURE arccos ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* arccosine of r *)
PROCEDURE arctan ( r : <#TypeIdent#> ) : <#TypeIdent#>; (* arctangent of r *)
END <#TitlecasedTypeIdent#>Math.
```

[*] Replace `<#TypeIdent#>` with type identifier and `<#TitlecasedTypeIdent#>` with titlecase transformed type identifier.


## Memory Allocation ##

The storage library binds allocation and deallocation procedures to primitives `@ALLOC` and `@DEALLOC`.

### Storage ###

```Modula-2
DEFINITION MODULE Storage;
(* Allocates memory block of <size> octets and passes its address back in p. *)
PROCEDURE [@ALLOC] Allocate ( VAR p : CAST ADDRESS; size : LONGCARD );
(* Deallocates memory block pointed to by p and passes NIL back in p. *)
PROCEDURE [@DEALLOC] Deallocate ( VAR p : CAST ADDRESS );
END Storage.
```