# Source Code Generation by Text Replacement

The Modula-2 Template Engine is a standalone utility for generating source files by placeholder substitution. It reads any text file as input, replaces placeholders found within the input file with their translations supplied as a key/value list via command line interface (CLI) and writes the result into an output file. An input file that contains placeholders is called a template.

<img width="640" height="400" alt="Image" src="https://github.com/user-attachments/assets/cfe48966-a656-469f-8e62-e608bc1ddd4f" />

## Placeholders

Placeholders will be replaced by their translations. They are identified by opening and closing delimiters `<#` and `#>`.

```antlr
placeholder := '<#' identifier `#>';
identifier := Letter ( Letter | Digit )*;
```

#### Example

```modula-2
INTERFACE MODULE <#MTypeIdent#>;
```


## Template Comments

Template comments will are not copied into the output file. They are identified by opening and closing delimiters `/*` and `*/`.

```antlr
templateComment := '/*' ( printableChar | Space | Tab | Newline )*  `*/';
printableChar := Letter | Digit | graphicAsciiChar;
```

#### Example

```modula-2
/* This template generates a stack library interface for arbitrary types. */
```

## Any Other Input

Any other input will be copied into the output file verbatim.