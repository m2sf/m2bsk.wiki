# Pragma Facilities

*This section belongs to the Language Description but Github's Wiki Software SUCKS SO BADLY
that it is unable to render it all contiguously. A perfect example what happens when using
inadequate inefficient egg-laying-woolmilk-sow languages like Python.*

Pragmas are non-semantic directives &mdash; instructions to the language processor to control or influence the compilation process but do not alter the semantics of the compiling source code.

There are two kinds:
* language defined pragmas
* implementation defined pragmas.


### Language Defined Pragmas ###
The revised Modula-2 language defines 18 language defined pragmas but the Bootstrap Kernel subset only includes the two pragmas for foreign function interfacing.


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
