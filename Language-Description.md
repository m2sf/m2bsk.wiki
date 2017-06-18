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

##### Control Codes #####
Newline = `ASCII-CR` or `ASCII-LF` or `ASCII-CR`+`ASCII-LF`

##### Pragma Delimiters #####
`<*` `*>`

##### Comment Delimiters #####
Line comment = `!`

Block comment = `(*` `*)`

#### Identifiers ####
Identifiers denote predefined or user defined names for syntactic entities. A standard Modula-2 identifier starts with a letter and may be followed by letters and digits. A foreign identifier may also contain leading, non-trailing, non-consecutive `$` characters and non-leading, non-trailing, non-consecutive `_` characters. The use of foreign identifiers is enabled by pragma or compiler option.
