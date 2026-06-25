# Constants, Variables and Aliases #


## Constants ##

A constant is an identifier that represents an immutable value determined at compile time. Its value is specified by a constant expression in its definition clause. A constant may be defined within interface, implementation and program modules.

```antlr
constDefinition := CONST ident ( ':' typeIdent )? ’=’ constExpression ;
```

The expression must be a constant expression and it may **not** be a module or type identifier.

## Variables ##

A variable is a named reference to a mutable value. It is always associated with a type and may only hold values of its type. The type is specified in its definition clause and is immutable. A variable may be defined within interface, implementation and program modules. The syntax of public and private definition clauses differs slightly.

### Public Variable Definition ###

A variable definition within an interface module may define variables of named types only.

```antlr
publicVarDefinition := VAR ( identList ’:’ typeIdent ’;’ )+ ;
```

Variables defined in an interface module are always exported immutable. They are mutable within the corresponding implementation module but immutable in any other scope.

### Private Variable Definition ###

A variable definition within an implementation or program module may define variables of named or anonymous types.

```antlr
privateVarDefinition := identList ’:’ ( typeIdent | arrayType | subrangeType | procedureType ) ;
```

### Variable Initialisation ###

Variables of all pointer types are automatically initialised to hold the unallocated pointer value `NIL`. Variables of other types are not initialised. Their values are undetermined after allocation and must be explicitly initialised by assignment at runtime.


## Aliases ##

The unqualified name of a qualified identifier may be defined as an alias for the qualified identifier using an alias definition. The definition consists of reserved word `ALIAS` followed by an alias denoter, followed by symbol `=` and a qualified name selector. An alias denoter consists of a non-empty list of alias names or an asterisk `*`. A name selector consists of a qualified name, possibly followed by wildcard symbol `.*`. Every alias name must match a fully qualified name selected by the name selector. The qualified name must be visible in the current scope.

```antlr
aliasDefinition := ALIAS aliasDenoter '=' nameSelector ;

aliasDenoter := aliasName ( ',' aliasName )* | '*' ;

alias aliasName = StdIdent;

nameSelector := qualident wildcard? ;

alias wildcard = '.*' ;
```

The unqualified name is called the alias and the qualified identifier it represents is called its translation.


### Named Alias Definition ###

A named alias definition specifies the qualified identifier of its translation by name.

An alias definition of the form

```modula-2
ALIAS Fred = Flintstone.Fred;
```
defines one alias name `Fred` to represent qualified name `Flintstone.Fred`.

An alias definition of the form

```modula-2
ALIAS Fred, Wilma = Flintstone.*;
```
defines two aliases `Fred` and `Wilma` to represent `Flintstone.Fred` and `Flintstone.Wilma` respectively.


### Wildcard Alias Definition ###

Unqualified aliases for all the enumerated values of an enumeration type may be defined by using a name selector composed of the qualified identifier of the enumeration type followed by wildcard `.*`.

Given a type definition of the form

```modula-2
TYPE Colour = ( Red, Green, Blue );
```

an alias definition of the form

```modula-2
ALIAS * = Colour.*;
```

defines aliases for every value of enumeration type `Colour`. The resulting aliases are `Red`, `Green` and `Blue`, representing `Colour.Red` , `Colour.Green` and `Colour.Blue` respectively.


### Visibility of Aliases ###

Unlike unqualified names brought into scope by unqualified import in earlier Modula-2 versions, unqualified names declared by an alias definition have local scope. They are only visible within the scope in which they are defined, reducing the likelihood of name collision when using unqualified names.


An alias definition within a local scope

```modula-2
PROCEDURE DrawPoint ( point : Point; colour : Colour );
ALIAS * = Colour.*;
BEGIN
  (* unqualified aliases for Colour values are in scope here *)
END DrawPoint;
(* unqualified aliases for Colour values are no longer in scope here *)
```
defines aliases `Red`, `Green`, and `Blue` within the local scope of procedure `DrawPoint`. The aliases are visible **only** within the scope of the procedure.
