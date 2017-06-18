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
`ASCII(0x20)`

##### Control Codes #####
`ASCII-TAB` `ASCII-CR` `ASCII-LF`

##### Pragma Delimiters #####
`<*` `*>`

##### Comment Delimiters #####
`!` `(*` `*)`

#### Identifiers ####
Identifiers denote predefined or user defined names for syntactic entities. A standard Modula-2 identifier starts with a letter and may be followed by letters and digits.

    StdIdent := Letter ( Letter | Digit )* ;

A foreign identifier may also contain leading, non-trailing, non-consecutive `$` characters and non-leading, non-trailing, non-consecutive `_` characters. Foreign identifiers are used in connection with foreign library APIs. Their use is enabled by pragma or compiler option.

    ForeignIdent :=
      '$' ( Letter | Digit ) ForeignIdentTail* | StdIdent ForeignIdentTail+ ;
    
    ForeignIdentTail :=
      ( '$' | '_' ) ( Letter | Digit )+ ;

+++
  
