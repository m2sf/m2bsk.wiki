# Operators and Expressions #

## Operator Precedence and Associativity ##

Expressions are evaluated according to the precedence level and associativity of the operators within the expression. Operators of higher precedence are evaluated before operators of lower precedence. Where operators have the same precedence, their associativity determines evaluation order. For left-associative operators of the same precedence the evaluation order is left to right. The properties of operators are given in the table below:

|Operator |Math Symbols |Arity  |Position |Associativity     |Precedence  |
|---------|-------------|-------|---------|------------------|------------|
| `=`     |=            |binary |infix    |non-associative   |  (lowest) 1|
| `#`     |&ne;         |binary |infix    |non-associative   |  (lowest) 1|
| `<`     |&lt; and &#8826; and &sub;  |binary |infix    |non-associative   |  (lowest) 1|
| `<=`    |&le; and &#8828; and &sube; |binary |infix    |non-associative   |  (lowest) 1|
| `>`     |&gt; and &#8827; and &sup;  |binary |infix    |non-associative   |  (lowest) 1|
| `>=`    |&ge; and &#8829; and &supe; |binary |infix    |non-associative   |  (lowest) 1|
| `==`    |&equiv;      |binary |infix    |non-associative   |  (lowest) 1|
| `IN`    |&in;         |binary |infix    |non-associative   |  (lowest) 1|
|         |             |       |         |                  |            |
| `+`     |&plus; and &cup; |binary |infix    |left-associative  |           2|
| `-`     |&minus;      |unary  |prefix   |non-associative   |           2|
| `-`     |&minus;      |binary |infix    |left-associative  |           2|
| `&`     |&#124;&#124; |binary |infix    |left-associative  |           2|
| `\`     |&#8726;      |binary |infix    |left-associative  |           2|
| `OR`    |&or;         |binary |infix    |left-associative  |           2|
|         |             |       |         |                  |            |
| `*`     |&times; and &cap; |binary |infix    |left-associative  |           3|
| `/`     |&divide; and &#9651; |binary |infix    |left-associative  |           3|
| `DIV`   |&divide;     |binary |infix    |left-associative  |           3|
| `MOD`   |             |binary |infix    |left-associative  |           3|
| `AND`   |&and;        |binary |infix    |left-associative  |           3|
|         |             |       |         |                  |            |
| `NOT`   |&not;        |unary  |prefix   |non-associative   |           4|
|         |             |       |         |                  |            |
| `::`    |             |binary |infix    |non-associative   |           5|
|         |             |       |         |                  |            |
| `(` `)` |             |unary  |bifix    |non-associative   | (highest) 6|
| `[` `]` |*a*<sub>*i*</sub> |unary  |postfix  |left-associative  | (highest) 6|
| `^`     |             |unary  |postfix  |left-associative  | (highest) 6|
| `.`     |             |binary |infix    |left-associative  | (highest) 6|

