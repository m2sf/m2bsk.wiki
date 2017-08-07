[[Lexical Entities|Language-Description#lexical-entities]] |
[[Syntactic Entities|Language-Description#syntactic-entities]] |
[[Predefined Entities|Language-Description#predefined-identifiers]] |
[[Low Level Facilities|Language-Description#low-level-facilities]] |
[[Implementation Info|Language-Description#implementation-specific-information]] |
[[Glossary|Language-Description#glossary]]


# Lexical Entities #

## Reserved Words ##
`ALIAS`, `AND`, `ARGLIST`, `ARRAY`, `BARE`, `BEGIN`, `CASE`, `CONST`, `DEFINITION`, `DIV`, `DO`,
`ELSE`, `ELSIF`, `END`, `EXIT`, `FOR`, `IF`, `IMPLEMENTATION`, `IMPORT`, `IN`, `LOOP`, `MOD`,
`MODULE`, `NEW`, `NOT`, `OF`, `OPAQUE`, `OR`, `POINTER`, `PROCEDURE`, `RECORD`, `RELEASE`,
`REPEAT`, `RETURN`, `SET`, `THEN`, `TO`, `TYPE`, `UNTIL`, `VAR`, `WHILE`;

## Special Symbols ##

### Delimiters ###
`(` `)` `[` `]` `{` `}` `'` `"`

### Punctuation ###
`.` `,` `:` `;` `|` `^` `..` `:=` `++` `--` `+` `*` `.*` 

### Operators ###
`=` `#` `>` `>=` `<` `<=` `+` `-` `&` `\` `*` `/` `::`

### Comment Delimiters ###
`!` `(*` `*)`

### Pragma Delimiters ###
`<*` `*>`

## Identifiers ##
Identifiers denote predefined or user defined names for syntactic entities. A standard Modula-2 identifier starts with a letter and may be followed by letters and digits.

```antlr
StdIdent := Letter ( Letter | Digit )* ;
```

A foreign identifier may also contain leading, non-trailing, non-consecutive `$` characters and non-leading, non-trailing, non-consecutive `_` characters. Foreign identifiers are used in connection with foreign library APIs. Their use is enabled by pragma or compiler option.

```antlr
ForeignIdent :=
  '$' ( Letter | Digit ) ForeignIdentTail* | StdIdent ForeignIdentTail+ ;

ForeignIdentTail :=
  ( '$' | '_' ) ( Letter | Digit )+ ;
```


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
Pragmas are directives to the language processor to control or influence the compilation process. They are delimited by pragma delimiters `<*` and `*>`. Pragmas may span multiple lines and may not be nested.

```antlr
Pragma := '<*' PragmaBody '*>' ;
```

There are language defined pragmas and implementation defined pragmas.


### Language Defined Pragmas ###
The revised Modula-2 language defines 15 language defined pragmas but the Bootstrap Kernel subset only includes the two pragmas for foreign function interfacing.


#### FFI Pragma ####
The FFI pragma follows the module header and establishes the calling convention of the specified foreign API, language and its execution environment for the module.

```antlr
FFIPragma := '<*' FFI '=' ForeignAPISpecifier '*>' ;

ForeignAPISpecifier := '"C"' | '"CLR"' | '"JVM"' ;
```


#### FFIdent Pragma ####
The FFIdent pragma follows a constant, type, variable or function definition or declaration and maps the identifier to a foreign API identifier given in the pragma.

```antlr
FFIdentPramga := '<*' FFIdent '=' ForeignIdentifier '*>' ;

alias ForeignIdentifier = QuotedLiteral ;
```


### Implementation Defined Pragmas ###
Implementation defined pragmas are specific to a language processor and should therefore be ignored by other language processors. An implementation defined pragma may be preceded with an implementation specific prefix in order to distinguish it from other implementation defined pragmas for other processors that may use the same pragma symbol. When a processor does not understand an implementation defined pragma it will emit an informational, warning, error or fatal error message depending on the pragma's message mode suffix.

```antlr
ImplDefinedPragma :=
  '<*' ( ImplPrefix '.' )? PragmaSymbol ( '=' constExpr )? '|' ctMsgMode '*>' ;

alias ImplPrefix, PragmaSymbol = StdIdent ;

ctMsgMode := INFO | WARN | ERROR | FATAL ;
```


# Syntactic Entities #

## Compilation Units ##

Modula-2 programs and libraries consist of one or more compilation units called modules. A program consists of exactly one program `MODULE` and any number of library modules. A library module consists of a definition part, called a `DEFINITION` `MODULE`, and an optional implementation part, called an `IMPLEMENTATION` `MODULE`. The definition part defines the client interface of the library. The implementation part implements the library according to the interface.


## Identifier Visibility ##
There are two kinds of identifiers, predefined and user defined. Predefined identifiers are defined in the language and built-in. They are visible in every scope. User defined identifiers are defined within compilation units and are visible only within the scope in which they are defined.


## Import and Export ##
Identifiers defined within a definition module are automatically exported for import and use by client modules. By contrast, program and implementation modules do not export any identifiers. An `IMPORT` directive may be used within any kind of module to explicitly import the identifiers exported by definition modules. A definition module does not implicitly re-export imported identifiers.

```modula-2
IMPORT FooLib, BarLib, BazLib;
```

All imports are qualified. That is, an imported identifier is referenced in the importing module by a qualified identifier. A qualified identifier consists of the module identifier, followed by a period, followed by the actual identifier. Qualification prevents name conflicts between identical identifiers in different libraries.

```modula-2
IMPORT Flintstones, Rubbles;
...
person := Flintstones.Fred;
person.spouse := Flintstones.Wilma;
person.friend := Rubbles.Barney;
person.friend.spouse := Rubbles.Betty;
```

For brevity and convenience, an `ALIAS` declaration may be used within program and implementation modules to declare an unqualified alias for a qualified identifier within the scope in which the declaration is made. The alias name must match the unqualified identifier it represents. This facility replaces unqualified import in earlier versions of Modula&#8209;2.

```modula-2
PROCEDURE Local;
ALIAS Fred = Flintstones.Fred;
BEGIN
  ...
  person := Fred; (* unqualified alias *)
END Local;
```


## Definition ##

A definition is a declaration within a definition module. Identifiers are defined by a definition clause of which there are four kinds:
* constant definitions
* type definitions
* variable definitions
* procedure/function definitions

### Constant Definition ###

A constant is defined by a constant definition clause of the form:

```antlr
constDefinition :=
  CONST ident '=' constExpression
  ;
```
The expression that defines the constant must be a [constant expression](https://github.com/m2sf/m2bsk/wiki/Language-Description#constant-expression).


### Type Definition ###

A type is defined by a type definition clause of which there are 10 kinds:
* opaque type defintion
* alias type definition
* derived type definition
* subrange type definition
* enumeration type definition
* set type definition
* array type definition
* record type definition
* pointer type definition
* procedure type definition


#### Opaque Type Definition ###

An opaque type is defined by an opaque type definition clause of the form:
```antlr
opaqueTypeDefinition :=
  TYPE ident '=' OPAQUE
  ;
```
An opaque type definition defines only the type identifier but not the structure of the type. In this sense, an opaque type definition is incomplete and must be completed by a corresponding type declaration in the corresponding implementation module.

Opaque types are always pointer types.


#### Alias Type Definition ###

An alias type is defined by an alias type definition clause of the form:
```antlr
aliasTypeDefinition :=
  TYPE ident '=' ALIAS OF typeIdent
  ;
```
An alias type definition defines an alias name for an existing type. Both the alias name and the original name represent the same type and one may be used in place of the other.


#### Derived Type Definition ###

A derived type is defined by a derived type definition clause of the form:
```antlr
derivedTypeDefinition :=
  TYPE ident '=' typeIdent
  ;
```
A derived type definition defines a new type derived from an another type. A derived type and its original type are different types and one may not be used in place of the other.


#### Subrange Type Definition ###

A subrange type is defined by a subrange type definition clause of the form:
```antlr
subrangeTypeDefinition :=
  TYPE ident '=' '[' lowerBound '..' upperBound ']' OF ordinalType
  ;

alias lowerBound, upperBound = constExpression;

alias ordinalType = typeIdent;
```
A subrange type definition defines a new ordinal type as a subset of another ordinal type. A subrange type is always upwards compatible with its base type, but a base type is not downwards compatible with its subtypes.


#### Enumeration Type Definition ###

An enumeration type is defined by an enumeration type definition clause of the form:
```antlr
enumTypeDefinition :=
  TYPE ident '=' '(' ( '+' enumTypeToExtend ',' )? identList ')'
  ;

alias enumTypeToExtend = typeIdent;
```
An enumeration type definition defines an ordinal type with the values given in its type definition. The first value always has the ordinal value zero. The ordinal value of any following value is the ordinal value of its predecessor incremented by one.

The definition of an enumeration type may reference the identifier of another enumeration type before the value list prefixed by a plus. This has the effect of copy-pasting the values of the referenced enumeration type into the type definition. A type so defined is called a type extension of the referenced type.

An enumeration type is always downwards compatible with any of its type extensions, but an enumeration type extension is not upwards compatible with its base type.

The maximum number of values in an enumeration type that an implementation supports must be at least 4096.
 

#### Set Type Definition ###

A set type is defined by a set type definition clause of the form:
```antlr
setTypeDefinition :=
  TYPE ident '=' SET OF typeIdent
  ;
```
A set type definition defines a collection type representing a mathematical set of finite values. A set type is always based on an enumeration type, which is called its component type. The component type determines the finite values of the set type. Each value may be stored in the set at most once.

The maximum number of values in a set type that an implementation supports but must be at least 128.


#### Array Type Definition ###

An array type is defined by an array type definition clause of the form:
```antlr
arrayTypeDefinition :=
  TYPE ident '=' ARRAY valueCount OF typeIdent
  ;
```
An array type definition defines an indexed collection type with a component type and a capacity limit. Capacity limit and component type are given in its definition. The capacity limit determines the maximum number of values that can be stored in an instance of the array type. The component type determines the type of the values that can be stored.


#### Record Type Definition ###

A record type is defined by a record type definition clause of the form:
```antlr
recordTypeDefinition :=
  TYPE ident '=' RECORD ( '(' recTypeToExtend ')' )?
  fieldList ( ';' fieldList )* END
  ;
```
A record type definition defines a compound type with an arbitrary number of fields. Fields are specified in its definition with a field identifier and a field type. A record type may be extensible or non-extensible.

An extensible record type is defined by specifying a base type enclosed in parentheses following reserved word `RECORD` in the type definition. A record type whose definition lacks a base type specification is non-extensible.

An extensible record type that specifies `NIL` as its base type is a root type. Any extensible record type inherits all the fields from its base type, including any fields the base type may have inherited. A type so defined is also called a type extension of the base type.

A type extension is upwards compatible with its base type, but the base type is not downwards compatible with its type extensions.


#### Pointer Type Definition ###

A pointer type is defined by a pointer type definition clause of the form:
```antlr
pointerTypeDefinition :=
  TYPE ident '=' POINTER TO typeIdent
  ;
```
A pointer type definition defines a reference type associated with a target type. The target type is specified within its definition. The instance of a pointer type may store any references to values of the target type.


#### Procedure Type Definition ###

A procedure type is defined by a procedure type definition clause of the form:
```antlr
procedureTypeDefinition :=
  TYPE ident '=' PROCEDURE
    ( '(' formalType ( ',' formalType )* ')' )? ( ':' returnedType )?
  ;
```
A procedure type definition defines a special pointer type associated with a procedure signature. The procedure signature is specified within its definition. The instance of a procedure type may store references to procedures whose signature match the procedure signature associated with the procedure type.


### Variable Definition ###

A variable is defined by a variable definition clause of the form:

```antlr
varDefinition :=
  VAR ( identList ':' typeIdent ';' )+
  ;
```
Variables defined in a definition module are always exported immutable. Such a variable is mutable within the corresponding implementation module but immutable within any module that imports the module that defines it.


### Procedure/Function Definition ###

A procedure is defined by a procedure definition clause of the form:

```antlr
procedureHeader :=
  PROCEDURE procedureSignature
  ;

procedureSignature :=
  ident ( '(' formalParams ( ';' formalParams )* ')' )?
  ( ':' returnedType )?
  ;
```
A procedure whose definition lacks a return type is called a regular procedure. A procedure whose definition includes a return type is called a function or function procedure.

## Type Semantics ##

### Alias Types ###

An alias type has the same semantics as the type for which it is an alias.


### Derived Types ###

A derived type inherits its semantics from the type from which it is derived.


### Subrange Types ###

A subrange type inherits its semantics from the type of which it is a subrange, except for its lower and upper bound which are defined in the subrange type's definition.


### Enumeration Types ###

TO DO


### Sets ###

TO DO


### Arrays ###

Unlike earlier versions of Modula-2, the number of values stored in an array may change at runtime between zero and the capacity limit of the array type. To this end, the array type is internally represented by a record type that consists of a value count field and a payload field. The value count field holds the number of values stored in the array and the payload field holds the values stored in the array.

Values are stored contiguously from the lowest index which is always zero, up to the highest index which is one less than the array's value count and bounded by the capacity limit of the array type. Values are addressed by their indexed position within the array using subscript notation.

Array types support insert, append, concatenation, slicing and removal operations. A value is insertable and appendable if it is compatible with the array's component type; an array or array slice is insertable, appendable and concatenable if its component type is compatible with the array's component type, provided that the result of the operation will not exceed the capacity of the target array.

For arrays whose component type is not a character type, the value count may be obtained using predefined function `COUNT`. For arrays whose component type is a character type, the character count may be obtained using predefined function `LENGTH` which returns the number of characters excluding the NUL terminator.


### Records ###

TO DO


### Pointer Types ###

TO DO


### Procedure Types ###

TO DO


## Statements ##

### Assignments ###

TO DO


### Procedure Calls ###

TO DO


### The RETURN Statement ###

TO DO


### The NEW Statement ###

TO DO


### The RELEASE Statement ###

TO DO


### The IF Statement ###

TO DO


### The CASE Statement ###

TO DO


### The LOOP Statement ###

TO DO


### The WHILE Statement ###

TO DO


### The REPEAT Statement ###

TO DO


### The FOR Statement ###

TO DO


## Designators ##

### Array Subscripts ###

An array subscript designator addresses a component of an array by subscript. The designator consists of an array designator followed by an index value enclosed in square brackets `[` and `]`. The index of the first array component is always zero. Positive indices represent offsets from the index of the first array component. Negative indices represent offsets from the index of the last array component plus one.

An expression of the form `a[n]` for `n` &in; &#8469;&#8320; addresses the component of array `a` with the index `n :: LONGCARD`. An expression of the form `a[i]` for `i` &in; &#8484;&#8315; addresses the component of array `a` with the index `COUNT(a) - ABS(i) :: LONGCARD`.


### Array Slices ###

An array slice designator addresses a slice of an array by its first and last ordinal index within the array. The designator consists of an array designator followed by an index range enclosed in square brackets `[` and `]`. An index range consists of the ordinal index of the first component followed by `..` followed by the ordinal index.


### Record Field Selectors ###

TO DO


### Pointer Dereference ###

TO DO


### Operator Precedence Levels ###

Expressions are evaluated according to the precedence level and associativity of the operators within the expression. Operators of higher precedence are evaluated before operators of lower precedence. Where operators have the same precedence, the associativity determines evaluation order. For left-associative operators of the same precedence the evaluation order is left to right. A sub-expressions enclosed in parentheses has a higher precedence than the highest operator precedence and is evaluated first.

The properties of operators are given in the table below:

|Operator |Math Symbols |Arity  |Position |Associativity     |Precedence  |
|---------|-------------|-------|---------|------------------|------------|
| `=`     |=            |binary |infix    |non-associative   |1 (lowest)  |
| `#`     |&ne;         |binary |infix    |non-associative   |1 (lowest)  |
| `<`     |&lt; and &#8826; and &sub;  |binary |infix    |non-associative   |1 (lowest)  |
| `<=`    |&le; and &#8828; and &sube; |binary |infix    |non-associative   |1 (lowest)  |
| `>`     |&gt; and &#8827; and &sup;  |binary |infix    |non-associative   |1 (lowest)  |
| `>=`    |&ge; and &#8829; and &supe; |binary |infix    |non-associative   |1 (lowest)  |
| `==`    |&equiv;      |binary |infix    |non-associative   |1 (lowest)  |
| `IN`    |&in;         |binary |infix    |non-associative   |1 (lowest)  |
|         |             |       |         |                  |            |
| `+`     |&plus; and &cup; |binary |infix    |left-associative  |2           |
| `-`     |&minus;      |unary  |prefix   |non-associative   |2           |
| `-`     |&minus;      |binary |infix    |left-associative  |2           |
| `&`     |&#124;&#124; |binary |infix    |left-associative  |2           |
| `\`     |&#8726;      |binary |infix    |left-associative  |2           |
| `OR`    |&or;         |binary |infix    |left-associative  |2           |
|         |             |       |         |                  |            |
| `*`     |&times; and &cap; |binary |infix    |left-associative  |3           |
| `/`     |&divide; and &#9651; |binary |infix    |left-associative  |3           |
| `DIV`   |&divide;     |binary |infix    |left-associative  |3           |
| `MOD`   |             |binary |infix    |left-associative  |3           |
| `AND`   |&and;        |binary |infix    |left-associative  |3           |
|         |             |       |         |                  |            |
| `NOT`   |&not;        |unary  |prefix   |non-associative   |4           |
|         |             |       |         |                  |            |
| `::`    |             |binary |infix    |non-associative   |5 (highest) |


## Relational Operations ##

### Equality ###

The binary infix operator `=` denotes an equality test. An expression of the form `a = b` returns `TRUE` if `a` and `b` are equal, otherwise `FALSE`. If both operands are arrays, or both operands are sets, their component types must be the same. Otherwise, both operands must be of the same type.


### Inequality ###

The binary infix operator `#` denotes an inequality test. An expression of the form `a # b` returns `TRUE` if `a` and `b` are not equal, otherwise `FALSE`. If both operands are arrays, or both operands are sets, their component types must be the same. Otherwise, both operands must be of the same type.


### Less-Than ###

The binary infix operator `<` denotes a less-than comparison when the operands are of a scalar type. An expression of the form `a < b` returns `TRUE` if the value of `a` is less than the value of `b`, otherwise `FALSE`. Both operands must be of the same type.


### Ranks-Before ###

The binary infix operator `<` denotes a ranks-before comparison when the operands represent character strings. An expression of the form `a < b` returns `TRUE` if `a` ranks before `b` using ASCII collation order, otherwise `FALSE`.


### Strict Subset ###

The binary infix operator `<` denotes a strict subset comparison when the operands are of a set type. An expression of the form `a < b` returns `TRUE` if `a` &sub; `b`, otherwise `FALSE`. The component types of the operands must be of the same type.


### Less-Than-Or-Equal ###

The binary infix operator `<=` denotes a less-than-or-equal comparison when the operands are of a scalar type. An expression of the form `a <= b` returns `TRUE` if the value of `a` is less than or equal to the value of `b`, otherwise `FALSE`. Both operands must be of the same type.


### Ranks-Before-Or-Equal ###

The binary infix operator `<=` denotes a ranks-before-or-equal comparison when the operands represent character strings. An expression of the form `a <= b` returns `TRUE` if `a` ranks before `b` or if both rank equally using ASCII collation order, otherwise `FALSE`.


### Subset ###

The binary infix operator `<=` denotes a subset comparison when the operands are of a set type. An expression of the form `a <= b` returns `TRUE` if `a` &sube; `b`, otherwise `FALSE`. The component types of the operands must be of the same type.


### Greater-Than ###

The binary infix operator `>` denotes a greater-than comparison when the operands are of a scalar type. An expression of the form `a > b` returns `TRUE` if the value of `a` is greater than the value of `b`, otherwise `FALSE`. Both operands must be of the same type.


### Ranks-After ###

The binary infix operator `>` denotes a ranks-after comparison when the operands represent character strings. An expression of the form `a > b` returns `TRUE` if `a` ranks after `b` using ASCII collation order, otherwise `FALSE`.


### Strict Superset ###

The binary infix operator `>` denotes a strict superset comparison when the operands are of a set type. An expression of the form `a > b` returns `TRUE` if `a` &sup; `b`, otherwise `FALSE`. The component types of the operands must be of the same type.


### Greater-Than-Or-Equal ###

The binary infix operator `>=` denotes a greater-than-or-equal comparison when the operands are of a scalar type. An expression of the form `a >= b` returns `TRUE` if the value of `a` is greater than or equal to the value of `b`, otherwise `FALSE`. Both operands must be of the same type.


### Ranks-After-Or-Equal ###

The binary infix operator `>=` denotes a ranks-after-or-equal comparison when the operands represent character strings. An expression of the form `a >= b` returns `TRUE` if `a` ranks after `b` or if both rank equally using ASCII collation order, otherwise `FALSE`.

### Superset ###

The binary infix operator `>=` denotes a superset comparison when the operands are of a set type. An expression of the form `a > b` returns `TRUE` if `a` &supe; `b`, otherwise `FALSE`. The component types of the operands must be of the same type.


### Identity ###

The binary infix operator `==` denotes an identity test. An expression of the form `a == b` returns `TRUE` if `ADR(a)` equals `ADR(b)` , otherwise `FALSE`.


### Set Membership ###

The binary infix operator `IN` denotes a set membership test. An expression of the form `a IN set` returns `TRUE` if `a` &in; `set`, otherwise `FALSE`. The right operand must be of a set type. The left operand must be of the component type of the set type.


## Logical Operations ##

### Disjunction ###

The binary infix operator `OR` denotes logical disjunction. An expression of the form `a OR b` returns the logical disjunction `a` &or; `b`. Both operands must be of type `BOOLEAN`.


### Conjunction ###

The binary infix operator `AND` denotes logical conjunction. An expression of the form `a AND b` returns the logical conjunction `a` &and; `b`. Both operands must be of type `BOOLEAN`.


### Logical Negation ###

The unary prefix operator `NOT` denotes logical negation. An expression of the form `NOT a` returns the logical inverse &not;`a`. The operand must be of type BOOLEAN.


## Arithmetic Operations ##

### Addition ###

The binary infix operator `+` denotes addition when its operands are of numeric type. An expression of the form `a + b` returns the sum of `a` and `b`. Both operands must be of compatible numeric types.


### Subtraction ###

The binary infix operator `-` denotes subtraction. An expression of the form `a - b` returns the difference of `a` and `b`. Both operands must be of compatible numeric types.


### Arithmetic Negation ###

The unary prefix operator `-` denotes arithmetic negation. An expression of the form `-a` returns the complement of `a`. The operand must be of a signed numeric type.

A unary `-` operator may only appear before a multi-term expression if the expression is enclosed in parentheses. This resolves an ambiguity in earlier versions of Modula-2.


### Multiplication ###

The binary infix operator `*` denotes multiplication when its operands are of numeric type. An expression of the form `a * b` returns the product of `a` and `b`. Both operands must be of compatible numeric types.


### Real Number Division ###

The binary infix operator `/` denotes real number division when its operands are of a real number type. An expression of the form `a / b` returns the quotient of `a` and `b`. Both operands must be of compatible real number types.


### Integer Division ###

The binary infix operator `DIV` denotes Euclidean integer division. An expression of the form `a DIV b` returns the quotient of `a` and `b`. Both operands must be of a compatible whole number type.


### Modulus ###

The binary infix operator `MOD` denotes the modulus of Euclidean integer division. An expression of the form `a MOD b` returns the modulus of `a` and `b`. Both operands must be of a compatible whole number type.


## Set Operations ##

### Set Union ###

The binary infix operator `+` denotes set union when its operands are of a set type. An expression of the form `a + a` returns the set union `a` &cup; `a`. Both operands must be of a set type. The component types of the operands must be of the same type.


### Set Difference ###

The binary infix operator `\` denotes set difference. An expression of the form `a \ b` returns the set difference `a` &#8726; `b`. Both operands must be of a set type. The component types of the operands must be of the same type.


### Set Intersection ###

The binary infix operator `*` denotes set intersection when its operands are of a set type. An expression of the form `a * b` returns the set intersection `a` &cap; `b`. Both operands must be of a set type. The component types of the operands must be of the same type.


### Symmetric Set Difference ###

The binary infix operator `/` denotes symmetric set difference when its operands are of a set type. An expression of the form `a / b` returns the symmetric set difference `a` &#9651; `b`. Both operands must be of a set type. The component types of the operands must be of the same type.


## Other Operations ##

### Concatenation ###

The binary infix operator `&` denotes concatenation. An expression of the form `a & b` returns the concatenation product of `a` and `b`. Both operands must be of a collection type. The component types of the operands must be of the same type.


### Type Conversion ###

The binary infix operator `::` denotes type conversion. An expression of the form `T :: v` converts value `v` to type `T` and returns the converted value. The left operand must be a type identifier. The right operand may be a value or expression of any convertible type.


# Predefined Identifiers #

Predefined identifiers are language defined and built-in. They are pervasive, that is, they are visible in every scope without import. Pervasive identifiers do not have qualified names and are always referenced unqualified. Unlike earlier versions of Modula-2, pervasive identifiers are now reserved and may not be redefined.

## Predefined Constants ##

### FALSE and TRUE ###

Identifiers `FALSE` and `TRUE` represent the values of type `BOOLEAN`. They are defined as

* `ALIAS FALSE = BOOLEAN.FALSE`
* `ALIAS TRUE = BOOLEAN.TRUE`


### NIL ###

Identifier `NIL` represents an invalid pointer or address value.

It is per definition compatible with any pointer type, including all opaque pointer types and all procedure types.


### EMPTY ###

Identifier `EMPTY` represents an empty collection value.

It is a synonym for expressions `{}` and `""` depending on context.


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

Type `CARDINAL` is a [[cardinal type|Language-Description#type-cardinal]].

It represents unsigned whole numbers.

Its value range is `[0..TMAX(CARDINAL)]` where

* `TMAX(CARDINAL) = POW2(8*TSIZE(CARDINAL)) - 1`

The value of `TSIZE(CARDINAL)` is implementation defined.

Whole number literals are compatible with type `CARDINAL`.


### LONGCARD ###

Type `LONGCARD` is a [[cardinal type|Language-Description#type-cardinal]].

It represents unsigned whole numbers with extended range.

Its value range is `[0..TMAX(LONGCARD)]` where

* `TMAX(LONGCARD) = POW2(8*TSIZE(LONGCARD)) - 1`

The value of `TSIZE(LONGCARD)` is implementation defined where

* `TSIZE(LONGCARD) >= TSIZE(CARDINAL)`
* the type's range is sufficient to express the address range of the target architecture.

Whole number literals are compatible with type `LONGCARD`.


### INTEGER ###

Type `INTEGER` is an [[integer type|Language-Description#type-integer]].

It represents signed whole numbers.

Its value range is `[TMIN(INTEGER)..TMAX(INTEGER)]`.

The internal representation of type `INTEGER` is always in two's complement. Thus

* `TMIN(INTEGER) = (-1) * POW2(8*TSIZE(INTEGER) - 1)`
* `TMAX(INTEGER) = POW2(8*TSIZE(INTEGER) - 1) - 1`

The value of `TSIZE(INTEGER)` is always equal to `TSIZE(CARDINAL)`.

Whole number literals are compatible with type `INTEGER`.


### LONGINT ###

Type `LONGINT` is an [[integer type|Language-Description#type-integer]].

It represents signed whole numbers with extended range.

Its value range is `[TMIN(LONGINT)..TMAX(LONGINT)]`.

The internal representation of type `LONGINT` is always in two's complement. Thus

* `TMIN(LONGINT) = (-1) * POW2(8*TSIZE(LONGINT) - 1)`
* `TMAX(LONGINT) = POW2(8*TSIZE(LONGINT) - 1) - 1`

The value of `TSIZE(LONGINT)` is always equal to `TSIZE(LONGCARD)`.

Whole number literals are compatible with type `LONGINT`.


### REAL ###

Type `REAL` is a [[real number type|Language-Description#type-real]].

It represents real numbers with standard range and precision.

Its value range is `[TMIN(REAL)..TMAX(REAL)]`.

The internal representation of type `REAL` is implementation defined where

* `TMIN(REAL) <= TMIN(LONGINT)`
* `TMAX(REAL) >= TMAX(LONGCARD)`

IEEE 754 [single](https://en.wikipedia.org/wiki/Single-precision_floating-point_format)
or [double](https://en.wikipedia.org/wiki/Double-precision_floating-point_format)
precision format is recommended for type `REAL`.

Real number literals are compatible with type `REAL`.


### LONGREAL ###

Type `LONGREAL` is a [[real number type|Language-Description#type-real]].

It represents real numbers with extended range or precision or both.

Its value range is `[TMIN(LONGREAL)..TMAX(LONGREAL)]`.

The internal representation of type `LONGREAL` is implementation defined where

* `TMIN(LONGREAL) <= TMIN(REAL)`
* `TMAX(LONGREAL) >= TMAX(REAL)`
* the precision of type `REAL` must not exceed that of type `LONGREAL`

IEEE 754 [double](https://en.wikipedia.org/wiki/Double-precision_floating-point_format)
or [quadruple](https://en.wikipedia.org/wiki/Quadruple-precision_floating-point_format)
precision format is recommended for type `LONGREAL`.

Real number literals are compatible with type `LONGREAL`.


## Predefined Procedures ##

Procedures `READ`, `WRITE` and `WRITEF` are Wirthian macros. A Wirthian macro is a built-in procedure whose invocation is replaced by the compiler with an appropriate library call, possibly filling in extra arguments. Classic examples are `NEW` and `DISPOSE` in earlier versions of Modula-2. Wirthian Macros make a facility such as memory management or I/O&nbsp;appear to be built into the language even though it is actually provided by a library.

### READ ###

An invocation of procedure `READ` is mapped to an I/O library call for the appropriate type. It reads a value from the communications channel passed in its first argument and passes it back in its second argument. The first argument may be omitted in which case the compiler fills in the default input channel. It has two alternative definitions

```Modula-2
PROCEDURE READ ( VAR value : AnyType );
```
```Modula-2
PROCEDURE READ ( chan : Channel; VAR value : AnyType );
```


### WRITE ###

An invocation of procedure `WRITE` is mapped to an I/O library call for the appropriate type. It writes the value passed in its second argument to the communications channel passed in its first argument. The first argument may be omitted in which case the compiler fills in the default output channel. It has two alternative definitions

```Modula-2
PROCEDURE WRITE ( value : AnyType );
```
```Modula-2
PROCEDURE WRITE ( chan : Channel; value : AnyType );
```

### WRITEF ###

An invocation of procedure `WRITEF` is mapped to an I/O library call for the appropriate type. It writes one or more values passed as a variadic argument list in its third argument to the communications channel passed in its first argument, applying formatting indicated by a format string passed in its second argument. The first argument may be omitted in which case the compiler fills in the default output channel. It has two alternative definitions

```Modula-2
PROCEDURE WRITEF ( fmt : ARRAY OF CHAR; values : ARGLIST OF AnyType );
```
```Modula-2
PROCEDURE WRITEF
  ( chan : Channel; fmt : ARRAY OF CHAR; values : ARGLIST OF AnyType );
```
Values to be written must all be of the same type.


### INSERT ###

Procedure `INSERT` inserts one or more values into a collection. It has two alternative definitions, depending on whether the collection is indexed or not.

```Modula-2
PROCEDURE INSERT
  ( c : Collection; values : ARGLIST OF ComponentType );
```
```Modula-2
PROCEDURE INSERT
  ( c : IndexedCollection; atIndex : LONGCARD; values : ARGLIST OF ComponentType );
```
The first argument may be of any collection type that permits insertion and removal operations. Values to be inserted must be of the component type of the collection.

For arguments of opaque types, the procedure acts as a [Wirthian macro](https://github.com/m2sf/m2bsk/wiki/Language-Description#wirthian-macro).
An invocation of `INSERT` with a first argument of an opaque type is replaced with a library call to procedure `Insert` qualified with the type identifier of the opaque type.


### REMOVE ###

Procedure `REMOVE` removes one or more values from a collection. It has two alternative definitions depending on whether the collection is indexed or not.

```Modula-2
PROCEDURE REMOVE
  ( c : Collection; values : ARGLIST OF ComponentType );
```
```Modula-2
PROCEDURE REMOVE
  ( c : IndexedCollection; atIndex, numberOfValues : LONGCARD );
```
The first argument may be of any collection type that permits insertion and removal operations. Named values to be removed must be of the component type of the collection.

For arguments of opaque types, the procedure acts as a Wirthian macro. An invocation of `REMOVE` with a first argument of an opaque type is replaced with a library call to procedure `Remove` qualified with the type identifier of the opaque type.


## Predefined Functions ##

### CHR ###

Function `CHR` returns the character whose character code is its argument. Its definition is

```Modula-2
PROCEDURE CHR ( n : T ) : CHAR;
```
where *T* &in; *T*<sub>*cardinal*</sub> &and; *n* &in; { *T* | 0 &le; *n* &le; 127 }. 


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
where *T* &in; *T*<sub>*whole*</sub>.


### ABS ###

Function `ABS` returns its argument with the sign removed. Its definition is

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

Function `ENTIER` returns the [[largest integer|Language-Description#largest-integer-or-entier]] less than its real number argument. Its definition is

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

Function `LENGTH` returns the [[length|Language-Description#length]] of the character string denoted by its argument. Its definition is

```Modula-2
PROCEDURE LENGTH ( chars : T ) : LONGCARD;
```
where *T* &in; *T*<sub>*collection*</sub> &cap; *T*<sub>*string*</sub>
&or; *T* &in; *T*<sub>*openarray*</sub> &cap; *T*<sub>*string*</sub>

The argument must be (1) an instance of a collection type that represents a character string or (2) the identifier of a formal open array parameter whose component type is a character type.

For arguments of opaque types, function `LENGTH` acts as a Wirthian macro. An invocation with an argument of an opaque type is replaced with a library call to function `length` qualified with the type identifier of the opaque type.


## Built-in Macros ##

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
The argument must be the identifier of a type.


### TLIMIT ###

An invocation of macro `TLIMIT` is replaced by the [[capacity limit|Language-Description#capacity-limit]] of the collection type denoted by its argument. Its pseudo-definition is

```Modula-2
(*MACRO*) PROCEDURE TLIMIT ( typeIdent ) : LONGCARD;
```
The argument must be the identifier of a collection type.

For arguments of opaque types, macro `TLIMIT` acts as a [[Wirthian macro|Language-Description#wirthian-macro]].
An invocation with an argument of an opaque type is replaced with a library constant `CapacityLimit` qualified with the type identifier of the opaque type.


# Low-Level Facilities #

Low-level facilities are provided by special module `UNSAFE`. It appears like a library but is built into the language. Its facilities are potentially unsafe, that is to say the use of the facilities may bypass the type regime of the language and they must therefore be used with caution. Although built-in, the module must be imported before its facilities can be used.

## Constants ##

### BitsPerByte ###

Constant `BitsPerByte` represents the bit width of the smallest addressable machine unit of the target architecture measured in bits. Its value is therefore target architecture dependent. For the overwhelming majority of platforms in use this value will be eight.


### BytesPerWord ###

Constant `BytesPerWord` represents the number of bytes that fit into a machine register of the target architecture. Its value is therefore target architecture dependent. For target architectures with machine registers of different sizes, the value is dependent on the memory model of the language processor.

The memory model may be implementation defined or it may be user selectable by compiler option or by implementation defined pragma.


### BitsPerAddress ###

Constant `BitsPerAddress` represents the bit width of addresses of the target architecture.


## Types ##

Operations on values of types provided by module `UNSAFE` follow modular arithmetic. Their values will *"wrap around"* upon overflow.


### BYTE ###

Type `BYTE` represents the smallest addressable machine unit of the target architecture.

Its bit width is defined by constant `BitsPerByte`.

Its value range is `[0..POW2(BitsPerByte)]`.

Whole number literals are compatible with type `BYTE`.


### WORD ###

Type `WORD` represents a machine register sized unit of the target architecture.

Its bit width is defined by constant `BytesPerWord`.

Its value range is `[0..POW2(BitsPerByte*BytesPerWord)]`.

Whole number literals are compatible with type `WORD`.


### ADDRESS ###

Type `ADDRESS` represents addresses of the target architecture.

Its bit width is defined by constant `BitsPerAddress`.

Its value range is `[0..POW2(BitsPerAddress)]`.

Whole number literals are compatible with type `ADDRESS`. Depending on the target architecture, the address space may not be contiguous, and all addresses may be odd or all addresses may be even. Not every whole number value within the value range may therefore represent a valid address of the target architecture.


## PROCEDURES ##

### HALT ###

Procedure `HALT` terminates the running program and passes an exit value to its host environment. Its definition is

```Modula-2
PROCEDURE HALT ( exitValue : BuiltInWholeNumberType );
```
On platforms that do not support an exit value, the exit value is simply discarded. On platforms that support an exit value, the interpretation of the exit value is platform dependent.


## FUNCTIONS ##

### ADR ###

Function `ADR` returns the address of its argument. Its definition is

```Modula-2
PROCEDURE ADR ( value : AnyType ) : ADDRESS;
```
The argument may be of any type.


### CAST ###

Function `CAST` represents an unsafe type transfer operation. It returns the value of its second argument, interpreted as if it was of the type given by its first argument, regardless of whether the value makes sense for the target type or not. Its definition is

```Modula-2
PROCEDURE CAST ( targetTypeIdent; value : AnyType ) : TargetType;
```
The first argument must be a type identifier. The second argument may be any constant or variable of any type. The return type is the type indicated by the first argument. If the allocation size of the second argument is smaller than the allocation size of the target type, the higher bits will be filled with zeroes up to the bit width of the target type.


### SHL ###

Function `SHL` returns the value of its first argument bit-shifted to the left by the number of positions passed in its second argument. Its definition is
```Modula-2
PROCEDURE SHL
  ( value : BuiltinType; shiftFactor : UnsignedWholeNumberType ) : ArgType;
```
The first argument may be of any predefined type, `BYTE`, `WORD` or `ADDRESS`. The second argument may be of type `OCTET`, `CARDINAL` or `LONGCARD`. The return type is the same as the type of the first argument. 


### SHR ###

Function `SHR` returns the value of its first argument bit-shifted to the right by the number of positions passed in its second argument. Its definition is
```Modula-2
PROCEDURE SHR
  ( value : BuiltinType; shiftFactor : UnsignedWholeNumberType ) : ArgType;
```
The first argument may be of any predefined type, `BYTE`, `WORD` or `ADDRESS`. The second argument may be of type `OCTET`, `CARDINAL` or `LONGCARD`. The return type is the same as the type of the first argument. 

Bits that are shifted out to the right are simply discarded and will not cause overflow.


### BWAND ###

Function `BWAND` returns the bitwise AND of its arguments. Its definition is
```Modula-2
PROCEDURE BWAND ( left, right : BuiltinType ) : ArgType;
```
The arguments may be of any built-in type. Both arguments must be of the same type. The return type is the argument type.


### BWOR ###

Function `BWOR` returns the bitwise OR of its arguments. Its definition is
```Modula-2
PROCEDURE BWOR ( left, right : BuiltinType ) : ArgType;
```
The arguments may be of any built-in type. Both arguments must be of the same type. The return type is the argument type.


### BWNOT ###

Function `BWNOT` returns the bitwise NOT of its argument. Its definition is
```Modula-2
PROCEDURE BWNOT ( value : BuiltinType ) : ArgType;
```
The argument may be of any built-in type. The return type is the argument type.


# Implementation Specific Information #

Each implementation is required to supply an informational module `Implementation`. The module must provide constants with implementation specific information. Where any of the required constants are dependent on user selectable compiler options, implementors may choose to implement the module as a special built-in module.

Module `Implementation` must provide the following constants:

| Identifier            | Type    | Meaning                                        |
|-----------------------|---------|------------------------------------------------|
|ShortName              |String   |short name of the language processor (LP)       |
|LongName               |String   |long name of the language processor (LP)        |
|VersionMajor           |Cardinal |major version of the language processor (LP)    |
|VersionMinor           |Cardinal |minor version of the language processor (LP)    |
|HostEnvironment        |String   |name of host environment or operating system    |
|                       |         |                                                |
|SupportsBSK            |Boolean  |whether LP supports M2BSK subset                |
|SupportsFullSpec       |Boolean  |whether LP supports full M2R10 specification    |
|SupportsUtf8Source     |Boolean  |whether LP supports source encoded in UTF-8     |
|SupportsUtf8Source     |Boolean  |whether LP supports source encoded in UTF-8     |
|SupportsMsgPragma      |Boolean  |whether LP supports the `MSG` pragma            |
|SupportsIfPragma       |Boolean  |whether LP supports `IF`/`ELIF`/`ELSE` pragmas  |
|SupportsInlinePragma   |Boolean  |whether LP supports `INLINE`/`NOINLINE` pragmas |
|SupportsBlockingPragma |Boolean  |whether LP supports the `BLOCKING` pragma       |
|SupportsNoReturnPragma |Boolean  |whether LP supports the `NORETURN` pragma       |
|SupportsOutPragma      |Boolean  |whether LP supports the `OUT` pragma            |
|SupportsForwardPragma  |Boolean  |whether LP recognises the `FORWARD` pragma      |
|SupportsEncodingPragma     |Boolean  |whether LP supports the `ENCODING` pragma       |
|SupportsAlignPragma        |Boolean  |whether LP supports the `ALIGN` pragma          |
|SupportsPadBitsPragma      |Boolean  |whether LP supports the `PADBITS` pragma        |
|SupportsPurityPragma       |Boolean  |whether LP supports the `PURITY` pragma         |
|SupportsSingleAssignPragma |Boolean  |whether LP supports the `PURITY` pragma         |




## Constants ##

### ShortName ###

Constant `ShortName` defines a quoted string literal with the short name of the language processor.

### LongName ###

Constant `LongName` defines a quoted string literal with the full name of the language processor.

### VersionMajor ###

Constant `VersionMajor` defines an unsigned whole number with the major version of the language processor.

### VersionMinor ###

Constant `VersionMinor` defines an unsigned whole number with the minor version of the language processor.

### HostEnvironment ###

Constant `HostEnvironment` defines a quoted string literal with the name of the host environment of the language processor, typically the name of the operating system.

### SupportsBSK ###

Constant `SupportsBSK` defines a boolean value indicating whether the language processor supports the Modula-2 Bootstrap Kernel Subset (M2BSK).

### SupportsFullSpec ###

Constant `SupportsFullSpec` defines a boolean value indicating whether the language processor supports the full specification of Modula-2 Revision 2010 (M2R10).

### SupportsUtf8Source ###

Constant `SupportsUtf8Source` defines a boolean value indicating whether the language processor supports Modula-2 source files encoded in UTF-8.

### SupportsMsgPragma ###

Constant `SupportsMsgPragma` defines a boolean value indicating whether the language processor supports the `MSG` pragma.

### SupportsIfPragma ###

Constant `SupportsIfPragma` defines a boolean value indicating whether the language processor supports the `IF`, `ELIF`, `ELSE` and `ENDIF` pragmas for conditional compilation.

### SupportsInlinePragma ###

Constant `SupportsInlinePragma` defines a boolean value indicating whether the language processor supports the `INLINE` and `NOINLINE` pragmas.

### SupportsBlockingPragma ###

Constant `SupportsBlockingPragma` defines a boolean value indicating whether the language processor supports the `BLOCKING` pragma.

### SupportsNoReturnPragma ###

Constant `SupportsNoReturnPragma` defines a boolean value indicating whether the language processor supports the `NORETURN` pragma.

### SupportsOutPragma ###

Constant `SupportsOutPragma` defines a boolean value indicating whether the language processor supports the `OUT` pragma.

### SupportsForwardPragma ###

Constant `SupportsForwardPragma` defines a boolean value indicating whether the language processor recognises the `FORWARD` pragma.

### SupportsEncodingPragma ###

Constant `SupportsEncodingPragma` defines a boolean value indicating whether the language processor supports the `ENCODING` pragma.

### SupportsAlignPragma ###

Constant `SupportsAlignPragma` defines a boolean value indicating whether the language processor supports the `ALIGN` pragma.

### SupportsPadBitsPragma ###

Constant `SupportsPadBitsPragma` defines a boolean value indicating whether the language processor supports the `PADBITS` pragma.

### SupportsPurityPragma ###

Constant `SupportsPurityPragma` defines a boolean value indicating whether the language processor supports the `PURITY` pragma.

### SupportsSingleAssignPragma ###

Constant `SupportsSingleAssignPragma` defines a boolean value indicating whether the language processor supports the `SINGLEASSIGN` pragma.

### SupportsLowLatencyPragma ###

Constant `SupportsLowLatencyPragma` defines a boolean value indicating whether the language processor supports the `LOWLATENCY` pragma.

### SupportsVolatilePragma ###

Constant `SupportsVolatilePragma` defines a boolean value indicating whether the language processor supports the `VOLATILE` pragma.

### SupportsDeprecatedPragma ###

Constant `SupportsDeprecatedPragma` defines a boolean value indicating whether the language processor supports the `DEPRECATED` pragma.

### SupportsGenTimestampPragma ###

Constant `SupportsGenTimestampPragma` defines a boolean value indicating whether the language processor supports the `GENERATED` pragma.

### SupportsAddrPragma ###

Constant `SupportsAddrPragma` defines a boolean value indicating whether the language processor supports the `ADDR` pragma.

### SupportsCFFI ###

Constant `SupportsCFFI` defines a boolean value indicating whether the language processor supports a foreign function interface to C and recognises the `FFI="C"` pragma.

### SupportsFortranFFI ###

Constant `SupportsFortranFFI` defines a boolean value indicating whether the language processor supports a foreign function interface to Fortran and recognises the `FFI="Fortran"` pragma.

### SupportsCLRFFI ###

Constant `SupportsCLRFFI` defines a boolean value indicating whether the language processor supports a foreign function interface to the Microsoft Common Language Runtime (CLR) and recognises the `FFI="CLR"` pragma.

### SupportsJVMFFI ###

Constant `SupportsJVMFFI` defines a boolean value indicating whether the language processor supports a foreign function interface to the Java Virtual Machine (JVM) and recognises the `FFI="JVM"` pragma.

### SupportsTCE ###

Constant `SupportsTCE` defines a boolean value indicating whether the language processor supports tail call elimination. Language processors that generate C or legacy Modula-2 source may not support tail call elimination.

### TargetsC ###

Constant `TargetsC` defines a boolean value indicating whether the language processor generates C source.

### TargetsLegacyM2 ###

Constant `TargetsLegacyM2` defines a boolean value indicating whether the language processor generates legacy Modula-2 source (PIM2, PIM3, PIM4 or ISO Modula-2).

### MaxIdentLength ###

Constant `MaxIdentLength` defines a whole number value with the maximum significant length of identifiers recognised by the language processor.

### MaxNumLiteralLength ###

Constant `MaxNumLiteralLength` defines a whole number value with the maximum length of number literals recognised by the language processor.

### MaxStrLiteralLength ###

Constant `MaxStrLiteralLength` defines a whole number value with the maximum length of string literals recognised by the language processor.

### MaxLineCounter ###

Constant `MaxLineCounter` defines a whole number value with the maximum value of the language processor's line counter.

### MaxColumnCounter ###

Constant `MaxColumnCounter` defines a whole number value with the maximum value of the language processor's column counter.

### MaxEnumValues ###

Constant `MaxEnumValues` defines a whole number value with the maximum number of values in an enumeration type that the language processor supports.

### MaxSetElements ###

Constant `MaxSetElements` defines a whole number value with the maximum number of elements in an enumerated set type that the language processor supports.

### MaxProcNestLevel ###

Constant `MaxProcNestLevel` defines a whole number value with the maximum nesting level of local procedures that the language processor supports.


# Glossary #

### Allocation Size ###

The *allocation size* of a type *T*, denoted as **tsize** *T* is the size of the memory required to allocate an instance of&nbsp;*T*. It is measured in units of 8 bits called octets.


### Capacity ###

The *capacity* of a collection *c* is the maximal number of values that can be stored in *c*. Its value is determined by the type of of *c*. Its definition is
* **capacity** *c* = **tlimit** *T* where *T* is the type of *c*.

The *capacity* of a ***pass-by-value*** open array parameter *p<sub>val</sub>* is equivalent to the [[cardinality|Language-Description#cardinality]] or [[value count|Language-Description#value-count]] of the collection passed to *p<sub>val</sub>*. Its definition is
* **capacity** *p<sub>val</sub>* = **count** *c* where *c* is the collection passed to *p<sub>val</sub>*.

The *capacity* of a ***pass-by-reference*** open array parameter *p<sub>ref</sub>* is equivalent to the capacity of the collection passed to *p<sub>ref</sub>*. Its definition is
* **capacity** *p<sub>ref</sub>* = **capacity** *c* where *c* is the collection passed to *p<sub>ref</sub>*.


### Capacity Limit ###

The *capacity limit* of a collection type *T*, denoted as **tlimit** *T* is the maximum number of items that an instance of *T* can store. A capacity limit of zero indicates that the collection type does not impose any hard limit.


### Cardinality ###

In mathematics, the *cardinality* of a set *A*, denoted as |*A*| or **card** *A* is a measure of the number of elements in *A*. In this specification, the definition is extended to include collections, open array parameters and variadic argument lists.
* the cardinality of a collection *c* is the number of components stored in *c*
* the cardinality of an open array parameter *p* is that of of the collection passed in *p*
* the cardinality of a variadic argument list *v* is the number of arguments passed in *v*


### Constant Expression ###

A constant expression is an expression that is computable at compile time. A constant expression does not reference any variables nor invoke any library functions.


### Fractional Part ###

The *fractional part* of a real number *x* is the value that represents the digits of *x* after the decimal point if *x* was to be written out in decimal notation without an exponent.

Its definition is
* **frac** *x* = *x* - **int** *x*


### Integral Part ###

The *integral part* of a real number *x* is the value that represents the digits of *x* before the decimal point if *x* was to be written out in decimal notation without an exponent.

Its definition is
* **int** *x* = **sgn** *x* &middot; **entier** **abs** *x*


### Largest Integer or Entier ###

The *entier* value of a real number *x* is the largest integer less than *x*. Its definition is
* **entier** *x* = **max** *i* for *i* &in; { &#8484; | i < x }


### Length ###

The *length* of a character string *s* is the number of characters stored in *s* excluding its NUL terminator. Its definition is
* **length** *s* = **min** *n* for *n* &in; { &#8469;&#8320; | *s*<sub>*n*</sub> = ASCII.NUL }


### Odd Value ###

The *odd* value of a whole number *i* indicates whether *i* is odd. Its definition is
* **odd** *i* = ***true*** for *i* &in; { &#8484; | **abs** *i* **mod** 2 = 1 }
* **odd** *i* = ***false*** for *i* &in; { &#8484; | **abs** *i* **mod** 2 = 0 }

### Signum Value ###

The *signum* or ***sgn*** value of a signed number *x* indicates the sign of *x*. Its definition is
* **sgn** *x* = 1 for *x* &in; { &#8477; | *x* > 0 }
* **sgn** *x* = 0 for *x* &in; { &#8477; | *x* = 0 }
* **sgn** *x* = -1 for *x* &in; { &#8477; | *x* < 0 }


### Type, Countable ###

A *countable type* is a type that represents a countable set of values.
* **countable** *T* if &exist; *f* : *T* &rarr; &#8469;&#8320;

The set of all countable types is denoted *T*<sub>*countable*</sub>.
* &forall; **countable** *T*, *T* &in; *T*<sub>*countable*</sub>


### Type, Enumerated ###

An *enumerated type* is a type that represents a finite ordered set of identifiers.
* **enumerated** *T* if &forall; *e* &in; { *T* | **identifier** *e* } &and; &exist; *f* : *T* &rarr; &#8469;&#8320;

The set of all enumerated types is denoted *T*<sub>*enum*</sub>.
* &forall; **enumerated** *T*, *T* &in; *T*<sub>*enum*</sub>


### Type, Signed ###

A *signed type* is a numeric type that represents both positive and negative numbers.
* **signed** *T* if &exist; *x*, *y* &in; { *T* | *x* < 0 &and; *y* > 0 }

The set of all signed types is denoted *T*<sub>*signed*</sub>.
* &forall; **signed** *T*, *T* &in; *T*<sub>*signed*</sub>


### Type, Unsigned ###

An *unsigned type* is a numeric type that represents only positive numbers and zero.
* **unsigned** *T* if &forall; *x* &in; { *T* | *x* &ge; 0 }

The set of all unsigned types is denoted *T*<sub>*unsigned*</sub>.
* &forall; **unsigned** *T*, *T* &in; *T*<sub>*unsigned*</sub>


### Type, Whole Number ###

A *whole number type* is a numeric type that represents whole numbers.
* **whole** *T* if &forall; *n* &in; { *T* | *n* &in; &#8484; }

The set of all whole number types is denoted *T*<sub>*whole*</sub>.
* &forall; **whole** *T*, *T* &in; *T*<sub>*whole*</sub>


### Type, Real Number ###

A *real number type* is a numeric type that represents real numbers.
* **real** *T* if &forall; *r* &in; { *T* | *r* &in; &#8477; }

The set of all real number types is denoted *T*<sub>*real*</sub>.
* &forall; **real** *T*, *T* &in; *T*<sub>*real*</sub>


### Type, Cardinal ###

A *cardinal type* is a numeric type that represents unsigned whole numbers.
* **cardinal** *T* if **unsigned** *T* &and; **whole** *T*

The set of all cardinal types is denoted *T*<sub>*cardinal*</sub>.
* &forall; **cardinal** *T*, *T* &in; *T*<sub>*cardinal*</sub>


### Type, Integer ###

An *integer type* is a numeric type that represents signed whole numbers.
* **integer** *T* if **signed** *T* &and; **whole** *T*

The set of all integer types is denoted *T*<sub>*integer*</sub>.
* &forall; **integer** *T*, *T* &in; *T*<sub>*integer*</sub>


### Type, Scalar ###

A *scalar type* is a numeric type that represents scalar values.

The set of all scalar types is denoted *T*<sub>*scalar*</sub>.


### Type, Collection ###

A *collection type* represents n-tuples of an arbitrary component type, where *n* is its cardinality.

The set of all collection types is denoted *T*<sub>*collection*</sub>.


### Type, Array ###

An *array type* is an indexed collection type whose components are identified by an ordinal index.

The set of all array types is denoted *T*<sub>*array*</sub>.


### Type, String ###

An *string type* is an indexed collection type whose components are characters, identified by an ordinal index.

The set of all string types is denoted *T*<sub>*string*</sub>.


### Type, Open Array ###

An *open array type* is a formal array type whose cardinality is indeterminate at compile time.

The set of all open array types is denoted *T*<sub>*openarray*</sub>.


### Type, Variadic Parameter List ###

A *variadic parameter list* is a formal collection type whose cardinality is indeterminate at compile time.

The set of all variadic parameter lists is denoted *T*<sub>*arglist*</sub>.


### Value Count ###

The *value count* of an entity *e* is synonym with the [[cardinality|Language-Description#cardinality]] of *e*. Its definition is
* **count** *e* &equiv; **card** *e*, where **card** *e* is the cardinality of entity *e*


### Wirthian Macro ###

A *Wirthian macro* is a built-in procedure or function whose invocation is replaced by the compiler with an appropriate library call, possibly filling in extra arguments. Classic examples of Wirthian macros are procedures `NEW` and `DISPOSE` in earlier versions of Modula-2.
