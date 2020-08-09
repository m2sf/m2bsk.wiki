# Operators and Expressions #

## Operator Precedence and Associativity ##

Expressions are evaluated according to the precedence level and associativity of the operators within the expression. Operators of higher precedence are evaluated before operators of lower precedence. Where operators have the same precedence, their associativity determines evaluation order. For left-associative operators of the same precedence the evaluation order is left to right. The properties of operators are given in the table below:

|Operator |Math Symbols |Meaning    |Associativity   |Arity  |Position |  Precedence|
|:--------|-------------|:----------|:---------------|:------|:--------|-----------:|
| `=`     |=            |equality   |non-associative |binary |infix    |  (lowest) 1|
| `#`     |&ne;         |inequality |non-associative |binary |infix    |  (lowest) 1|
| `<`     |&lt; and &#8826; and &sub;  |less, strict subset, precedes |non-associative |binary |infix | (lowest) 1|
| `<=`    |&le; and &#8828; and &sube; |less/equal, subset, precedes/equal |non-associative |binary |infix | (lowest) 1|
| `>`     |&gt; and &#8827; and &sup;  |greater, strict superset, succeeds |non-associative |binary |infix | (lowest) 1|
| `>=`    |&ge; and &#8829; and &supe; |greater/equal, superset, succeeds/equal |non-associative |binary |infix | (lowest) 1|
| `==`    |&equiv;      |identity   |non-associative |binary |infix | (lowest) 1|
| `IN`    |&in;         |set membership, key set membership |non-associative |binary |infix | (lowest) 1|
|         |             |           |                |       |         |            |
| `+`     |&plus; and &cup; |addition, set union |left-associative |binary |infix | 2|
| `-x`    |&minus;      |arithmetic negation |non-associative |unary  |prefix | 2|
| `x-y`   |&minus;      |subtraction |left-associative |binary |infix | 2|
| `&`     |&#124;&#124; |concatenation |left-associative |binary |infix | 2|
| `\`     |&#8726;      |set difference |left-associative |binary |infix | 2|
| `OR`    |&or;         |logical disjunction |left-associative |binary |infix | 2|
|         |             |           |                |       |         |            |
| `*`     |&times; and &cap; |multiplication, set intersection |left-associative |binary |infix | 3|
| `/`     |&divide; and &#9651; |division, symmetric set difference |left-associative |binary |infix | 3|
| `DIV`   |&divide;     |integer division |left-associative |binary |infix | 3|
| `MOD`   |             |modulus |left-associative |binary |infix | 3|
| `AND`   |&and;        |logical conjunction |left-associative |binary |infix | 3|
|         |             |           |                |       |         |            |
| `NOT`   |&not;        |logical negation |non-associative |unary  |prefix | 4|
|         |             |           |                |       |         |            |
| `::`    |             |type conversion |non-associative |binary |infix | 5|
|         |             |           |                |       |         |            |
| `(` `)` |             |sub-expression precedence |non-associative |unary  |bifix | (highest) 6|
| `[` `]` |*a*<sub>*i*</sub> |subscript |left-associative |unary  |postfix | (highest) 6|
| `[` `..]` |           |insertion |left-associative |unary  |postfix | (highest) 6|
| `^`     |             |dereference |left-associative |unary  |postfix | (highest) 6|
| `.`     |             |name/field selection |left-associative |binary |infix | (highest) 6|

## Relational Operations ##

### Equality ###

The binary infix operator `=` denotes an equality test. An expression of the form `a = b` returns `TRUE` if `a` and `b` are equal, otherwise `FALSE`. If both operands are arrays, or both operands are sets, their value types must match. Otherwise, both operands must be of the same type.

### Inequality ###

The binary infix operator `#` denotes an inequality test. An expression of the form `a # b` returns `TRUE` if `a` and `b` are not equal, otherwise `FALSE`. If both operands are arrays, or both operands are sets, their value types must match. Otherwise, both operands must be of the same type.

### Less-Than ###

The binary infix operator `<` denotes a less-than comparison when the operands are of a scalar type. An expression of the form `a < b` returns `TRUE` if the value of `a` is less than the value of `b`, otherwise `FALSE`. Both operands must be of the same type.

### Precedes ###

The binary infix operator `<` denotes collation order comparison when the operands are character strings. An expression of the form `a < b` returns `TRUE` if `a` precedes `b` using the prevailing collation order, else `FALSE`.

### Strict Subset ###

The binary infix operator `<` denotes a strict subset comparison when the operands are of a set type. An expression of the form `a < b` returns `TRUE` if `a` &sub; `b`, otherwise `FALSE`. The value types of the operands must match.

### Less-Than-Or-Equal ###

The binary infix operator `<=` denotes a less-than-or-equal comparison when the operands are of a scalar type. An expression of the form `a <= b` returns `TRUE` if the value of `a` is less than or equal to the value of `b`, otherwise `FALSE`. Both operands must be of the same type.

### Precedes-Or-Equal ###

The binary infix operator `<=` denotes collation order comparison when the operands are character strings. An expression of the form `a <= b` returns `TRUE` if `a` precedes `b` or if both rank equally using the prevailing collation order, else `FALSE`.

### Subset ###

The binary infix operator `<=` denotes a subset comparison when the operands are of a set type. An expression of the form `a <= b` returns `TRUE` if `a` &sube; `b`, otherwise `FALSE`. The value types of the operands must match.

### Greater-Than ###

The binary infix operator `>` denotes a greater-than comparison when the operands are of a scalar type. An expression of the form `a > b` returns `TRUE` if the value of `a` is greater than the value of `b`, otherwise `FALSE`. Both operands must be of the same type.

### Succeeds ###

The binary infix operator `>` denotes collation order comparison when the operands are character strings. An expression of the form `a > b` returns `TRUE` if `a` succeeds `b` using the prevailing collation order, else `FALSE`.

### Strict Superset ###

The binary infix operator `>` denotes a strict superset comparison when the operands are of a set type. An expression of the form `a > b` returns `TRUE` if `a` &sup; `b`, otherwise `FALSE`. The value types of the operands must match.

### Greater-Than-Or-Equal ###

The binary infix operator `>=` denotes a greater-than-or-equal comparison when the operands are of a scalar type. An expression of the form `a >= b` returns `TRUE` if the value of `a` is greater than or equal to the value of `b`, otherwise `FALSE`. Both operands must be of the same type.

### Succeeds-Or-Equal ###

The binary infix operator `>=` denotes collation order comparison when the operands are character strings. An expression of the form `a >= b` returns `TRUE` if `a` succeeds `b` or if both rank equally using the prevailing collation order, otherwise `FALSE`.

### Superset ###

The binary infix operator `>=` denotes a superset comparison when the operands are of a set type. An expression of the form `a >= b` returns `TRUE` if `a` &supe; `b`, otherwise `FALSE`. The value types of the operands must match.

### Identity ###

The binary infix operator `==` denotes an identity test. An expression of the form `a == b` returns `TRUE` if `UNSAFE.ADR(a)` equals `UNSAFE.ADR(b)`, otherwise `FALSE`.

### Set Membership ###

The binary infix operator `IN` denotes a set membership test. An expression of the form `a IN set` returns TRUE if `a` ∈ `set`, otherwise `FALSE`. The right operand must be of a set type. The left operand must be of the set type’s value type.

## Logical Operations ##

### Disjunction ###

The binary infix operator `OR` denotes logical disjunction. An expression of the form `a OR b` returns the logical disjunction `a` ∨ `b`. Both operands must be of type `BOOLEAN`.

### Conjunction ###

The binary infix operator `AND` denotes logical conjunction. An expression of the form `a AND b` returns the logical conjunction `a` ∧ `b`. Both operands must be of type `BOOLEAN`.

### Logical Negation ###

The unary prefix operator `NOT` denotes logical negation. An expression of the form `NOT a` returns the logical inverse ¬`a`. The operand must be of type `BOOLEAN`.

## Arithmetic Operations ##

### Addition ###

The binary infix operator `+` denotes addition when its operands are of numeric type. An expression of the form `a + b` returns the sum of `a` and `b`. Both operands must be of compatible numeric types.

### Arithmetic Negation ###

The unary prefix operator `-` denotes arithmetic negation. An expression of the form `-a` returns the complement of `a`. The operand must be of a signed numeric type. A unary `-` operator may only appear before a multi-term expression if the expression is enclosed in parentheses.*

[*] This resolves an ambiguity in earlier versions of Modula-2.

### Subtraction ###

The binary infix operator `-` denotes subtraction. An expression of the form `a - b` returns the difference of `a` and `b`. Both operands must be of compatible numeric types.

### Multiplication ###

The binary infix operator `*` denotes multiplication when its operands are of numeric type. An expression of the form `a * b` returns the product `a` · `b`. Both operands must be of compatible numeric types.

### Real Number Division ###

The binary infix operator `/` denotes real number division when its operands are of a real number type. An expression of the form returns the quotient `a` &divide; `b`. Both operands must be of compatible numeric types.

### Integer Division ###

The binary infix operator `DIV` denotes Euclidean integer division. An expression of the form `a DIV b` returns the quotient `a` &divide; `b` where `a`, `b` ∈: T and T is a whole number type. Both operands must be of compatible numeric types.

### Modulus ###

The binary infix operator `MOD` denotes the modulus (remainder) of Euclidean integer division. An expression of the form `a MOD b` returns the modulus `a` mod `b` where `a`, `b` ∈: T and T is a whole number type. Both operands must be of compatible numeric types.

## Set Operations ##

### Set Union ###

The binary infix operator `+` denotes set union when its operands are of a set type. An expression of the form `a + b` returns the set union `a` ∪ `b`. Both operands must be of a set type. The value types of the operands must match.

### Set Difference ###

The binary infix operator `\` denotes set difference. An expression of the form `a \ b` returns the set difference `a` \ `b`. Both operands must be of a set type. The value types of the operands must match.

### Set Intersection ###

The binary infix operator `*` denotes set intersection when its operands are of a set type. An expression of the form `a * b` returns the set intersection `a` ∩ `b`. Both operands must be of a set type. The value types of the operands must match.

### Symmetric Set Difference ###

The binary infix operator `/` denotes symmetric set difference when its operands are of a set type. An expression of the form `a / b` returns the symmetric set difference `a` △ `b`. Both operands must be of a set type. The value types of the operands must match.

## Collection Operations ##

### Insertion ###

The subscript operator `[` `]` with a subscript followed by suffix `..` denotes insertion. An assignment of the form `a[i..] := v` inserts value `v` into array `a` at subscript `i`. The operand must be of an array type. An insertion designator may only appear as an L-value on the left side of an assignment.

### Concatenation ###

The binary infix operator `&` denotes concatenation. An expression of the form `a & b` returns the concatenation product of `a` and `b`. Both operands must be of a collection type. The value types of the operands must be copy compatible to the L-Value to which the expression is copied or passed to.

## Designation Operations ##

### Subscript Addressing ##

The postfix operator `[` ... `]` denotes subscript addressing. The operator encloses a subscript or a range of subscripts. The operand must be the designator of an array. Subscripts must be of a whole number type.

A sole subscript addresses a single value. A paired subscript addresses a range of values.
* An expression of the form `a[i]` designates the value of `a` at subscript `i`
* An expression of the form `a[i..j]` designates the value range of `a` from subscript `i` to `j`

Non-negative subscripts represent positions relative to the first value.
* index i = `i::LONGCARD` ∀ i ∈ { τwhole | 0 ≤ i ≤ count a ∧ i < capacity a }

Negative subscripts represent positions relative to the position after the last value.
* index i = `COUNT(a)-ABS(i)::LONGCARD` ∀ i ∈ { τwhole | i < 0 ∧ abs i < count a }

### Pointer Dereference ###

The unary postfix operator `^` denotes pointer dereference. An expression of the form `p^` designates the entity referenced by pointer `p` where `p` must be of a pointer type.

### Name and Field Selection ###

Binary infix operator `.` denotes name selection when its left operand is a qualifier of a qualified name, and field selection when it is the identifier of a record or record field. A designator `a.b` designates `b` qualified by `a`.

## Miscellaneous Operations ##

### Type Conversion ###

The binary infix operator `::` denotes type conversion. An expression of the form `T :: v` converts value `v` to type `T` and returns the converted value. The left operand must be a type identifier. The right operand may be a value or expression of any convertible type.

### Sub-Expression Precedence ###

The bifix operator `(` ... `)` denotes sub-expression precedence. In an expression of the form `a % (b ~ c)` , the evaluation of (b ~ c) takes precedence for arbitrary operators % and ~ regardless of their precedence levels.

### Function Call ###

A designator followed by a possibly empty parameter list denotes a function call. The parentheses are mandatory.

## Operations by Type ##

### Elementary Types ###

| |`=`<br>`#` |`<` <br> `<=` | `>` <br> `>=`  | `+` <br> `x-y`  | `-x` <br>&nbsp; | `*` <br>&nbsp; | `/` <br>&nbsp; | `DIV` <br> `MOD` | `AND` <br> `OR` | `NOT` <br>&nbsp; | `::` <br>&nbsp; |
|:--------|:-:|:-:|:--:|:---:|:--:|:-:|:-:|:-----:|:-----:|:-----:|:--:|
|BOOLEAN  |&bullet;|&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|&bullet;|&mdash;|
|Enumerations |&bullet;|&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|
|Character Types |&bullet;|&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|
|Cardinal Types |&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&bullet;|&mdash;|&bullet;|&mdash;|&mdash;|&bullet;|
|Integer Types |&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&bullet;|&mdash;|&mdash;|&bullet;|
|Real Number Types |&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&bullet;|

| |`ORD()`<br>&nbsp; |`PRED()`<br>`SUCC()` |`ABS()`<br>&nbsp; |`ODD()`<br>&nbsp; |`SGN()`<br>&nbsp; |`POW2()`<br>`LOG2()` |`ENTIER()`<br>&nbsp; |`TMIN()`<br>`TMAX()` | `TSIZE()`<br>&nbsp; |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|BOOLEAN  |&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|&bullet;|
|Enumerations |&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|&bullet;|
|Character Types |&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|&bullet;|
|Cardinal Types |&bullet;|&bullet;|&mdash;|&bullet;|&mdash;|&bullet;|&mdash;|&bullet;|&bullet;|
|Integer Types |&bullet;|&bullet;|&mdash;|&bullet;|&bullet;|&mdash;|&mdash;|&bullet;|&bullet;|
|Real Number Types |&mdash;|&mdash;|&bullet;|&mdash;|&bullet;|&mdash;|&bullet;|&bullet;|&bullet;|

| |`ADD()`<br>`SUB()` |`SHL()`<br>&nbsp; |`SHR()`<br>`ASHR()` |`BIT()`<br>`SETBIT()` |`BWNOT()`<br>&nbsp; |`BWAND()`<br>`BWOR()` |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|
|BOOLEAN |&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|
|Enumerations |&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|
|Character Types |&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|
|Cardinal Types |&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|
|Integer Types |&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|
|Real Number Types |&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|

### Pointer Types ###

| |`=`<br>`#` |`^`<br>&nbsp; |`NEW`<br>`RELEASE` |`TSIZE()`<br>&nbsp; |
|:--|:-:|:-:|:-:|:-:|
|OPAQUE |&bullet;|&mdash;|&bullet;|&bullet;|
|POINTER |&bullet;|&bullet;|&bullet;|&bullet;|


### Procedure Types ###

| |`=`<br>`#` |`p(...)`<br>&nbsp; |`TSIZE()`<br>&nbsp; |
|:--|:-:|:-:|:-:|
|PROCEDURE |&bullet;|&bullet;|&bullet;|


### Compound Types ###

| |`=`<br>`#` |`<`<br>`<=` |`>`<br>`>=` |`==`<br>&nbsp; |`IN`<br>&nbsp; |`+`<br>`\` |`&`<br>&nbsp; |`*`<br>`/` |`a[i]`<br>&nbsp; |`a[i..]`<br>`a[i..j]` |`.`<br>&nbsp; |`COPY`<br>&nbsp; |`FOR`<br>&nbsp; |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|SET|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&bullet;|&mdash;|&mdash;|&mdash;|&bullet;|&bullet;|
|ARRAY|&bullet;|&mdash;|&mdash;|&bullet;|&mdash;|&mdash;|&bullet;|&mdash;|&bullet;|&bullet;|&mdash;|&bullet;|&bullet;|
|&nbsp;&nbsp;OF CHAR|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&mdash;|&bullet;|&mdash;|&bullet;|&bullet;|&mdash;|&bullet;|&bullet;|
|&nbsp;&nbsp;OF UNICHAR|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&mdash;|&bullet;|&mdash;|&bullet;|&bullet;|&mdash;|&bullet;|&bullet;|
|RECORD|&bullet;|&mdash;|&mdash;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|&bullet;|&mdash;|
|OCTETSEQ|&bullet;|&mdash;|&mdash;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|&mdash;|&mdash;|&bullet;|&bullet;|

| |`APPEND()`<br>&nbsp; |`INSERT()`<br>&nbsp; |`REMOVE()`<br>&nbsp; |`CAPACITY()`<br>`TLIMIT()` |`COUNT()`<br>&nbsp; |`LENGTH()`<br>&nbsp; |`TSIZE()`<br>&nbsp; |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|SET|&mdash;|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&bullet;|
|ARRAY|&bullet;|&mdash;|&bullet;|&bullet;|&bullet;|&mdash;|&bullet;|
|&nbsp;&nbsp;OF CHAR|&bullet;|&mdash;|&bullet;|&bullet;|&mdash;|&bullet;|&bullet;|
|&nbsp;&nbsp;OF UNICHAR|&bullet;|&mdash;|&bullet;|&bullet;|&mdash;|&bullet;|&bullet;|
|RECORD|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|
|OCTETSEQ|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|&mdash;|


### Formal Types ###

| |`=`|`#`|`<` |`<=` |`>` |`>=` |`a[i]` |`a[i..j]` |`a[i..]` |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|ARRAY OF|&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|&bullet;|&bullet;|
|&nbsp;&nbsp;CHAR|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|
|&nbsp;&nbsp;UNICHAR|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|
|ARGLIST OF|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|&mdash;|&mdash;|
|CAST OCTETSEQ|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&mdash;|&bullet;|&mdash;|&mdash;|

| |`COPY`<br>L-Value |`COPY`<br>R-Value |`FOR`<br>&nbsp; |`APPEND()`<br>`REMOVE()` |`COUNT()`<br>&nbsp; |`CAPACITY()`<br>&nbsp; |`LENGTH()`<br>&nbsp; |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|ARRAY OF|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|
|&nbsp;&nbsp;CHAR|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&bullet;|
|&nbsp;&nbsp;UNICHAR|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&bullet;|
|ARGLIST OF|&mdash;|&bullet;|&bullet;|&mdash;|&mdash;|&bullet;|&mdash;|
|CAST OCTETSEQ|&mdash;|&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&bullet;|


### Machine Types ###

| |`=` |`#` |`<` |`<=` |`>` |`>=` |`a[i]` |`a[i..j]` |`a[i..]` |`^` |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|BYTE|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|
|WORD|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|
|LONGWORD|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&mdash;|&mdash;|&mdash;|
|ADDRESS|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&mdash;|&mdash;|&bullet;|

| |`ODD()`<br>&nbsp; |`ADD()`<br>`SUB()` |`SHL()`<br>&nbsp; |`SHR()`<br>`ASHR()` |`BIT()`<br>`SETBIT()` |`BWNOT()`<br>&nbsp; |`BWAND()`<br>`BWOR()` |`TMIN()`<br>`TMAX()` |`TSIZE()`<br>&nbsp; |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|BYTE|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|
|WORD|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|
|LONGWORD|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|
|ADDRESS|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|&bullet;|


### ADT Operations ###

| |`a[i]`<br>L-Value |`a[i]`<br>R-Value |`a[i..]`<br>&nbsp; |`a[i..j]`<br>L-Value |`a[i..j]`<br>R-Value |`REMOVE()`<br>&nbsp; |`COPY`<br>&nbsp; |`FOR`<br>&nbsp; |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Array ADTs|(1)|(2)|(3)|(1)|(2)|(4)|(5)|(5)|

**Required Bindings:**

(1) `@ATSTORE` &nbsp;&nbsp; (2) `@ATVALUE` &nbsp;&nbsp; (3) `@ATINSERT` &nbsp;&nbsp; (4) `@ATREMOVE` &nbsp;&nbsp; (5) `LENGTH`/`COUNT`, `@ATSTORE`, `@ATVALUE` 

| |`dict[key]`<br>L-Value |`dict[key]`<br>R-Value |`REMOVE()`<br>&nbsp; |`key` `IN` `dict`<br>&nbsp; |`COPY`<br>&nbsp; |`FOR`<br>&nbsp; |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|
|Dictionary ADTs|(1)|(2)|(3)|(2)|(4)|(4)|

**Required Bindings:**

(1) `@KVSTORE` &nbsp;&nbsp; (2) `@KVALUE` &nbsp;&nbsp; (3) `@ATREMOVE` &nbsp;&nbsp; (4) `FIRST`, `LAST`, `PREV`, `NEXT`, `@KVSTORE`, `@KVALUE` 


### ADT Syntax Bindings ###

| |`NEW`<br>`RETAIN`<br>`RELEASE` |`READ`<br>`WRITE`<br>&nbsp; |`APPEND`<br>&nbsp;<br>&nbsp; |`REMOVE`<br>&nbsp;<br>&nbsp; |`COUNT`<br>&nbsp;<br>&nbsp; |`LENGTH`<br>&nbsp;<br>&nbsp; |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|
|Any ADT|&cir;|&cir;|&mdash;|&mdash;|&mdash;|&mdash;|
|Array ADTs|&cir;|&cir;|&cir;|&mdash;|&cir;|&cir;|
|Dictionary ADTs|&cir;|&cir;|&mdash;|&cir;|&cir;|&mdash;|

| |`FIRST()`<br>`LAST()`|`PREV()`<br>`NEXT()` |`@ATVALUE()`<br>`@ATSTORE()` |`@ATINSERT()`<br>`@ATREMOVE()` |`@KVALUE()`<br>`@KVSTORE()` |`TLIMIT()`<br>&nbsp; |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|
|Array ADTs|&mdash;|&mdash;|&cir;|&cir;|&mdash;|&cir;|
|Dictionary ADTs|&cir;|&cir;|&mdash;|&mdash;|&cir;|&cir;|
