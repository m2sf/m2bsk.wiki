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