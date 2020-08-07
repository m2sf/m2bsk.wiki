# Lexical Entities #

## Reserved Words ##

### Classical Tokens ###

`ALIAS`, `AND`, `ARGLIST`, `ARRAY`, `BEGIN`, `CAPACITY`, `CASE`, `CAST`, `CONST`, `COPY`, `DEFINITION`,
`DIV`, `DO`, `ELSE`, `ELSIF`, `END`, `EXIT`, `FOR`, `IF`, `IMPLEMENTATION`, `IMPORT`, `IN`, `LOOP`, `MOD`,
`MODULE`, `NEW`, `NOT`, `OF`, `OPAQUE`, `OR`, `POINTER`, `PROCEDURE`, `READ`, `RECORD`, `RELEASE`, `REPEAT`,
`RETAIN`, `RETURN`, `SET`, `THEN`, `TO`, `TYPE`, `UNTIL`, `VAR`, `WHILE`, `WRITE`;

### Schroedinger's Tokens ###

Tokens that may represent a reserved word or an identifier. The ambiguity is resolved during syntax analysis.

`ADDRESS`. `CAPACITY`, `CAST`, `NIL`

See also [Schrödinger's token](https://www.semanticscholar.org/paper/Schr%C3%B6dinger-s-token-Aycock-Horspool/8ce9d8c6338874bf4b2413b6ce70778660822857)


## Special Symbols ##

### Delimiters ###
`(` `)` `[` `]` `{` `}` `'` `"`

### Punctuation ###
`.` `,` `:` `;` `=` `+` `*` `@` `|` `..` `:=` `++` `--` `.*`

### Operators ###
`=` `#` `>` `>=` `<` `<=` `+` `-` `&` `\` `*` `/` `::` `^` `.`

### Comment Delimiters ###
`!` `(*` `*)`

### Pragma Delimiters ###
`<*` `*>`

## Identifiers ##
Identifiers denote predefined or user defined names for syntactic entities. A standard Modula-2 identifier starts with a letter and may be followed by letters and digits.

```antlr
StdIdent := Letter ( Letter | Digit )* ;
```
### Foreign Identifiers ###

A foreign identifier may also contain leading, non-trailing, non-consecutive `$` characters and non-leading, non- trailing, non-consecutive `_` characters. Foreign identifiers are used to provide APIs written in Modula-2 that must conform to a foreign API naming convention.*

```antlr
ForeignIdent :=
  '$' ( Letter | Digit ) ForeignIdentTail* | StdIdent ForeignIdentTail+ ;

ForeignIdentTail :=
  ( '$' | '_' ) ( Letter | Digit )+ ;
```

[*] When interfacing to foreign APIs, the `FFIDENT` pragma is used for identifier mapping instead.

## Numeric Literals ##
Numeric literals denote numeric values, either real number values, whole number values or character code values.

### Real Numbers ###
Real number values are always given in decimal notation, start with an [integral part](https://github.com/m2sf/m2bsk/wiki/Language-Description#integral-part), followed by an optional [fractional part](https://github.com/m2sf/m2bsk/wiki/Language-Description#fractional-part), followed by an optional exponent part.

```antlr
RealNumber := integralPart fractionalPart? exponentialPart? ;

integralPart := '0' | ( '1' .. '9' ) ( DigitSeparator? DigitSequence )? ;

fractionalPart := '.' DigitSequence ;

exponent := 'e' ( '+' | '-' )? DigitSequence ;

DigitSequence := DecimalNumber ;
```

### Whole Numbers ###
Whole number values may be given in decimal, radix-2 or radix-16 notation. C-style prefixes are used to indicate the radix of non-decimal literals. Prefix `0b` indicates radix-2 and prefix `0x` indicates radix-16. Digits may be grouped using `'` as a digit separator. A digit separator must always be preceded and followed by a digit.

```antlr
WholeNumber := DecimalNumber | Base2Number | Base16Number ;

DecimalNumber := Digit+ ( DigitSeparator Digit+ )* ;

Base2Number := '0b' Base2Digit+ ( DigitSeparator Base2Digit+ )* ;

Base16Number := '0x' Base16Digit+ ( DigitSeparator Base16Digit+ )* ;

Digit := '0' .. '9' ;

Base2Digit := '0' | '1' ;

Base16Digit := Digit | 'A' .. 'F' ;

alias DigitSeparator = "'" ;
```


### Character Codes ###
Character code values are always given in radix-16 notation with prefix `0u`.

```antlr
CharacterCode := '0u' Base16Digit+ ( DigitSeparator Base16Digit+ )* ;
```


## Quoted Literals ##
Quoted literals denote text. They are delimited by single quotes `'` or double quotes `"`.

```antlr
QuotedLiteral := SingleQuotedLiteral | DoubleQuotedLiteral ;
```

A single quoted literal may contain double quotes but not single quotes. A double quoted literal may contain single quotes but not double quotes. A quoted literal may contain whitespace but not any control codes. It may not span multiple lines.

```antlr
SingleQuotedLiteral := "'" ( AnyPrintableExceptSingleQuote | EscSeq )* "'" ;

DoubleQuotedLiteral := '"' ( AnyPrintableExceptDoubleQuote | EscSeq )* '"' ;
```

Backslash escape sequences may be used to insert newline and tabulator control codes into a quoted literal. Escape sequence `\n` inserts newline and `\t` inserts tabulator. A verbatim backslash must be escaped as `\\`. No other escape sequences shall be supported.

```antlr
EscSeq := '\' ( 'n' | 't' | '\' ) ;
```


## Non-Semantic Entities ##

### Whitespace ###

Whitespace `ASCII(0x20)` terminates a symbol, except within quoted literals, pragmas and comments.


### Tabulator ###

Tabulator `ASCII(0x09)` terminates a symbol, except within pragmas and comments. It may not occur within quoted literals.


### Newline ###

`ASCII-CR`, `ASCII-LF` and `ASCII-CR` immediately followed by `ASCII-LF` are interpreted as a single newline. Newline terminates a symbol, except within pragmas and block comments. It may not occur within quoted literals. Newline increments the line counter and resets the column counter for use in informational, warning and error messages.


## Comments ##
Comments are non-semantic symbols ignored by the language processor. They may occur anywhere before or after semantic symbols and are used for documentation and annotation. There are line comments and block comments.

### Line Comments ###
Line comments start with a `!` and are terminated by newline.

```antlr
LineComment := '!' ( AnyPrintable | Tabulator )* Newline ;
```


### Block Comments ###
Block comments are delimited by block comment delimiters `(*` and `*)`. Block comments may span multiple lines and may be nested up to a maximum of ten levels including the outermost comment.

```antlr
BlockComment := '(*' ( BlockComment | AnyPrintable | Tabulator | Newline )* '*)' ;
```


## Pragmas ##
Pragmas are directives to the language processor to control or influence the compilation process. They are delimited by delimiters `<*` and `*>`, may span multiple lines but may not be nested.

```antlr
Pragma := '<*' PragmaBody '*>' ;
```
