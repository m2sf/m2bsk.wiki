### Lexical Entities ###

#### Reserved Words ####
`ALIAS`, `AND`, `ARGLIST`, `ARRAY`, `BARE`, `BEGIN`, `CASE`, `CONST`, `DEFINITION`, `DIV`, `DO`,
`ELSE`, `ELSIF`, `END`, `EXIT`, `FOR`, `IF`, `IMPLEMENTATION`, `IMPORT`, `IN`, `LOOP`, `MOD`,
`MODULE`, `NEW`, `NOT`, `OF`, `OPAQUE`, `OR`, `POINTER`, `PROCEDURE`, `RECORD`, `RELEASE`,
`REPEAT`, `RETURN`, `SET`, `THEN`, `TO`, `TYPE`, `UNTIL`, `VAR`, `WHILE`;

#### Special Symbols ####

##### Delimiters #####
`(` `)` `[` `]` `{` `}` `'` `"`

##### Punctuation #####
`.` `,` `:` `;` `|` `^` `..` `:=` `++` `--` `+` `*` `.*` 

##### Operators #####
`=` `#` `>` `>=` `<` `<=` `+` `-` `&` `\` `*` `/` `::`

##### Whitespace #####
Space = `ASCII(0x20)`

Tab = `ASCII(0x09)`

Whitespace is ignored but delimits symbols, except within quoted literals.

##### Control Codes #####
Newline = `ASCII-CR` or `ASCII-LF` or `ASCII-CR`+`ASCII-LF`

Control codes are ignored but delimit symbols. They are not permitted within quoted literals and pragmas.

##### Pragma Delimiters #####
`<*` `*>`

Pragmas may not be nested.

##### Comment Delimiters #####
Line comment = `!`

Line comments are terminated by Newline.

Block comment = `(*` `*)`

Block comments may be nested.

