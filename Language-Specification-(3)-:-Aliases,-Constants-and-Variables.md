# Aliases, Constants and Variables #

## Aliases ##

An alias represents the unqualified name of a qualified identifier. The unqualified name is called alias and the qualified identifier it represents is called its translation. An alias may be instituted within implementation and program modules only. It is visible only within the scope in which it is declared and its translation must be visible within that scope. Aliases may be declared explicitly by name or implicitly by wildcard.*

```antlr
aliasDeclaration := namedAliasDecl | wildcardAliasDecl ;
```

[*] This replaces unqualified import and the `WITH` statement of earlier versions of Modula-2.

### Named Alias Declaration ###

A named alias declaration specifies one or more aliases to be declared explicitly by their name. An alias dec- laration for a single alias specifies its translation explicitly. The alias must match the unqualified identifier of its translation. An alias declaration for multiple aliases specifies their translations implicitly by qualified wildcard.

```antlr
namedAliasDecl := aliasName ( ’=’ qualifiedName | ( ’,’ aliasName )* ’=’ qualifiedWildcard ) ;
alias aliasName = StdIdent ;
alias qualifiedName = qualident ;
qualifiedWildcard := qualident ’.*’ ;
```

A declaration of the form

```modula-2
ALIAS Fred = Flintstone.Fred;
```

declares a single alias `Fred` to represent qualified identifier `Flintstone.Fred`.

A declaration of the form

```modula-2
ALIAS Fred, Wilma = Flintstone.*;
```

declares a two aliases `Fred` and `Wilma` to represent `Flintstone.Fred` and `Flintstone.Wilma` respectively.

### Wildcard Alias Declaration ###

A wildcard alias declaration clause declares all aliases matching a qualified wildcard. The qualifying part of the qualified wildcard must reference an enumeration type.

```antlr
wildcardAliasDecl := ’*’ ’=’ qualifiedWildcard ;
```

A wildcard alias declaration within the context and of the form

```modula-2
TYPE Colour = ( Red, Green, Blue );
ALIAS * = Colour.*;
```

declares aliases for every value in enumeration type The resulting aliases are `Red`, `Green` and `Blue` representing `Colour.Red` , `Colour.Green` and `Colour.Blue` respectively.

### Visibility of Aliases ###

Unlike unqualified names brought into scope by unqualified import in earlier Modula-2 versions, unqualified names declared by an alias declaration have local scope. They are only visible within the scope in which they are declared, reducing the likelihood of name collision when using unqualified names.

Given the type declaration

```modula-2
TYPE MsgType = ( Info, Warning, Error, Fatal );
```
the values of type `MsgType` are only visible by their qualified names.

An alias declaration within a local scope of the form

```modula-2
PROCEDURE EmitMsg ( type : MsgType; CONST text : ARRAY OF CHAR );
ALIAS * = MsgType.*;
BEGIN
  (* unqualified aliases for MsgType values are in scope here *)
END EmitMsg;
(* unqualified aliases for MsgType values are no longer in scope here *)
```
declares aliases `Info`, `Warning`, `Error` and `Fatal` within the local scope of procedure `EmitMsg`. The aliases are visible only within the scope of the procedure.

## Constants ##

A constant is an identifier that represents an immutable value determined at compile time. Its value is specified by a constant expression in its institution clause. A constant may be instituted within definition, implementation and program modules.

```antlr
constDefinition := CONST ident ’=’ constExpression ;
alias constDeclaration = constDefinition ;
```

The expression must be a constant expression and it may not be a module or type identifier.

## Variables ##

A variable is a named reference to a mutable value. It is always associated with a type and may only hold values of its type. The type is specified in its institution clause and is immutable. A variable may be instituted within definition, implementation and program modules. The syntax of definition and declaration clauses differs slightly.

### Variable Definition ###

A variable definition may define variables of named types only.

```antlr
varDefinition := VAR ( identList ’:’ typeIdent ’;’ )+ ;
```

Variables defined in a definition module are always exported immutable. They are mutable within the corresponding implementation module but immutable in any other scope.

### Variable Declaration ###

A variable declaration may declare variables of named or anonymous types.

```antlr
varDeclaration := identList ’:’ ( typeIdent | arrayType | subrangeType | procedureType ) ;
```

### Variable Initialisation ###

Variables of all pointer types are automatically initialised to hold the invalid pointer value `NIL`. Variables of other types are not initialised. Their values are undetermined after allocation and must be explicitly initialised by assignment at runtime.